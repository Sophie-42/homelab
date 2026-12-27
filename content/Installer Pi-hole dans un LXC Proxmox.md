---
type: procédure
domaine: Réseau
os: Proxmox VE 9.3 / Debian 13 / OPNsense 26.7
tags: [homelab, pi-hole, dns, lxc, proxmox, opnsense, filtrage, https, acme, pki]
source: discussion Claude
statut: validée
créé: 2026-12-11
---

# Installer Pi-hole dans un LXC Proxmox

> [!info] Objectif
> Installer Pi-hole, un **DNS filtrant** qui bloque publicités et traqueurs, dans un conteneur LXC du VLAN SERVERS, puis le distribuer comme DNS aux réseaux du lab via le DHCP d'OPNsense, et publier son interface en HTTPS avec un certificat de la CA interne.

## Contexte du lab

| Élément | Valeur |
|---|---|
| Conteneur | CT **110** — `pihole` — Debian 13, non privilégié |
| Réseau | `vmbr1`, VLAN **20** (SERVERS) |
| IP fixe | `10.10.20.10/24` — passerelle `10.10.20.1` |
| Interface web | `https://pihole.home.arpa/admin` (certificat de la CA interne, étape 8) |
| Chaîne DNS | clients → **Pi-hole** (filtre) → **Unbound** sur OPNsense `10.10.20.1` (résout) → Internet |
| Clients | MGMT, SERVERS, ENTREPRISE — **pas ATTAQUE** (isolé) |

## Prérequis

- VLAN et DHCP en place : [[Créer les VLAN, le DHCP et les règles de filtrage sur OPNsense]]
- Template `debian-13-standard` téléchargé dans `local`
- Accès distant au VLAN SERVERS : [[Accéder au lab à distance avec Tailscale sur OPNsense]]

## Étapes

### 1. Créer le conteneur
Proxmox → **Create CT** :

| Onglet | Réglage |
|---|---|
| General | CT ID `110`, Hostname `pihole`, **Unprivileged** ✅, mot de passe `<MOT_DE_PASSE>` (KeePassXC) |
| Template | `local` → `debian-13-standard` |
| Disks | `local-lvm`, 4 Go |
| CPU | 1 cœur |
| Memory | 512 Mo RAM, 512 Mo swap |
| Network | Bridge `vmbr1`, **VLAN Tag 20**, IPv4 Static `10.10.20.10/24`, Gateway `10.10.20.1`, IPv6 None |
| DNS | Domain `home.arpa`, Server `10.10.20.1` |
| Confirm | Start after created ❌ |

Vérifier sur l'écran **Confirm** que `net0` contient bien `tag=20`.

Puis **CT 110 → Options** : **Start at boot = Yes**, **Start/Shutdown order = 2** (après OPNsense).

### 2. Vérifier le réseau et mettre à jour
Démarrer le CT, puis **Console** (root) :

```bash
ip -4 addr show eth0
ping -c 2 debian.org
apt update && apt full-upgrade -y
```

> [!note]
> `ping 10.10.20.1` ne répond pas : normal, la règle « bloquer vers réseaux privés » n'autorise vers OPNsense que le DNS (port 53).

### 3. Installer Pi-hole
Télécharger le script avant de l'exécuter (permet de le lire) :

```bash
apt install -y curl
curl -sSL https://install.pi-hole.net -o basic-install.sh
bash basic-install.sh
```

| Écran | Choix |
|---|---|
| Static IP Needed | **Continue** |
| Interface | `eth0` |
| Upstream DNS Provider | **Custom** → `10.10.20.1` |
| Blocklists | Yes |
| Admin Web Interface | Yes |
| Query Logging | Yes |
| Privacy mode | 0 – Show everything |

### 4. Changer le mot de passe de l'interface web

```bash
pihole setpassword
```

Mot de passe généré et rangé dans KeePassXC (entrée « Pi-hole admin »).

### 5. Accepter les requêtes des autres VLAN
Interface web → **Settings → DNS** → mode **Expert** → **Interface settings : Permit all origins** → **Save & Apply**.
L'accès est contrôlé par OPNsense, Pi-hole n'est pas exposé à Internet.

### 6. Autoriser ENTREPRISE à joindre Pi-hole (OPNsense)
**Pare-feu → Alias → +** : nom `PIHOLE`, type **Hôte(s)**, contenu `10.10.20.10`.

**Pare-feu → Règles → +** :

| Champ | Valeur |
|---|---|
| Interface (rule) | ENTREPRISE, SERVERS (plusieurs interfaces → règle flottante) |
| Rapide | ✅ |
| Action | Autoriser |
| Direction | Entrée |
| Protocole | **TCP/UDP** |
| Source | ENTREPRISE network |
| Destination | `PIHOLE` |
| Port de destination | DOMAIN (53) |
| Description | ENTREPRISE vers Pi-hole DNS |
| Séquence (mode avancé) | `161` |

Ordre final des règles flottantes :

| Séquence | Règle |
|---|---|
| 111 | DNS vers OPNsense |
| **161** | **ENTREPRISE vers Pi-hole DNS** |
| 211 | Bloquer vers réseaux privés |
| 311 | Accès Internet |

**Appliquer**.

> [!tip]
> Les règles flottantes sont lues **avant** les règles d'interface, et la première règle « rapide » qui correspond l'emporte. Une exception doit donc être flottante et avoir une séquence **inférieure** à celle du blocage.

### 7. Annoncer Pi-hole par le DHCP
**Services → Dnsmasq DNS & DHCP → DHCP options → +**, une option par interface :

| Interface | Type | Option | Valeur | Description |
|---|---|---|---|---|
| ENTREPRISE | Définir | dns-server [6] | `10.10.20.10` | DNS Pi-hole ENTREPRISE |
| SERVERS | Définir | dns-server [6] | `10.10.20.10` | DNS Pi-hole SERVERS |
| LAN | Définir | dns-server [6] | `10.10.20.10` | DNS Pi-hole MGMT |

Ne jamais choisir l'interface **Tout** (ATTAQUE recevrait Pi-hole). **Appliquer**.

### 8. Publier l'interface en HTTPS avec un certificat de la CA interne

> [!info] But
> Remplacer le certificat **autosigné** de Pi-hole (avertissement du navigateur) par un certificat **signé par la CA du lab** (step-ca), obtenu et **renouvelé automatiquement** par le protocole ACME. Résultat : `https://pihole.home.arpa/admin` avec un cadenas, sans aucune action manuelle tous les 90 jours.

**Principe** : Pi-hole v6 intègre son propre serveur web, qui écoute déjà en HTTPS (port 443). Il suffit de lui fournir le bon certificat. Le client ACME **acme.sh** demande le certificat à step-ca, qui vérifie la demande avec le défi **http-01** (il vient lire un petit fichier sur `http://pihole.home.arpa/.well-known/acme-challenge/…`).

> [!note] Pourquoi aucune règle de pare-feu ?
> La PKI (`10.10.20.12`), Pi-hole (`10.10.20.10`) et Zabbix (`10.10.20.13`) sont tous dans le VLAN SERVERS : ils se parlent directement, sans passer par OPNsense.

#### 8.1 Préparer (shell de pve)
```bash
pct snapshot 110 avant-https
pct exec 110 -- /usr/local/bin/pihole -v
getent hosts pihole.home.arpa
ls /usr/local/share/ca-certificates/
```
- **Snapshot** : retour arrière possible en une commande avant toute modification.
- **`pihole -v`** : vérifier qu'on est en **v6** (la configuration HTTPS diffère en v5). Avec `pct exec`, donner le **chemin complet** (`/usr/local/bin/pihole`), sinon : `Failed to exec "pihole"`.
- **`getent hosts`** : le nom doit répondre `10.10.20.10`, sinon la CA ne pourra pas joindre Pi-hole.
- **`ls`** : nom du fichier de la racine sur pve (`homelab-root-ca.crt`).

#### 8.2 Faire confiance à la CA dans le conteneur (shell de pve)
```bash
pct push 110 /usr/local/share/ca-certificates/homelab-root-ca.crt /usr/local/share/ca-certificates/homelab-root-ca.crt
pct exec 110 -- update-ca-certificates
pct exec 110 -- curl -sI https://pki.home.arpa/health
```
- `pct push` copie la racine de pve vers le conteneur ; `update-ca-certificates` l'ajoute aux autorités de confiance (`1 added`).
- Test : `HTTP/2 200` **sans erreur de certificat**. Sans cette confiance, acme.sh refuserait de dialoguer avec step-ca.

#### 8.3 Vérifier que le défi http-01 pourra passer (shell de pve)
```bash
pct exec 110 -- /usr/bin/pihole-FTL --config webserver.paths.webroot   # /var/www/html
pct exec 110 -- /usr/bin/pihole-FTL --config webserver.port            # 80o,443os,...
pct exec 110 -- mkdir -p /var/www/html/.well-known/acme-challenge
pct exec 110 -- sh -c 'echo ok > /var/www/html/.well-known/acme-challenge/test'
pct exec 120 -- curl -s http://pihole.home.arpa/.well-known/acme-challenge/test
```
- **webroot** : dossier servi par le serveur web de Pi-hole ; acme.sh y déposera le fichier du défi.
- **port** : `443os` = port 443 en HTTPS (*s = secure*) ; Pi-hole est déjà prêt pour le HTTPS.
- La dernière commande est lancée **depuis la PKI (CT 120)**, comme le fera step-ca : elle doit afficher `ok`.

![[pih-https-01-test-defi.png]]
*Pi-hole sert bien les fichiers de `/var/www/html` : la PKI lit le fichier de test (« ok »).*

#### 8.4 Installer acme.sh (dans le conteneur : `pct enter 110`)
```bash
rm /var/www/html/.well-known/acme-challenge/test
systemctl is-active cron                       # active
curl -fsSL https://get.acme.sh -o /root/get-acme.sh
sh /root/get-acme.sh
```
- **acme.sh** : client ACME léger écrit en shell, sans dépendance. Il s'installe dans `/root/.acme.sh` et ajoute sa **tâche cron** de renouvellement.
- **cron** doit être actif : c'est lui qui lancera le renouvellement automatique.
- Script **téléchargé puis exécuté** (et non `curl … | sh`) : on peut le relire avant de le lancer.

#### 8.5 Demander le certificat à step-ca
```bash
/root/.acme.sh/acme.sh --set-default-ca --server https://pki.home.arpa/acme/acme/directory
/root/.acme.sh/acme.sh --issue -d pihole.home.arpa -w /var/www/html
```
| Option | Rôle |
|---|---|
| `--set-default-ca --server …` | Utiliser **la CA du lab** (par défaut acme.sh s'adresse à ZeroSSL), y compris pour les renouvellements |
| `--issue` | Demander un certificat |
| `-d pihole.home.arpa` | Nom à certifier |
| `-w /var/www/html` | Mode *webroot* : le fichier du défi est déposé là où Pi-hole le sert déjà, sans arrêter Pi-hole ni libérer le port 80 |

Chemin complet `/root/.acme.sh/acme.sh` : l'alias `acme.sh` n'est actif qu'après réouverture du terminal.

![[pih-https-02-certificat-obtenu.png]]
*Compte ACME créé chez step-ca, défi vérifié (`Success`), certificat signé (`Cert success`).*

#### 8.6 Installer le certificat dans Pi-hole
```bash
/usr/bin/pihole-FTL --config webserver.tls.cert          # /etc/pihole/tls.pem
cp /etc/pihole/tls.pem /etc/pihole/tls.pem.autosigne
/usr/bin/pihole-FTL --config webserver.domain pihole.home.arpa
```
- Pi-hole lit son certificat HTTPS dans **`/etc/pihole/tls.pem`** ; on garde une copie de l'ancien.
- **`webserver.domain`** : Pi-hole doit connaître son vrai nom (par défaut `pi.hole`), sinon il considère que le certificat ne correspond pas et en régénère un autosigné.

```bash
/root/.acme.sh/acme.sh --install-cert -d pihole.home.arpa --ecc \
  --key-file /etc/pihole/pihole.home.arpa.key \
  --fullchain-file /etc/pihole/pihole.home.arpa.crt \
  --reloadcmd "cat /etc/pihole/pihole.home.arpa.crt /etc/pihole/pihole.home.arpa.key > /etc/pihole/tls.pem && chown pihole:pihole /etc/pihole/tls.pem && chmod 600 /etc/pihole/tls.pem && systemctl restart pihole-FTL"
```
- **`--install-cert`** copie le certificat (avec l'intermédiaire : *fullchain*) et la clé à leur place, et **mémorise** ces réglages pour chaque renouvellement.
- **`--ecc`** : le certificat a une clé à courbe elliptique (choix par défaut d'acme.sh).
- **`--reloadcmd`**, lancée après chaque obtention de certificat :
  - Pi-hole attend **un seul fichier** contenant certificat **et** clé → `cat` des deux dans `tls.pem` ;
  - `chown` + `chmod 600` : seul l'utilisateur `pihole` peut le lire (il contient une **clé privée**) ;
  - redémarrage de FTL pour charger le certificat (coupure DNS de 2 à 3 secondes).

![[pih-https-03-installation.png]]
*Certificat et clé installés, commande de rechargement exécutée (`Reload successful`).*

#### 8.7 Vérifier
```bash
systemctl is-active pihole-FTL
echo | openssl s_client -connect pihole.home.arpa:443 -servername pihole.home.arpa 2>/dev/null | openssl x509 -noout -issuer -subject -dates
crontab -l | grep acme
```
- `openssl s_client` se connecte comme un navigateur et affiche le certificat **réellement servi**.
- La tâche cron passe 4 fois par jour (01:13, 07:13, 13:13, 19:13) ; acme.sh renouvelle environ 30 jours après l'émission, soit quand il reste environ 60 jours (date visible avec `acme.sh --list`, colonne *Renew*), puis relance Pi-hole grâce à la `reloadcmd`. Les autres clients du lab attendent qu'il ne reste que 30 jours : chaque client a son propre seuil.

![[pih-https-04-verification.png]]
*Pi-hole actif ; certificat émis par la CA intermédiaire du lab pour `pihole.home.arpa`, valable 90 jours ; tâche de renouvellement en place.*

Navigateur : `https://pihole.home.arpa/admin` → cadenas, « La connexion est sécurisée ».

![[pih-https-05-navigateur.png]]
*Certificat vu par le navigateur : émis pour `pihole.home.arpa` par « Homelab Sophie CA Intermediate CA », valable du 23/12/2026 au 23/03/2027.*

## Vérification

Dans le CT Pi-hole :

```bash
dig @127.0.0.1 debian.org +short       # vraies adresses IP
dig @127.0.0.1 doubleclick.net +short  # 0.0.0.0 = bloqué
pihole status
```

Depuis un client du VLAN ENTREPRISE (exemple : CT de test 900, commandes lancées depuis le shell de pve) :

```bash
pct set 900 -net0 name=eth0,bridge=vmbr1,hwaddr=<MAC>,ip=dhcp,tag=30
pct reboot 900
pct exec 900 -- ip -4 addr show eth0          # 10.10.30.1xx
pct exec 900 -- cat /etc/resolv.conf          # nameserver 10.10.20.10
pct exec 900 -- getent hosts debian.org       # adresses réelles
pct exec 900 -- getent hosts doubleclick.net  # :: ou 0.0.0.0 = bloqué
```

> [!tip]
> `pct exec` et `pct enter`, lancés depuis le shell de pve, donnent accès au conteneur sans son mot de passe.

Interface web : `https://pihole.home.arpa/admin` (via Tailscale hors du lab).

## Captures de validation

> [!success] Preuves que la procédure a fonctionné

![[pihole-01-conteneur.png]]
*Conteneur Pi-hole non privilégié, IP fixe `10.10.20.10`, VLAN 20.*

![[pihole-02-dig.png]]
*Pi-hole résout `debian.org` et renvoie `0.0.0.0` pour `doubleclick.net` ; le service écoute sur le port 53 et le blocage est actif.*

![[pihole-03-test-pc.png]]
*Depuis le PC, le domaine publicitaire est bloqué (`0.0.0.0`) et un domaine normal est résolu.*

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| CT sur le mauvais réseau | `tag=20` absent de `net0` | Vérifier l'écran Confirm / `pct config 110` |
| Règle OPNsense non enregistrée | Protocole `any` avec un port | Mettre **TCP/UDP** |
| Règle Pi-hole sans effet pour ENTREPRISE | Règle d'interface, lue après le blocage flottant | Ajouter une 2e interface (règle flottante) et séquence < 211 |
| Flèche ← : « Cannot move rule to the same spot » | Déplacement par l'interface | Régler directement le champ **Séquence** |
| Clients d'un autre VLAN sans réponse DNS | Pi-hole limité au réseau local | Settings → DNS → **Permit all origins** |
| `Failed to exec "pihole"` avec `pct exec` | `pct exec` ne connaît pas `/usr/local/bin` | Chemin complet : `pct exec 110 -- /usr/local/bin/pihole …` |
| acme.sh : erreur de certificat en contactant `pki.home.arpa` | Racine de la CA absente du conteneur | Étape 8.2 (`pct push` + `update-ca-certificates`) |
| Le navigateur affiche encore l'ancien certificat | Cache du navigateur | Fenêtre de navigation privée |
| Certificat autosigné revenu après redémarrage | `webserver.domain` différent du nom du certificat | `pihole-FTL --config webserver.domain pihole.home.arpa`, puis `acme.sh --install-cert …` à nouveau |

> [!warning] Bonnes pratiques
> - Ne jamais faire `curl … | bash` à l'aveugle : télécharger le script, puis l'exécuter.
> - Changer tout mot de passe apparu à l'écran ou dans une capture.
> - Ne pas enregistrer les mots de passe d'administration dans le gestionnaire du navigateur : KeePassXC uniquement.

## Définitions

- **Pi-hole** : serveur DNS qui répond `0.0.0.0` aux domaines de publicité et de pistage.
- **DNS filtrant** : DNS qui refuse de résoudre certains domaines.
- **Unbound** : résolveur DNS d'OPNsense, il interroge les serveurs racines.
- **FTL** : moteur DNS de Pi-hole (*Faster Than Light*).
- **LXC** : conteneur Linux, plus léger qu'une VM (partage le noyau de l'hôte).
- **Non privilégié** : le root du conteneur n'est pas le root de l'hôte.
- **Alias** : nom donné à une adresse ou un groupe d'adresses dans OPNsense.
- **Règle flottante** : règle OPNsense appliquée à plusieurs interfaces, lue avant les règles d'interface.
- **Séquence** : numéro d'ordre d'une règle ; la plus petite est lue en premier.
- **Option DHCP 6 (dns-server)** : indique aux clients le serveur DNS à utiliser.
- **dig / getent** : outils pour interroger le DNS en ligne de commande.
- **ACME** : protocole d'obtention et de renouvellement automatiques de certificats.
- **acme.sh** : client ACME écrit en shell.
- **Défi http-01** : la CA vérifie qu'on contrôle le nom en lisant un fichier sur `http://<nom>/.well-known/acme-challenge/`.
- **Webroot** : dossier servi par le serveur web, où le client ACME dépose le fichier du défi.
- **Fullchain** : certificat du serveur suivi du certificat de l'intermédiaire.
- **cron** : planificateur de tâches Linux.
- **openssl s_client** : client TLS en ligne de commande, affiche le certificat présenté par un serveur.

## Voir aussi

- [[Créer les VLAN, le DHCP et les règles de filtrage sur OPNsense]]
- [[Accéder au lab à distance avec Tailscale sur OPNsense]]
- [[Installer OPNsense en VM sur Proxmox]]
- [[Créer une PKI interne avec step-ca]]
- [[Installer Zabbix 8.0 dans une VM Debian]] (surveillance des certificats)
