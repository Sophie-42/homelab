---
type: procédure
domaine: Sécurité
os: Proxmox VE 9.3 / Debian 13 / step-ca 0.31 / OPNsense 26.7 / Windows 11
tags: [homelab, pki, step-ca, certificats, acme, tls, lxc, proxmox, dossier-projet]
source: discussion Claude + documentation officielle Smallstep et Proxmox
statut: validée
créé: 2026-12-20
modifié: 2026-12-21
---

# Créer une PKI interne avec step-ca

> [!info] Objectif
> Monter une **autorité de certification (CA) interne** à deux niveaux — une **racine hors ligne** et une **intermédiaire en ligne** — avec **step-ca**, puis l'utiliser pour délivrer **automatiquement** (protocole **ACME**) des certificats HTTPS de confiance aux services du lab (`*.home.arpa`). Premier service équipé : l'interface web de **Proxmox VE**.

> [!abstract] Résultat obtenu
> - CA « Homelab Sophie CA » opérationnelle dans le conteneur `pki` (CT 120), en service systemd sous un compte dédié.
> - Clé privée racine **sortie du serveur** : elle n'existe plus que dans le coffre KeePassXC chiffré (2 clés USB).
> - Certificat racine installé et vérifié (empreinte) sur le PC Windows et sur l'hôte Proxmox.
> - `https://pve.home.arpa:8006`, `https://pbs.home.arpa:8007` et `https://opnsense.home.arpa` présentés avec un certificat de 90 jours signé par la CA, **sans alerte** dans le navigateur, renouvelés automatiquement.
> - Sauvegardes Proxmox → PBS vérifiées par la CA (plus d'empreinte épinglée).

---

## Sommaire
1. [[#Pourquoi une PKI interne ?]]
2. [[#Comprendre l'architecture]]
3. [[#Contexte du lab]]
4. [[#Prérequis]]
5. [[#Partie A — Monter la CA]] (étapes 1 à 10)
6. [[#Partie B — Faire confiance à la CA]] (étapes 11 et 12)
7. [[#Partie C — Premier certificat ACME pour Proxmox]] (étapes 13 à 16)
8. [[#Partie D — Certificat ACME pour PBS]] (étapes 17 à 20)
9. [[#Partie E — Certificat ACME pour OPNsense]] (étapes 21 à 26)
10. [[#Vérification]]
11. [[#Exploitation au quotidien]]
12. [[#Dépannage]]
13. [[#Glossaire]]

---

## Pourquoi une PKI interne ?

Par défaut, Proxmox, PBS ou OPNsense présentent un **certificat auto-signé** : le navigateur affiche « Non sécurisé », et on prend l'habitude de cliquer sur « Continuer quand même ». C'est une **mauvaise habitude** : le jour où un attaquant s'interpose (attaque de l'homme du milieu), l'alerte ressemble exactement à celle qu'on ignore tous les jours.

Une PKI interne règle le problème : chaque service reçoit un certificat **signé par une autorité que mes postes connaissent**. Une alerte redevient alors un vrai signal d'alarme.

> [!tip] Pourquoi pas Let's Encrypt ?
> - Let's Encrypt ne délivre **pas** de certificat pour `home.arpa`, domaine réservé aux réseaux privés (RFC 8375).
> - Avec un vrai domaine public, chaque certificat serait publié dans les journaux **Certificate Transparency** (CT) : les noms de toutes les machines du lab deviendraient consultables par n'importe qui.
> - Une PKI interne fait comprendre **de l'intérieur** ce que font Let's Encrypt et AD CS : racine, intermédiaire, signature, chaîne de confiance, révocation, renouvellement. Elle prépare la phase 6 (**AD CS**) et colle au sujet de stage (gestion des certificats).

> [!tip] Pourquoi step-ca ?
> - Logiciel libre (Smallstep), léger, en un seul binaire, paquet Debian officiel signé.
> - Gère nativement **ACME**, le même protocole que Let's Encrypt : Proxmox, PBS, OPNsense, Traefik, Caddy… savent déjà le parler.
> - Crée la hiérarchie **racine + intermédiaire** en une commande.

---

## Comprendre l'architecture

### La chaîne de confiance

Un certificat n'est cru que si l'on peut remonter, signature après signature, jusqu'à une **racine** déjà installée sur le poste.

```mermaid
flowchart TD
    R["🔐 CA racine<br/>Homelab Sophie CA Root CA<br/>validité longue — HORS LIGNE"]
    I["🔑 CA intermédiaire<br/>Homelab Sophie CA Intermediate CA<br/>en ligne dans le CT 120"]
    P["📜 Certificat pve.home.arpa<br/>90 jours — délivré par ACME"]
    F["📜 Futurs certificats<br/>pbs, opnsense, vault…"]
    R -- "signe (une seule fois, à l'init)" --> I
    I -- "signe (à chaque demande ACME)" --> P
    I -- "signe" --> F
    T1["💻 PC Windows<br/>magasin Racines de confiance"]
    T2["🖥️ Hôte Proxmox<br/>/usr/local/share/ca-certificates"]
    T1 -. "fait confiance à" .-> R
    T2 -. "fait confiance à" .-> R
```

Quand Chrome reçoit le certificat de `pve.home.arpa`, il vérifie : « signé par l'intermédiaire ? oui — l'intermédiaire est signé par la racine ? oui — la racine est dans mon magasin de confiance ? oui » → cadenas 🔒.

### Pourquoi deux niveaux ?

| Niveau | Rôle | Où vit la clé privée | Si elle est volée… |
|---|---|---|---|
| **Racine** | Confiance absolue, ne signe que l'intermédiaire | **Hors ligne** : uniquement dans le coffre KeePassXC (2 clés USB) | Catastrophe : il faudrait réinstaller une nouvelle racine sur **tous** les appareils |
| **Intermédiaire** | Travaille au quotidien : signe les certificats des services | Sur le serveur `pki`, chiffrée, déverrouillée au démarrage | On la révoque et on en recrée une **avec la racine**, sans toucher aux appareils |

> [!tip] L'idée à retenir
> On sépare **ce qui doit être disponible** (l'intermédiaire, en ligne) de **ce qui doit être protégé** (la racine, au coffre). C'est exactement l'organisation des CA publiques et des PKI d'entreprise (racine AD CS hors ligne + CA émettrice).

### Le chemin des clés et des certificats

Ce schéma montre **où se trouve chaque fichier** à la fin de la procédure, et par où il est passé.

```mermaid
flowchart LR
    subgraph CT120["CT 120 — pki (10.10.20.12)"]
        direction TB
        RC["root_ca.crt<br/>(public)"]
        IC["intermediate_ca.crt<br/>(public)"]
        IK["intermediate_ca_key<br/>🔑 chiffrée"]
        PW["password.txt<br/>mode 600"]
        RK0["root_ca_key<br/>❌ effacée (shred)"]
    end
    subgraph PVE["Hôte pve (10.10.10.2)"]
        direction TB
        RCP["homelab-root-ca.crt<br/>magasin de confiance"]
        TMP["/root/root_ca_key<br/>❌ copie de transit effacée"]
        PC["certificat pve.home.arpa<br/>+ sa clé privée"]
    end
    subgraph WIN["PC Windows"]
        direction TB
        RCW["root_ca.crt<br/>Racines de confiance"]
        DL["Téléchargements/root_ca_key<br/>❌ supprimée (Maj+Suppr)"]
    end
    subgraph KP["Coffre KeePassXC (.kdbx chiffré)"]
        direction TB
        RKK["root_ca_key 🔐<br/>+ root_ca.crt<br/>+ empreinte"]
        PWK["mots de passe<br/>racine / intermédiaire"]
    end
    USB["2 clés USB<br/>maison + sur moi"]

    RK0 -- "pct pull" --> TMP
    TMP -- "scp (SSH)" --> DL
    DL -- "pièce jointe" --> RKK
    KP -- "copie du .kdbx" --> USB
    RC -- "pct pull" --> RCP
    RC -- "scp puis Import-Certificate" --> RCW
    IK -. "signe via ACME" .-> PC
    PW -. "déverrouille au démarrage" .-> IK
```

> [!warning] Ce qui ne doit **jamais** arriver
> - Que `root_ca_key` reste sur le serveur, sur pve ou dans Téléchargements.
> - Que la clé racine ait **le même mot de passe** que l'intermédiaire (ce mot de passe est écrit dans `password.txt`).
> - Que l'on installe un `root_ca.crt` sur un poste **sans vérifier son empreinte**.

### Le défi ACME http-01

C'est le mécanisme par lequel la CA vérifie qu'un demandeur contrôle bien le nom pour lequel il veut un certificat.

```mermaid
sequenceDiagram
    participant PVE as Proxmox (pve.home.arpa)
    participant CA as step-ca (pki.home.arpa)
    PVE->>CA: 1. Je veux un certificat pour pve.home.arpa (commande ACME)
    CA-->>PVE: 2. Prouve-le : publie ce jeton sur http://pve.home.arpa/.well-known/acme-challenge/…
    Note over PVE: 3. Proxmox ouvre un mini serveur web<br/>temporaire sur le port 80
    PVE->>CA: 4. C'est prêt, viens vérifier
    CA->>PVE: 5. GET http://pve.home.arpa/.well-known/acme-challenge/… (port 80)
    PVE-->>CA: 6. Voici le jeton
    Note over CA: 7. Jeton correct → domaine validé
    PVE->>CA: 8. Voici ma demande de signature (CSR)
    CA-->>PVE: 9. Voici ton certificat signé par l'intermédiaire
    Note over PVE: 10. Installation + redémarrage de pveproxy
```

> [!tip] Conséquence réseau
> À l'étape 5, c'est **la CA qui se connecte à Proxmox**, du VLAN SERVERS vers le réseau MGMT, sur le **port 80**. Ce flux est bloqué par défaut (OPNsense **et** pare-feu Proxmox) : il faut l'ouvrir précisément (étapes 13 et 14).

---

## Contexte du lab

| Élément | Valeur |
|---|---|
| Conteneur | CT **120** — `pki` — Debian 13 |
| Réseau | `vmbr1`, VLAN **20** (SERVERS) |
| IP fixe | `10.10.20.12/24` — passerelle `10.10.20.1` (OPNsense) |
| Nom DNS | `pki.home.arpa` (override Unbound sur OPNsense, avec PTR) |
| Nom de la CA | `Homelab Sophie CA` |
| Logiciels | `step-cli` 0.31.1 et `step-ca` 0.31.0 (dépôt officiel Smallstep) |
| Port d'écoute | `443` (HTTPS) |
| Répertoire de la CA | `/etc/step-ca` (`STEPPATH`) |
| Compte de service | `step` (système, sans shell) |
| Provisioners | `admin@home.arpa` (JWK, administration) et `acme` |
| URL ACME | `https://pki.home.arpa/acme/acme/directory` |
| Durée des certificats ACME | 90 jours (`2160h`) |
| Clients ACME | pve `10.10.10.2` — `pve.home.arpa` · PBS `10.10.10.3` — `pbs.home.arpa` · OPNsense `10.10.10.1` — `opnsense.home.arpa` |

### Les secrets et où ils sont rangés

| Secret | Rangement | Utilisé quand |
|---|---|---|
| Mot de passe de la clé **intermédiaire** | KeePassXC « PKI - mot de passe intermédiaire (password.txt) » + `/etc/step-ca/password.txt` | À chaque démarrage de step-ca |
| Mot de passe de la clé **racine** | KeePassXC « PKI - clé racine (hors ligne) » | Seulement pour recréer une intermédiaire |
| Clé privée racine `root_ca_key` | Pièce jointe de l'entrée « PKI - clé racine (hors ligne) » | Idem |
| Empreinte SHA-256 de la racine | Notes de la même entrée | À chaque installation de `root_ca.crt` sur un poste |

> [!warning] Aucun secret dans ce wiki
> Les mots de passe, la clé racine et le contenu de `password.txt` ne sont écrits **nulle part ailleurs** que dans le coffre KeePassXC.

---

## Prérequis

- VLAN SERVERS et règles OPNsense en place : [[Créer les VLAN, le DHCP et les règles de filtrage sur OPNsense]]
- Conteneur Debian 13 `pki` créé en `10.10.20.12/24`, passerelle `10.10.20.1`, VLAN 20 (même méthode que [[Installer Pi-hole dans un LXC Proxmox]])
- Nom `pki.home.arpa` déclaré dans Unbound : [[Résoudre les noms home.arpa du lab]]
- Accès SSH par clé de mon PC vers pve : [[Sécuriser l'accès SSH à Proxmox par clé]]
- Coffre KeePassXC ouvert et les **2 clés USB** du coffre à portée de main

> [!warning] Où taper les commandes ?
> - **Dans le conteneur** (`root@pki`) : depuis le Shell du nœud pve, taper `pct enter 120`. On en sort avec `exit`.
> - **Sur l'hôte** (`root@pve`) : Proxmox → nœud **pve** → **>_ Shell**. Les commandes `pct` n'existent que là.
> - **Sur le PC** : PowerShell, invite `PS C:\…`.
> Toujours regarder l'invite avant de coller une commande.

---

## Partie A — Monter la CA

### 1. Préparer les mots de passe dans KeePassXC (avant tout)

Créer deux entrées avec un mot de passe **généré** (icône 🎲), puis **Ctrl+S** :
- `PKI - mot de passe intermédiaire (password.txt)`
- `PKI - clé racine (hors ligne)`

> [!tip] Pourquoi d'abord ?
> Un mot de passe enregistré **avant** d'être tapé ne peut pas être perdu. Une clé chiffrée dont on a perdu le mot de passe est inutilisable : il faudrait tout recommencer.

> [!warning] Presse-papiers KeePassXC
> KeePassXC **vide le presse-papiers après 10 secondes**. Copier (Ctrl+C sur l'entrée), puis coller **tout de suite** dans le terminal avec un **clic droit**. Rien ne s'affiche à la saisie d'un mot de passe : c'est normal.

### 2. Installer step-cli et step-ca depuis le dépôt officiel

Dans le conteneur :
```bash
apt update && apt install -y curl
install -d -m 755 /etc/apt/keyrings
curl -fsSL https://packages.smallstep.com/keys/apt/repo-signing-key.gpg -o /etc/apt/keyrings/smallstep.asc
```

Créer le fichier `/etc/apt/sources.list.d/smallstep.sources` :
```
Types: deb
URIs: https://packages.smallstep.com/stable/debian
Suites: debs
Components: main
Signed-By: /etc/apt/keyrings/smallstep.asc
```

```bash
apt update && apt install -y step-cli step-ca
step version
```

- `step-cli` (commande `step`) : l'outil client, pour initialiser la CA, inspecter des certificats, changer un mot de passe de clé…
- `step-ca` : le serveur d'autorité de certification lui-même.
- `Signed-By` : apt n'accepte que les paquets signés par cette clé.

> [!tip] Pourquoi le dépôt officiel ?
> Les paquets sont **signés** : apt vérifie qu'ils viennent bien de Smallstep et n'ont pas été modifiés. Les correctifs de sécurité arrivent ensuite avec un simple `apt upgrade`.

### 3. Créer le compte de service

```bash
useradd --system --home /etc/step-ca --shell /bin/false step
id step
```

- `--system` : compte système (UID bas), pas une vraie personne.
- `--shell /bin/false` : impossible d'ouvrir une session avec ce compte.

> [!tip] Pourquoi un compte dédié ?
> **Moindre privilège** : si step-ca avait une faille, l'attaquant n'aurait que les droits du compte `step`, pas ceux de root. C'est le même principe qu'un compte de service (ou gMSA) dans Active Directory.

### 4. Initialiser la CA

```bash
mkdir /etc/step-ca
export STEPPATH=/etc/step-ca
step ca init --name "Homelab Sophie CA" --dns pki.home.arpa --address ":443" --provisioner admin@home.arpa --deployment-type standalone --acme
```
Au mot de passe demandé : coller 🔵 **intermédiaire**.

| Option | Signification |
|---|---|
| `STEPPATH` | Dossier où step range configuration, certificats, clés et base de données |
| `--name` | Nom de la CA, repris dans les certificats racine et intermédiaire |
| `--dns pki.home.arpa` | Nom sous lequel les clients joindront la CA |
| `--address ":443"` | Écoute sur toutes les interfaces, port HTTPS |
| `--provisioner admin@home.arpa` | Premier provisioner (JWK) pour l'administration |
| `--deployment-type standalone` | CA autonome, sans service cloud Smallstep |
| `--acme` | Ajoute un provisioner **ACME** pour l'émission automatique |

Résultat attendu : `Your PKI is ready to go`.

![[pki-01-step-ca-init.png]]
*La CA est créée : certificat et clé racine, certificat et clé intermédiaire, base de données et fichiers de configuration.*

Copier la **Root fingerprint** dans les **Notes** de l'entrée « PKI - clé racine (hors ligne) », puis **Ctrl+S**.

Fichiers créés :

| Fichier | Contenu | Sensible ? |
|---|---|---|
| `certs/root_ca.crt` | Certificat racine | Non (public) |
| `secrets/root_ca_key` | Clé privée racine | **Oui — va sortir du serveur** |
| `certs/intermediate_ca.crt` | Certificat intermédiaire | Non |
| `secrets/intermediate_ca_key` | Clé privée intermédiaire | Oui — reste, chiffrée |
| `config/ca.json` | Configuration du serveur | Non |
| `config/defaults.json` | Valeurs par défaut du client `step` | Non |
| `db/` | Base des certificats émis (badger) | Non |

### 5. Donner un mot de passe propre à la clé racine

À l'initialisation, racine et intermédiaire reçoivent **le même** mot de passe. On les sépare :
```bash
step crypto change-pass /etc/step-ca/secrets/root_ca_key
```

| Question affichée | Réponse |
|---|---|
| `Please enter the password to decrypt …` | 🔵 **intermédiaire** (mot de passe actuel) |
| `Please enter the password to encrypt …` | 🔴 **racine** (nouveau) |
| `Would you like to overwrite … [y/n]` | `y` |

**Contrôle** : relancer la même commande et répondre 🔴 **racine** à `decrypt`. S'il passe à `encrypt`, la clé et KeePassXC sont d'accord → **Ctrl+C** pour annuler sans rien changer.

> [!tip] Pourquoi séparer ?
> Le mot de passe intermédiaire sera écrit en clair dans `password.txt` sur le serveur. Si la racine gardait ce même mot de passe, un attaquant qui lit ce fichier pourrait aussi ouvrir la racine. Avec son propre mot de passe, la racine reste protégée même si le serveur tombe.

### 6. Sortir la clé racine du serveur

**Sur pve** :
```bash
pct pull 120 /etc/step-ca/secrets/root_ca_key /root/root_ca_key
pct pull 120 /etc/step-ca/certs/root_ca.crt /root/root_ca.crt
chmod 600 /root/root_ca_key
ls -l /root/root_ca*
```

![[pki-02-extraction-cle-racine.png]]
*La clé racine est en `-rw-------` (lisible par root seul) ; le certificat, public, peut rester lisible par tous.*

- `pct pull <CT> <source> <destination>` : copie un fichier **depuis** un conteneur vers l'hôte.

**Sur le PC** (PowerShell) :
```powershell
cd $HOME\Downloads
scp root@pve.home.arpa:/root/root_ca_key .
scp root@pve.home.arpa:/root/root_ca.crt .
```
`scp` demande la **passphrase de la clé SSH** `id_ed25519` (pve refuse les connexions par mot de passe).

Dans KeePassXC : entrée « PKI - clé racine (hors ligne) » → onglet **Pièces jointes** → **Ajouter** `root_ca_key` et `root_ca.crt` → **OK** → **Ctrl+S** → rouvrir l'entrée et vérifier que les 2 pièces jointes sont là.

Enfin, copier le `.kdbx` sur les **2 clés USB** du coffre (ou **Base de données → Enregistrer une sauvegarde…**).

> [!tip] Pourquoi passer par pve ?
> Le PC se connecte en SSH à pve, pas directement au conteneur : pve sert de **relais**. Le transfert `scp` est chiffré de bout en bout.

> [!warning] Jamais « Exporter » dans KeePassXC
> L'export écrit la base **en clair**. On copie le fichier `.kdbx` ou on utilise « Enregistrer une sauvegarde ».

### 7. Effacer toutes les autres copies de la clé racine

**Sur pve** :
```bash
shred -u /root/root_ca_key /root/root_ca.crt
pct exec 120 -- shred -u /etc/step-ca/secrets/root_ca_key
pct exec 120 -- ls /etc/step-ca/secrets
ls /root
```

![[pki-03-secrets-apres-shred.png]]
*Dans le conteneur, il ne reste que `intermediate_ca_key`. Sur pve, `/root` ne contient plus que d'anciennes sauvegardes de configuration réseau.*

**Sur le PC** : supprimer `Téléchargements\root_ca_key` avec **Maj+Suppr** (sans passer par la corbeille). **Garder** `root_ca.crt` : il est public et servira à l'installation sur les postes.

- `shred -u` : écrase le contenu du fichier plusieurs fois avant de le supprimer, pour qu'il ne soit pas récupérable.
- `pct exec 120 -- <commande>` : exécute une commande dans le conteneur depuis l'hôte.

> [!tip] Pourquoi c'est l'étape la plus importante
> À partir de maintenant, même un attaquant root sur le serveur **ne peut pas** fabriquer une nouvelle autorité de confiance : la clé racine n'existe plus qu'au coffre.

### 8. Créer le fichier de mot de passe de l'intermédiaire

Dans le conteneur :
```bash
install -m 600 /dev/null /etc/step-ca/password.txt
read -rs PW; printf '%s' "$PW" > /etc/step-ca/password.txt; unset PW
```
Après avoir validé la 2ᵉ ligne, le curseur attend sans rien afficher : copier 🔵 **intermédiaire** dans KeePassXC, **clic droit** dans le terminal, **Entrée**.

| Morceau | Rôle |
|---|---|
| `install -m 600 /dev/null fichier` | Crée un fichier vide **déjà** en mode 600 : le secret n'est jamais lisible par d'autres, même une seconde |
| `read -rs PW` | Lit la saisie **sans l'afficher** (`-s`) et sans interpréter les `\` (`-r`) |
| `printf '%s' "$PW" > …` | Écrit exactement le mot de passe, sans espace ni retour à la ligne parasite |
| `unset PW` | Efface la variable de la mémoire du shell |

**Contrôle** — le fichier ouvre-t-il bien la clé ?
```bash
step crypto change-pass /etc/step-ca/secrets/intermediate_ca_key --password-file /etc/step-ca/password.txt
```
S'il demande un **nouveau** mot de passe → le fichier est bon → **Ctrl+C**.

> [!tip] Pourquoi un fichier de mot de passe ?
> Après une coupure de courant, step-ca doit redémarrer **seul**, sans personne pour taper le mot de passe. C'est un compromis assumé : la clé intermédiaire est en ligne (et protégée par les droits du fichier), la racine reste hors ligne.

### 9. Durée des certificats et propriétaire des fichiers

```bash
export STEPPATH=/etc/step-ca
step ca provisioner update acme --x509-default-dur=2160h --x509-max-dur=2160h
chown -R step:step /etc/step-ca
ls -l /etc/step-ca
```

![[pki-04-droits-step.png]]
*La configuration ACME est mise à jour et tous les fichiers appartiennent désormais au compte `step`, en `drwx------`.*

- `2160h` = **90 jours**, comme Let's Encrypt.
- `chown -R step:step` : le compte de service devient propriétaire de la CA ; root n'est plus nécessaire pour la faire tourner.

> [!tip] Pourquoi des certificats courts ?
> Un certificat volé n'est utilisable que jusqu'à son expiration. Avec 90 jours et un renouvellement automatique, la fenêtre d'abus est courte, sans travail supplémentaire.

### 10. Faire de step-ca un service systemd

```bash
cat > /etc/systemd/system/step-ca.service <<'UNIT'
[Unit]
Description=step-ca - Homelab Sophie CA
After=network-online.target
Wants=network-online.target

[Service]
User=step
Group=step
Environment=STEPPATH=/etc/step-ca
WorkingDirectory=/etc/step-ca
ExecStart=/usr/bin/step-ca /etc/step-ca/config/ca.json --password-file /etc/step-ca/password.txt
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=10
AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
NoNewPrivileges=yes
PrivateTmp=yes

[Install]
WantedBy=multi-user.target
UNIT
systemctl daemon-reload
systemctl enable --now step-ca
systemctl status step-ca --no-pager
```

| Directive | Rôle |
|---|---|
| `After/Wants=network-online.target` | Attend que le réseau soit prêt avant de démarrer |
| `User=step` / `Group=step` | Le service tourne avec le compte de service, pas root |
| `Environment=STEPPATH=…` | Indique à step-ca où est sa configuration |
| `--password-file` | Déverrouille la clé intermédiaire sans intervention |
| `ExecReload=… -HUP` | `systemctl reload step-ca` relit la configuration sans couper le service |
| `Restart=on-failure` | Redémarre automatiquement en cas de plantage, 10 s plus tard |
| `AmbientCapabilities=CAP_NET_BIND_SERVICE` | Donne **uniquement** le droit d'écouter sur un port < 1024 (443) |
| `CapabilityBoundingSet=…` | Interdit toute autre capacité Linux |
| `NoNewPrivileges=yes` | Le processus ne pourra jamais obtenir plus de droits |
| `PrivateTmp=yes` | `/tmp` privé, isolé des autres services |
| `WantedBy=multi-user.target` | Démarrage automatique au boot (`enable`) |

![[pki-05-service-actif.png]]
*Le service est `active (running)` sous `/usr/bin/step-ca … --password-file …` et annonce `Serving HTTPS on :443`.*

```bash
step ca health
```
![[pki-06-health-ok.png]]

> [!note] Debian 13 : `/bin` ou `/usr/bin` ?
> `command -v step-ca` peut afficher `/bin/step-ca` : sur Debian 13, `/bin` est un lien vers `/usr/bin`. C'est le même fichier.

---

## Partie B — Faire confiance à la CA

### 11. Sur le PC Windows

PowerShell, dans Téléchargements — **vérifier l'empreinte** avant d'installer :
```powershell
cd $HOME\Downloads
(New-Object System.Security.Cryptography.X509Certificates.X509Certificate2 "$PWD\root_ca.crt").GetCertHashString("SHA256")
```
Le résultat (en majuscules) doit être **identique**, caractère pour caractère, à l'empreinte notée dans KeePassXC.

Puis installer dans le magasin de l'utilisateur :
```powershell
Import-Certificate -FilePath "$PWD\root_ca.crt" -CertStoreLocation Cert:\CurrentUser\Root
```

Windows affiche un avertissement : vérifier le nom de la CA et répondre **Oui**.

![[pki-07-windows-avertissement.png]]
*L'empreinte affichée ici est en **SHA-1** : elle est différente de l'empreinte SHA-256 de step, c'est normal (autre algorithme). La vérification se fait sur la SHA-256, avant cette fenêtre.*

![[pki-08-import-certificate.png]]
*Le certificat « Homelab Sophie CA Root CA » est installé dans `Cert:\CurrentUser\Root`.*

- `Cert:\CurrentUser\Root` : magasin « Autorités de certification racines de confiance » du compte Windows. Chrome et Edge l'utilisent.

> [!tip] Pourquoi vérifier l'empreinte ?
> Un certificat racine installé permet de faire passer **n'importe quel site** pour légitime. Si quelqu'un avait remplacé le fichier en route, on installerait sa racine à lui. L'empreinte, notée dans le coffre au moment de la création, prouve qu'on installe bien la sienne.

**Test** : ouvrir `https://pki.home.arpa/health`.

![[pki-09-navigateur-health.png]]
*Réponse `{"status":"ok"}` sans aucune alerte : le navigateur fait confiance au certificat du serveur step-ca, signé par la chaîne de la CA.*

### 12. Sur l'hôte Proxmox

Proxmox doit faire confiance à la CA pour pouvoir lui parler en HTTPS (étape 15). **Sur pve** :
```bash
pct pull 120 /etc/step-ca/certs/root_ca.crt /usr/local/share/ca-certificates/homelab-root-ca.crt
update-ca-certificates
curl https://pki.home.arpa/health
```

![[pki-10-pve-confiance-ca.png]]
*`1 added` : la racine est ajoutée au magasin du système, et `curl` obtient `{"status":"ok"}` sans erreur de certificat. L'avertissement `rehash` sur `ca-certificates.crt` est sans conséquence.*

- `/usr/local/share/ca-certificates/` : dossier Debian des autorités ajoutées à la main (extension `.crt` obligatoire).
- `update-ca-certificates` : régénère la liste des autorités de confiance du système (`/etc/ssl/certs`).
- On ne copie que le **certificat** racine, public — jamais la clé.

---

## Partie C — Premier certificat ACME pour Proxmox

### 13. Autoriser la validation dans OPNsense

**Pare-feu → Alias → +** :

| Nom | Type | Contenu | Description |
|---|---|---|---|
| `PKI` | Hôte(s) | `10.10.20.12` | CA step-ca |
| `CLIENTS_ACME` | Hôte(s) | `10.10.10.2` (puis `10.10.10.3` et `10.10.10.1`) | Machines qui demandent un certificat |

**Pare-feu → Règles → Flottant → +** (activer le **mode avancé** pour voir la Séquence) :

| Champ | Valeur |
|---|---|
| Action | Autoriser |
| Rapide | ✅ |
| Interface (rule) | **ENTREPRISE + SERVERS** |
| Direction | Entrée |
| Version | IPv4 |
| Protocole | **TCP** |
| Source | `PKI` |
| Destination | `CLIENTS_ACME` |
| Port de destination | **HTTP (80)** |
| Séquence | **171** |
| Description | `PKI vers MGMT - validation ACME http-01` |

**Enregistrer** → **Appliquer**.

![[pki-11-regle-opnsense-edition.png]]

![[pki-12-regles-flottantes.png]]
*La règle se place entre « ENTREPRISE vers Pi-hole DNS » (161) et « Bloquer vers réseaux privés » (211).*

> [!tip] Pourquoi la séquence 171 ?
> OPNsense lit les règles dans l'ordre des séquences et, avec **Rapide** coché, **s'arrête à la première qui correspond**. Placée après 211, la règle ne serait jamais lue : le blocage vers les réseaux privés (dont MGMT) l'emporterait. **Les exceptions passent avant l'interdiction générale.**

> [!tip] Pourquoi deux interfaces ?
> Une règle créée avec **une seule** interface est rangée dans l'onglet de cette interface, évalué **après** les règles flottantes. Avec deux interfaces, elle reste flottante. Ajouter ENTREPRISE ne change rien en pratique : la source `PKI` (10.10.20.12) n'existe que dans SERVERS.

> [!tip] Pourquoi un alias `CLIENTS_ACME` ?
> C'est une **liste** : pour équiper PBS ou un autre service, on ajoute son IP à l'alias sans retoucher la règle. Le principe **refus par défaut** est respecté : une source, une liste de destinations, un port.

Après modification : **exporter la configuration OPNsense chiffrée** sur les 2 clés USB du coffre.

### 14. Autoriser la validation dans le pare-feu Proxmox

Proxmox → nœud **pve** → **Firewall** → **Add** :

| Champ | Valeur |
|---|---|
| Direction | in |
| Enable | ✅ |
| Action | ACCEPT |
| Protocol | tcp |
| Source | `10.10.20.12` |
| Dest. port | `80` |
| Comment | `PKI step-ca - validation ACME http-01` |

![[pki-13-pare-feu-proxmox.png]]
*La règle s'ajoute aux deux accès d'administration existants (SSH et interface web depuis MGMT).*

> [!tip] Pourquoi ouvrir le port 80 ne pose pas de problème
> Rien n'écoute sur le port 80 de pve en temps normal. Proxmox n'y ouvre un mini serveur web que **pendant quelques secondes**, le temps de la validation. Et seule la CA est autorisée à s'y connecter.

### 15. Enregistrer Proxmox auprès de la CA

**Sur pve** :
```bash
pvenode acme account register homelab-ca admin@home.arpa --directory https://pki.home.arpa/acme/acme/directory
```

![[pki-14-acme-compte.png]]
*Pas de conditions d'utilisation sur une CA privée (`No Terms of Service found`) ; le compte est créé : `Registration successful`.*

- `homelab-ca` : nom du compte ACME dans Proxmox.
- `--directory` : adresse ACME de **ma** CA. Sans cette option, Proxmox s'adresserait à Let's Encrypt.

> [!tip] Pourquoi un compte ?
> En ACME, le client s'enregistre d'abord : il génère une **clé de compte** qui signe ensuite toutes ses demandes. La CA sait ainsi qui demande quoi.

### 16. Commander le certificat

```bash
pvenode config set --acme account=homelab-ca --acmedomain0 pve.home.arpa
pvenode acme cert order
```

![[pki-15-acme-commande.png]]
*Déroulé complet : commande, défi http-01 (`Setting up webserver`, `Triggering validation`), domaine validé, CSR, certificat téléchargé, installation et redémarrage de `pveproxy`.*

- `--acme account=…` : compte à utiliser.
- `--acmedomain0 pve.home.arpa` : nom pour lequel demander le certificat (défi http-01 par défaut).
- L'interface web se recharge quelques secondes à la fin : c'est `pveproxy` qui redémarre avec le nouveau certificat.

**Résultat dans le navigateur** (fermer l'onglet puis rouvrir `https://pve.home.arpa:8006`) :

![[pki-16-certificat-pve.png]]
*Certificat émis pour `pve.home.arpa` par « Homelab Sophie CA Intermediate CA », valable du 20/12/2026 au 20/03/2027 (90 jours).*

![[pki-17-connexion-securisee.png]]
*« La connexion est sécurisée » : plus aucune alerte sur l'interface Proxmox.*

---

## Partie D — Certificat ACME pour PBS

Même principe que pour Proxmox, avec **un piège en plus** : le stockage `pbs` de Proxmox avait **épinglé** l'empreinte de l'ancien certificat auto-signé de PBS.

### 17. Ajouter PBS aux clients ACME

OPNsense → **Pare-feu → Alias** → double-clic sur `CLIENTS_ACME` → ajouter `10.10.10.3` → **Enregistrer** → **Appliquer**.

> [!tip] Pourquoi c'est si rapide ?
> La règle flottante 171 autorise déjà la PKI à joindre **les adresses de l'alias** sur le port 80. On complète la liste, on ne touche pas à la règle. PBS n'a pas de pare-feu local activé : rien d'autre à ouvrir.

### 18. PBS doit faire confiance à la CA

Interface PBS → **Administration** → bouton **>_ Shell** (en haut à droite) :
```bash
curl -sk https://pki.home.arpa/roots.pem -o /usr/local/share/ca-certificates/homelab-root-ca.crt
openssl x509 -in /usr/local/share/ca-certificates/homelab-root-ca.crt -noout -fingerprint -sha256
```
Comparer l'empreinte affichée avec celle de KeePassXC (même suite de caractères, en majuscules et séparée par des `:`). Si elle est identique :
```bash
update-ca-certificates
curl https://pki.home.arpa/health
```

![[pki-18-pbs-confiance-ca.png]]
*La racine est ajoutée au magasin de PBS et `curl` joint la CA sans erreur de certificat.*

> [!tip] Pourquoi `curl -k` puis l'empreinte ?
> PBS ne connaît pas encore la CA : le premier téléchargement se fait sans vérification (`-k`). C'est la comparaison de l'empreinte avec celle du coffre qui apporte la preuve qu'il s'agit bien de **ma** racine.

### 19. Enregistrer PBS auprès de la CA et commander le certificat

```bash
proxmox-backup-manager acme account register homelab-ca admin@home.arpa --directory https://pki.home.arpa/acme/acme/directory
```
À la question `Do you want to use external account binding? [y|N]` : taper **N** puis Entrée.

```bash
proxmox-backup-manager node update --acme account=homelab-ca --acmedomain0 pbs.home.arpa
proxmox-backup-manager acme cert order --force
proxmox-backup-manager cert info
```

| Élément | Rôle |
|---|---|
| **EAB** (External Account Binding) | Identifiant supplémentaire exigé par certaines CA commerciales. Inutile avec step-ca |
| `node update --acme …` | Compte ACME à utiliser et nom à certifier |
| `cert order --force` | Force la commande : sans `--force`, PBS ne remplace un certificat que s'il expire dans moins de 30 jours, or l'auto-signé était valable des siècles |
| `cert info` | Affiche l'émetteur et les dates du certificat en place |

![[pki-19-pbs-cert-info.png]]
*Le certificat de `pbs.home.arpa` est émis par « Homelab Sophie CA Intermediate CA », valable 90 jours.*

> [!note] Pas de sortie après `cert order`
> Sur PBS, la commande s'exécute en tâche de fond : le résultat se lit dans `cert info` ou dans le panneau **Tasks** de l'interface.

### 20. Retirer l'empreinte épinglée du stockage `pbs` (indispensable)

**Pourquoi ?** À la création du stockage, Proxmox ne pouvait pas vérifier le certificat auto-signé de PBS : il a retenu son **empreinte exacte** (option `fingerprint`). Avec ACME, le certificat — donc l'empreinte — change à chaque renouvellement : les sauvegardes échoueraient tous les 60 jours. Puisque pve fait confiance à la CA, on retire l'empreinte et on laisse la vérification normale (signature de la CA + nom).

**Pourquoi changer aussi l'adresse ?** Le certificat est émis pour le **nom** `pbs.home.arpa`. Contacté par son IP, PBS présenterait un certificat dont le nom ne correspond pas.

L'option `server` d'un stockage PBS ne peut pas être modifiée avec `pvesm set` : on édite le fichier, **après l'avoir sauvegardé**. Sur pve :
```bash
cp /etc/pve/storage.cfg /root/storage.cfg.avant-acme
sed -i -e '/^pbs: pbs/,/^$/ s/server 10\.10\.10\.3/server pbs.home.arpa/' -e '/^pbs: pbs/,/^$/ {/^\s*fingerprint /d}' /etc/pve/storage.cfg
sed -n '/^pbs:/,/^$/p' /etc/pve/storage.cfg
pvesm status
```

Le bloc doit ressembler à :
```
pbs: pbs
        datastore ssd-backup
        server pbs.home.arpa
        content backup
        encryption-key <EMPREINTE_DE_LA_CLE_DE_CHIFFREMENT>
        prune-backups keep-all=1
        username pve@pbs
```
- La ligne `encryption-key` ne contient que l'**empreinte** de la clé de chiffrement des sauvegardes, pas la clé : on n'y touche pas.

**Test** — une sauvegarde manuelle du conteneur Pi-hole :
```bash
vzdump 110 --storage pbs --mode snapshot
```

![[pki-20-pbs-sauvegarde-test.png]]
*Le stockage `pbs` est actif ; la sauvegarde passe par `pbs.home.arpa`, chiffrée et incrémentale (93 % des données réutilisées), et se termine par `Backup job finished successfully`.*

---

## Partie E — Certificat ACME pour OPNsense

OPNsense n'a pas de client ACME intégré : on utilise le greffon **os-acme-client** (basé sur `acme.sh`). La validation http-01 se fait sur OPNsense **elle-même** : step-ca vient lire le jeton sur `opnsense.home.arpa` (10.10.10.1), port 80.

### 21. Faire confiance à la CA

Ouvrir `root_ca.crt` avec le Bloc-notes, puis **Système → Confiance → Autorités → +** :

| Champ | Valeur |
|---|---|
| Description | `Homelab Sophie CA Root` |
| Méthode | **Importer une autorité de certification existante** |
| Données du certificat | Tout le texte, de `-----BEGIN CERTIFICATE-----` à `-----END CERTIFICATE-----` |
| Clé privée | **Vide** |

> [!warning] La clé privée reste vide
> On importe uniquement le **certificat public** de la racine pour qu'OPNsense lui fasse confiance. La clé privée racine ne quitte jamais le coffre.

### 22. Mettre OPNsense à jour, puis installer le greffon

1. **Snapshot** de la VM 100 dans Proxmox (filet de sécurité).
2. **Système → Micrologiciel → Statut → Vérifier les mises à jour**, puis **Mettre à jour** (passage en 26.7.11_3).
3. **Système → Micrologiciel → Greffons** → lien **Click to view the community plugins** → `os-acme-client` → **+** → attendre `***DONE***`.
4. Recharger complètement l'interface (**Ctrl+Maj+R**) : le menu **Services → Client ACME** apparaît.

> [!tip] Pourquoi mettre à jour d'abord ?
> Les greffons sont compilés pour la **dernière** version d'OPNsense. Le système refuse d'installer un greffon sur une version en retard (`The update to … is required`), pour éviter de mélanger des composants incompatibles.

> [!tip] Pourquoi ce greffon ?
> Proxmox (`pvenode`) et PBS (`proxmox-backup-manager`) ont leur client ACME intégré. Pour OPNsense, `os-acme-client` joue ce rôle et assure le **renouvellement automatique**. Sans lui, il faudrait signer et importer le certificat à la main tous les 90 jours.

### 23. Activer le client et créer le compte

**Services → Client ACME → Paramètres** : cocher **Activer le greffon** (laisser **Renouvellement auto** coché) → **Appliquer**.

**Services → Client ACME → Comptes → +** :

| Champ | Valeur |
|---|---|
| Nom | `homelab-ca` |
| Description | `CA interne step-ca` |
| Adresse de courriel | `admin@home.arpa` |
| ACME CA | **URL personnalisée de l'AC** |
| URL personnalisée de l'AC | `https://pki.home.arpa/acme/acme/directory` |
| Identifiants EAB | Vides |

![[pki-21-opn-compte-acme.png]]

**Sauvegarder**, puis icône **Enregistrer le compte** sur la ligne.

![[pki-22-opn-compte-enregistre.png]]
*Statut `OK (enregistré)` : OPNsense joint la CA en HTTPS et lui fait confiance.*

### 24. Autoriser la validation vers OPNsense

**Pare-feu → Alias** → double-clic sur `CLIENTS_ACME` → ajouter `10.10.10.1` → **Enregistrer** → **Appliquer**.

Vérifier aussi dans **Système → Paramètres → Administration** que **« Désactiver la règle de redirection de l'interface web »** est **décochée** : le greffon a besoin que le port 80 soit écouté pour y détourner la validation.

### 25. Type de défi, automatisme et certificat

**Client ACME → Types de défis → +** :

| Champ | Valeur |
|---|---|
| Nom | `http-01-pki` |
| Type de défi | **HTTP-01** |
| Service HTTP | **OPNsense Web Service** (redirection de port automatique) |
| Interface | **SERVERS** |

> [!tip] Pourquoi l'interface SERVERS ?
> La requête de vérification part de la PKI (`10.10.20.12`, VLAN SERVERS) : c'est sur cette interface qu'OPNsense doit intercepter le port 80 et le rediriger vers son petit serveur interne (port local 43580).

**Client ACME → Automatismes → +** : nom `restart-webgui`, action **Redémarrer l'interface web d'OPNsense**.

**Client ACME → Certificats → +** :

![[pki-23-opn-certificat-formulaire.png]]
*Nom commun `opnsense.home.arpa`, compte `homelab-ca`, défi `http-01-pki`, renouvellement automatique tous les 60 jours, clé RSA 4096 bits, automatisme `restart-webgui`.*

> [!tip] Pourquoi renouveler à 60 jours ?
> Le certificat dure 90 jours : renouveler à 60 laisse **30 jours de marge** pour réagir si un renouvellement échoue.

**Sauvegarder**, puis icône **Émettre ou renouveler le certificat** → **Oui**.

![[pki-24-opn-journal-acme.png]]
*Journal (Client ACME → Fichiers journaux) : certificat émis, importé avec la CA intermédiaire, puis redémarrage de l'interface web par l'automatisme.*

### 26. Utiliser le certificat pour l'interface web

**Système → Paramètres → Administration** → **Certificat SSL** : `opnsense.home.arpa (ACME Client)` → **Enregistrer** (à faire une seule fois : les renouvellements remplacent le certificat au même endroit).

![[pki-25-opn-certificat-webgui.png]]

![[pki-26-opn-connexion-securisee.png]]
*« La connexion est sécurisée » sur `opnsense.home.arpa` (vérifié dans une fenêtre de navigation privée).*

Après la modification : **exporter la configuration OPNsense chiffrée** sur les 2 clés USB du coffre.

---

## Vérification

**Dans le conteneur `pki`** :
```bash
systemctl is-active step-ca          # active
journalctl -u step-ca -n 15          # "Serving HTTPS on :443"
step ca health                       # ok
ls /etc/step-ca/secrets              # intermediate_ca_key uniquement
ls -l /etc/step-ca/password.txt      # -rw------- step step
```

**Sur pve** :
```bash
curl https://pki.home.arpa/health    # {"status":"ok"} sans option -k
pvenode cert info                    # certificat pveproxy : émetteur et dates
```

**Sur le PC** :
- `https://pki.home.arpa/health` → `{"status":"ok"}` sans alerte.
- `https://pve.home.arpa:8006` → cadenas, émetteur « Homelab Sophie CA Intermediate CA ».

**Dans KeePassXC** :
- « PKI - clé racine (hors ligne) » : mot de passe + empreinte en Notes + 2 pièces jointes.
- « PKI - mot de passe intermédiaire (password.txt) » : mot de passe.
- `.kdbx` à jour sur les **2 clés USB**.

---

## Exploitation au quotidien

| Sujet | Comportement |
|---|---|
| **Renouvellement** | Automatique partout, environ tous les 60 jours : `pve-daily-update` (Proxmox), tâche quotidienne de PBS, planification du greffon ACME (OPNsense) |
| **Redémarrage du serveur** | step-ca redémarre seul (`enable` + `password-file`) |
| **Mise à jour** | `apt update && apt upgrade` dans le conteneur, puis `systemctl restart step-ca` |
| **Sauvegarde** | Le CT 120 est sauvegardé chaque nuit par PBS ([[Installer Proxmox Backup Server et automatiser les sauvegardes]]) ; la racine, elle, est au coffre |
| **Nouveau poste** | Copier `root_ca.crt`, **vérifier l'empreinte**, l'installer dans le magasin racine |
| **Nouveau service** | Ajouter son IP à l'alias `CLIENTS_ACME`, autoriser le port 80 depuis `10.10.20.12` sur son pare-feu local, faire confiance à la racine, puis configurer son client ACME |

> [!warning] Clients qui « épinglent » une empreinte
> Certains clients retiennent l'empreinte exacte d'un certificat plutôt que la CA (exemple : le stockage `pbs` dans Proxmox). À chaque renouvellement, l'empreinte change et la connexion casse. Quand le client fait confiance à la CA, on retire l'empreinte épinglée.

---

## Dépannage

| Symptôme | Cause probable | Solution |
|---|---|---|
| Service en boucle, journal `decryption password incorrect` | `password.txt` ne contient pas le mot de passe de la clé intermédiaire | `systemctl stop step-ca`, réécrire le fichier avec `read -rs` (étape 8), tester avec `--password-file`, puis `systemctl restart step-ca` |
| `change-pass` refuse un mot de passe correct | Presse-papiers KeePassXC vidé après 10 s | Recopier et coller immédiatement |
| `step ca health` : `connection refused` | Service arrêté ou en échec | `journalctl -u step-ca -n 15` pour lire l'erreur |
| `bash: pct: command not found` | Commande tapée dans le conteneur | `exit` pour revenir sur `root@pve` |
| `exit` dans la console du CT affiche `pki login:` | On était dans la **console** du conteneur, pas dans `pct enter` | Shell du nœud pve → `pct enter 120` |
| `scp` : `Permission denied (publickey)` | Mauvaise passphrase de clé SSH (pve refuse les mots de passe) | Saisir la passphrase de `id_ed25519` (KeePassXC) |
| `curl: (60) unable to get local issuer certificate` | La machine ne connaît pas la racine | Étape 12 (Linux) ou 11 (Windows) |
| Commande ACME : validation `invalid` ou délai dépassé | Port 80 bloqué entre `10.10.20.12` et le client | Vérifier la règle flottante 171 (avant 211, deux interfaces) et la règle du pare-feu local |
| La règle OPNsense n'apparaît pas dans Flottant | Une seule interface sélectionnée | Ajouter une 2ᵉ interface (ENTREPRISE) |
| PBS : `Certificate does not expire within the next … days, not renewing` | Le certificat auto-signé est encore valable longtemps | `proxmox-backup-manager acme cert order --force` |
| Stockage `pbs` inactif : `fingerprint … not verified, abort!` | Empreinte épinglée de l'ancien certificat | Étape 20 : retirer `fingerprint`, passer `server` à `pbs.home.arpa` |
| `pvesm set pbs --server …` : `Unknown option: server` | Option figée à la création du stockage | Modifier `/etc/pve/storage.cfg` (étape 20) |
| OPNsense : `The update to … is required` en installant un greffon | Version d'OPNsense en retard | Snapshot, mise à jour, puis installation du greffon |
| `os-acme-client` absent de la liste des greffons | Greffons communautaires masqués | Lien **Click to view the community plugins** en bas de la liste |
| Menu Client ACME introuvable après installation | Interface pas rechargée, ou menu Système déplié qui cache la suite | **Ctrl+Maj+R**, replier Système, regarder dans **Services** |
| OPNsense : certificat émis mais toujours « Non sécurisé » | Certificat non sélectionné pour l'interface web, ou Chrome garde l'ancienne connexion | Étape 26, puis tester en navigation privée |
| Chrome affiche encore « Non sécurisé » après l'installation | Ancienne exception en mémoire | Fermer complètement Chrome et le rouvrir |

---

## Glossaire

| Terme | Définition |
|---|---|
| **ACME** | *Automatic Certificate Management Environment* (RFC 8555). Protocole de demande, validation et renouvellement automatiques de certificats, créé pour Let's Encrypt. |
| **Alias (OPNsense)** | Nom donné à une liste d'adresses ou de ports, réutilisable dans les règles de pare-feu. |
| **AD CS** | *Active Directory Certificate Services* : le rôle Windows Server qui fournit une PKI d'entreprise intégrée à Active Directory. |
| **Autorité de certification (CA)** | Entité qui **signe** des certificats et garantit ainsi le lien entre un nom et une clé publique. |
| **CA intermédiaire** | CA signée par la racine, qui signe les certificats du quotidien. Révocable sans toucher aux postes. |
| **CA racine** | Sommet de la chaîne de confiance. Son certificat est installé sur les postes ; sa clé privée est gardée hors ligne. |
| **Capability Linux** | Fragment des pouvoirs de root attribuable séparément, par exemple `CAP_NET_BIND_SERVICE` (écouter sur un port < 1024). |
| **Certificat X.509** | Document électronique qui associe une **clé publique** à une identité (un nom DNS), signé par une CA, avec une date de début et de fin. |
| **Certificate Transparency (CT)** | Journaux publics où les CA publiques inscrivent chaque certificat émis. |
| **Chaîne de confiance** | Suite de signatures qui relie un certificat de serveur à une racine connue du poste. |
| **Clé privée / clé publique** | Paire de clés asymétriques. La privée signe ou déchiffre et reste secrète ; la publique, contenue dans le certificat, permet de vérifier. |
| **Compte de service** | Compte créé uniquement pour faire tourner un logiciel, avec le minimum de droits (`step` ici). |
| **CSR** | *Certificate Signing Request* : demande de signature envoyée à la CA, contenant le nom et la clé publique du demandeur. |
| **Défi http-01** | Méthode de validation ACME : le demandeur publie un jeton sur `http://<nom>/.well-known/acme-challenge/` (port 80) et la CA vient le lire. |
| **Empreinte (fingerprint)** | Condensé (SHA-256 ou SHA-1) d'un certificat. Un seul caractère modifié dans le certificat change complètement l'empreinte : sert à vérifier qu'on a le bon fichier. |
| **home.arpa** | Domaine réservé aux réseaux domestiques (RFC 8375), jamais publié sur Internet. |
| **JWK (provisioner)** | Provisioner step-ca basé sur une clé protégée par mot de passe, utilisé pour l'administration. |
| **KeePassXC** | Gestionnaire de mots de passe hors ligne ; base `.kdbx` chiffrée. Ici, le « coffre de secours ». |
| **Magasin de certificats** | Liste des autorités auxquelles un système fait confiance (Windows : `Cert:\…\Root` ; Debian : `/etc/ssl/certs`). |
| **Moindre privilège** | Principe : chaque compte ou service n'a que les droits strictement nécessaires. |
| **Mode 600** | Droits Unix `-rw-------` : lecture et écriture pour le propriétaire seul. |
| **PKI** | *Public Key Infrastructure* : ensemble des CA, certificats, règles et outils qui permettent d'établir la confiance entre machines. |
| **Provisioner** | Dans step-ca, une méthode autorisée pour obtenir un certificat (ACME, JWK, OIDC…). |
| **Règle flottante** | Règle OPNsense appliquée à plusieurs interfaces et évaluée avant les règles propres à chaque interface. |
| **Révocation** | Déclaration qu'un certificat ne doit plus être accepté avant sa date d'expiration. |
| **`shred`** | Commande qui écrase un fichier plusieurs fois avant de le supprimer, pour empêcher sa récupération. |
| **step-ca / step-cli** | Serveur de CA et outil en ligne de commande de Smallstep. |
| **systemd** | Gestionnaire de services Linux : démarrage au boot, redémarrage en cas d'échec, journaux (`journalctl`). |
| **TLS / HTTPS** | Protocole de chiffrement des échanges ; HTTPS est HTTP transporté dans TLS. Le certificat prouve l'identité du serveur. |

---

## Voir aussi

- [[Tester la restauration de la PKI depuis Proxmox Backup Server]] — restauration testée de la CA depuis PBS
- [[Tester l'expiration, le renouvellement et la révocation d'un certificat ACME]] — test complet du cycle de vie d'un certificat
- [[Installer Pi-hole dans un LXC Proxmox]] — étape 8 : certificat ACME pour Pi-hole (acme.sh, mode webroot)
- [[Installer Homarr dans une VM Docker sur Proxmox]] — étape 13 : certificat ACME via Caddy (reverse proxy)
- [[Plan d'adressage du lab]]
- [[Résoudre les noms home.arpa du lab]]
- [[Créer les VLAN, le DHCP et les règles de filtrage sur OPNsense]]
- [[Activer le pare-feu Proxmox sans perdre l'accès]]
- [[Sécuriser l'accès SSH à Proxmox par clé]]
- [[Installer Proxmox Backup Server et automatiser les sauvegardes]]
