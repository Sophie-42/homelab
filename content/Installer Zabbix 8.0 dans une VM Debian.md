---
type: procédure
domaine: Supervision
os: Proxmox VE 9.3 / Debian 13 / Zabbix 8.0 LTS / PostgreSQL / Nginx
tags: [homelab, zabbix, supervision, debian, postgresql, nginx, certbot, acme, pki, certificats, agent2]
source: discussion Claude + dépôt officiel Zabbix
statut: validée
créé: 2026-12-22
---

# Installer Zabbix 8.0 dans une VM Debian

> [!info] Objectif
> Installer le serveur de supervision **Zabbix 8.0 LTS** dans une VM Debian 13 du VLAN SERVERS, avec une base **PostgreSQL** et une interface web **Nginx**, puis publier cette interface en **HTTPS** avec un certificat délivré automatiquement par la PKI interne (step-ca).

> [!abstract] Résultat obtenu
> - VM `zabbix.home.arpa` (VMID 103) en `10.10.20.13`, compte root désactivé, administration par `sudo`.
> - Zabbix 8.0 LTS opérationnel, mot de passe par défaut du compte `Admin` remplacé.
> - Racine de la CA installée et vérifiée : Zabbix pourra juger valides les certificats du lab.
> - `https://zabbix.home.arpa` avec un certificat de 90 jours signé par la CA, renouvelé automatiquement par certbot.
> - Agent 2 actif ; certificats d'OPNsense, Proxmox et PBS surveillés (alerte 20 jours avant expiration).

> [!tip] Pourquoi Zabbix ?
> La supervision est la phase 5 du lab : être prévenue **avant** qu'une panne se voie (disque plein, service arrêté, certificat qui expire). Zabbix est libre, très utilisé en entreprise et dans les collectivités, et c'est l'outil vu en formation.

> [!tip] Pourquoi la version 8.0 LTS ?
> **LTS** = *Long Term Support*. La 8.0 est sortie le 5 novembre 2026 et reste pleinement supportée jusqu'au 30 novembre 2029 : c'est le meilleur choix pour une installation neuve. La 7.0 LTS fonctionne aussi mais arrive à mi-vie.

---

## Contexte du lab

| Élément | Valeur |
|---|---|
| VM | **103** — `zabbix.home.arpa` — Debian 13 (netinst) |
| Ressources | 2 cœurs (`x86-64-v2-AES`), 4 Go RAM, disque 32 Go |
| Réseau | `vmbr1`, VLAN **20** (SERVERS) |
| IP fixe | `10.10.20.13/24` — passerelle `10.10.20.1` — DNS `10.10.20.10` (Pi-hole) |
| Logiciels | Zabbix 8.0 LTS (serveur, interface, agent 2), PostgreSQL, Nginx, PHP 8.4 |
| Interface web | `https://zabbix.home.arpa` |
| Comptes | `sophie` (sudo) · base `zabbix` (PostgreSQL) · `Admin` (interface Zabbix) |
| Secrets | KeePassXC : « VM Zabbix - sophie », « Zabbix - base PostgreSQL », « Zabbix - Admin » |

## Prérequis

- VLAN SERVERS et Pi-hole opérationnels : [[Créer les VLAN, le DHCP et les règles de filtrage sur OPNsense]] · [[Installer Pi-hole dans un LXC Proxmox]]
- PKI interne en service : [[Créer une PKI interne avec step-ca]]
- ISO `debian-13.8.0-amd64-netinst.iso` téléversée dans `local` et **empreinte SHA-256 vérifiée**

> [!warning] Mots de passe
> Chaque mot de passe est **généré et enregistré dans KeePassXC avant** d'être tapé. Aucun secret n'est écrit dans ce wiki.

---

## Étapes

### 1. Déclarer le nom dans le DNS

OPNsense → **Services → Unbound DNS → Substitutions** → `zabbix` / `home.arpa` → `10.10.20.13` → **Appliquer**.

> [!tip] Pourquoi d'abord ?
> Le nom `zabbix.home.arpa` servira à se connecter, et surtout au **certificat HTTPS** : la CA vérifie le nom, pas l'adresse.

### 2. Créer la VM

Proxmox → **Create VM** :

| Onglet | Réglage | Pourquoi |
|---|---|---|
| General | VMID 103, nom `zabbix.home.arpa` | |
| OS | ISO Debian 13 netinst | Image minimale : on n'installe que le nécessaire |
| System | **QEMU Agent** ✅ | Arrêts propres et sauvegardes cohérentes depuis Proxmox |
| Disks | 32 Go, `local-lvm`, iothread | Base de données + historique des mesures |
| CPU | 2 cœurs, type `x86-64-v2-AES` | Modèle générique avec chiffrement AES accéléré |
| Memory | 4096 Mo | Serveur + PostgreSQL + PHP |
| Network | `vmbr1`, **VLAN Tag 20** | Réseau SERVERS |

![[zbx-01-vm-confirm.png]]
*Récapitulatif avant création.*

> [!tip] Pourquoi une VM et pas un conteneur LXC ?
> Zabbix associe plusieurs services (serveur, base, web). Une VM offre une **meilleure isolation** et des mises à jour sans contrainte liée au noyau partagé de Proxmox.

### 3. Installer Debian

| Écran | Réponse |
|---|---|
| Langue / clavier | Français / **Français** (vérifier en tapant `azerty` dans un champ visible) |
| Nom de machine / domaine | `zabbix` / `home.arpa` |
| Mot de passe root | **Laisser vide** |
| Utilisateur | `sophie` (mot de passe KeePassXC) |
| Partitionnement | Assisté, disque entier, tout dans une partition |
| Logiciels | **Uniquement** « serveur SSH » et « utilitaires usuels du système » |
| GRUB | Oui, sur `/dev/sda` |

> [!tip] Pourquoi laisser le mot de passe root vide ?
> Debian **désactive** alors le compte root et donne le droit d'administrer à `sophie` via **`sudo`**. Le compte root, connu de tous les attaquants, ne peut plus être visé ; chaque commande d'administration est **tracée** avec le nom de la personne. C'est le moindre privilège.

> [!tip] Pourquoi aucune interface graphique ?
> Moins de logiciels = moins de failles et moins de mémoire utilisée. Tout se fait en SSH et depuis le navigateur.

> [!note] Console Proxmox
> La console web de Proxmox (noVNC) **ne permet pas le collage**. On se connecte donc en SSH depuis PowerShell (`ssh sophie@<ip>`), où le collage du mot de passe fonctionne.

### 4. Mises à jour et agent QEMU

```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y qemu-guest-agent curl
sudo systemctl enable --now qemu-guest-agent
```
- `full-upgrade` : installe toutes les mises à jour de sécurité.
- `qemu-guest-agent` : permet à Proxmox de voir l'IP de la VM, de l'éteindre proprement et de figer le disque pendant une sauvegarde.
- `sudo` garde le mot de passe en mémoire 15 minutes : coller **une commande `sudo` à la fois** (sinon la question du mot de passe peut avaler la ligne suivante).

### 5. Fixer l'adresse IP

```bash
sudo cp /etc/network/interfaces /root/interfaces.avant-ip-fixe
sudo sed -i 's/^iface ens18 inet dhcp/iface ens18 inet static\n    address 10.10.20.13\/24\n    gateway 10.10.20.1/' /etc/network/interfaces
cat /etc/network/interfaces
```
Fin du fichier attendue :
```
iface ens18 inet static
    address 10.10.20.13/24
    gateway 10.10.20.1
```
DNS, puis application et redémarrage :
```bash
printf 'search home.arpa\nnameserver 10.10.20.10\n' | sudo tee /etc/resolv.conf
sudo reboot
```
Après redémarrage (`ssh sophie@zabbix.home.arpa`) :
```bash
ip -br a
pgrep -a dhcpcd
cat /etc/resolv.conf
```

![[zbx-02-ip-fixe.png]]
*Une seule adresse sur `ens18` : `10.10.20.13/24`.*

- `pgrep -a dhcpcd` ne doit **rien** afficher : le client DHCP de Debian 13 (`dhcpcd`) ne tourne plus et ne réécrira plus `/etc/resolv.conf`. S'il tourne : `sudo systemctl disable --now dhcpcd`, puis réécrire `resolv.conf`.

> [!tip] Pourquoi une IP fixe ?
> Un serveur de supervision doit toujours être au même endroit : les agents des autres machines y envoient leurs données, et son nom DNS pointe sur cette adresse.

### 6. Réserver l'adresse dans le DHCP d'OPNsense

**Services → Dnsmasq DNS & DHCP → Baux** → sur la ligne `zabbix`, bouton **+** (transformer en réservation) : adresse IP **`10.10.20.13`**, nom d'hôte `zabbix`, description `VM Zabbix - IP fixe` → **Enregistrer** → **Appliquer**.

Puis vider les caches DNS : **Services → Unbound DNS → Général** → icône **⟳** (en haut à droite de la page), et sur pve :
```bash
pct exec 110 -- /usr/local/bin/pihole reloaddns
pct exec 120 -- getent hosts zabbix.home.arpa
```

![[zbx-03-dns-pki.png]]
*Depuis la PKI, `zabbix.home.arpa` est bien résolu en `10.10.20.13`.*

> [!tip] Pourquoi cette réservation ?
> Si la VM a reçu une adresse DHCP pendant l'installation, le DHCP a **publié son nom** avec cette ancienne adresse. La réservation associe désormais la VM (son adresse MAC) à `10.10.20.13` : le nom est publié avec la bonne adresse, et l'IP est documentée dans OPNsense.

### 7. Faire confiance à la CA interne

```bash
sudo curl -sk https://pki.home.arpa/roots.pem -o /usr/local/share/ca-certificates/homelab-root-ca.crt
openssl x509 -in /usr/local/share/ca-certificates/homelab-root-ca.crt -noout -fingerprint -sha256
```
Comparer l'empreinte avec celle de KeePassXC. Si elle est identique :
```bash
sudo update-ca-certificates
curl https://pki.home.arpa/health
```

![[zbx-04-racine-ca.png]]

> [!tip] Pourquoi c'est indispensable ici ?
> Zabbix va **surveiller les certificats** de Proxmox, PBS, OPNsense… Pour les juger valides, il doit faire confiance à la racine qui les a signés. Cette confiance sert aussi à certbot (étape 12) pour parler à la CA en HTTPS.

### 8. Ajouter le dépôt officiel Zabbix 8.0 et installer les paquets

```bash
cd /tmp
curl -4 -LO https://repo.zabbix.com/zabbix/8.0/release/debian/pool/main/z/zabbix-release/zabbix-release_latest_8.0+debian13_all.deb
sudo dpkg -i zabbix-release_latest_8.0+debian13_all.deb
sudo apt update
```

![[zbx-05-depot-zabbix.png]]
*`apt update` lit maintenant le dépôt `repo.zabbix.com/zabbix/8.0/stable/debian trixie`.*

```bash
sudo apt install -y postgresql zabbix-server-pgsql zabbix-frontend-php php8.4-pgsql zabbix-nginx-conf zabbix-sql-scripts zabbix-agent2
cd ~
```

| Paquet | Rôle |
|---|---|
| `zabbix-release` | Ajoute le dépôt Zabbix **et sa clé de signature** : chaque paquet est vérifié |
| `postgresql` | Base de données : configuration et historique des mesures |
| `zabbix-server-pgsql` | Le serveur : collecte, calculs, alertes |
| `zabbix-frontend-php` + `php8.4-pgsql` | L'interface web (PHP) et son accès à PostgreSQL |
| `zabbix-nginx-conf` | Configuration Nginx prête à l'emploi pour l'interface |
| `zabbix-sql-scripts` | Script de création des tables |
| `zabbix-agent2` | L'agent : surveille la VM elle-même et vérifiera les certificats |

- `curl -4` force l'IPv4 : la VM n'a pas d'IPv6 vers Internet.
- On travaille dans `/tmp` (fichiers temporaires) le temps du téléchargement.

### 9. Créer la base de données

```bash
sudo -u postgres createuser --pwprompt zabbix
sudo -u postgres createdb -O zabbix zabbix
zcat /usr/share/zabbix/sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix
```

| Commande | Rôle |
|---|---|
| `sudo -u postgres` | Agit en tant que `postgres`, l'administrateur de PostgreSQL |
| `createuser --pwprompt zabbix` | Crée le **compte de service** `zabbix` avec un mot de passe (KeePassXC) |
| `createdb -O zabbix zabbix` | Crée la base `zabbix` dont ce compte est propriétaire |
| `zcat … \| psql zabbix` | Décompresse et exécute le script qui crée toutes les tables |

![[zbx-06-import-schema.png]]
*L'import se termine par `COMMIT`.*

> [!tip] Pourquoi un compte dédié ?
> Zabbix n'a accès qu'à **sa** base, ni aux autres ni à l'administration de PostgreSQL : moindre privilège.

### 10. Configurer le serveur Zabbix et Nginx

Mot de passe de la base, écrit sans être affiché (coller dans l'invite cachée puis Entrée) :
```bash
read -rs PW; echo "DBPassword=$PW" | sudo tee -a /etc/zabbix/zabbix_server.conf >/dev/null; unset PW
sudo grep -c '^DBPassword=' /etc/zabbix/zabbix_server.conf
```
Résultat attendu : `1`.

> [!tip] Retrouver ce mot de passe
> En cas de perte dans KeePassXC : `sudo grep '^DBPassword=' /etc/zabbix/zabbix_server.conf`, puis `clear` pour l'effacer de l'écran.

Nginx — écoute sur le port 80 sous le nom `zabbix.home.arpa`, site par défaut retiré :
```bash
sudo sed -i 's/^#\s*listen\s*8080;/        listen 80;/; s/^#\s*server_name\s*example.com;/        server_name zabbix.home.arpa;/' /etc/zabbix/nginx.conf
sudo rm /etc/nginx/sites-enabled/default
grep -E 'listen|server_name' /etc/zabbix/nginx.conf
sudo nginx -t
```

![[zbx-07-nginx-conf.png]]

![[zbx-08-nginx-test.png]]
*`nginx -t` teste la configuration avant de l'appliquer.*

### 11. Démarrer les services et terminer l'assistant web

```bash
sudo systemctl restart zabbix-server zabbix-agent2 nginx php8.4-fpm
sudo systemctl enable zabbix-server zabbix-agent2 nginx php8.4-fpm
systemctl is-active zabbix-server zabbix-agent2 nginx php8.4-fpm
```

![[zbx-09-services-actifs.png]]
*Les quatre services sont actifs ; `enable` les fait démarrer au boot.*

Assistant web : `http://10.10.20.13` (Chrome force souvent le HTTPS sur un nom : l'adresse IP évite le problème tant que le certificat n'est pas en place).

![[zbx-10-prerequis.png]]
*Tous les prérequis sont OK.*

| Écran | Réponse |
|---|---|
| Base de données | PostgreSQL, `localhost`, port `0` (défaut), base `zabbix`, utilisateur `zabbix`, mot de passe KeePassXC, stockage **Texte brut**, chiffrement TLS **décoché** |
| Paramètres | Nom du serveur `Homelab Sophie`, fuseau **Europe/Paris** |

![[zbx-11-resume.png]]

![[zbx-12-installe.png]]

> [!tip] Pourquoi pas de chiffrement TLS vers la base ?
> L'interface, le serveur et PostgreSQL sont **sur la même machine** : la connexion ne quitte jamais la VM. Le chiffrement qui compte — navigateur ↔ Zabbix — est assuré par le HTTPS (étape 12).

**Immédiatement** : se connecter avec `Admin` / `zabbix`, puis **Utilisateurs → Utilisateurs → Admin → Changer le mot de passe** (mot de passe KeePassXC « Zabbix - Admin »).

> [!warning] Mot de passe par défaut
> `Admin` / `zabbix` est identique sur toutes les installations Zabbix du monde : c'est le premier essayé par les robots.

### 12. HTTPS avec un certificat de la CA interne (certbot)

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d zabbix.home.arpa --server https://pki.home.arpa/acme/acme/directory -m admin@home.arpa --agree-tos --no-eff-email --redirect
```

| Option | Rôle |
|---|---|
| `--nginx` | certbot modifie lui-même la configuration Nginx pour le HTTPS |
| `-d zabbix.home.arpa` | Nom à certifier |
| `--server …` | Adresse ACME de **la CA interne** (step-ca), au lieu de Let's Encrypt |
| `--agree-tos --no-eff-email` | Pas de question interactive |
| `--redirect` | Redirection automatique HTTP → HTTPS |

![[zbx-13-certbot.png]]
*Certificat reçu (expiration le 22/03/2027), déployé dans Nginx, renouvellement automatique programmé.*

> [!tip] Pourquoi certbot et pas `pvenode` comme sur Proxmox ?
> Le protocole (ACME), la CA (step-ca) et le défi (http-01) sont les mêmes. Seul le **client** change : `pvenode` et `proxmox-backup-manager` sont propres à Proxmox, OPNsense utilise un greffon, et une Debian avec Nginx n'a pas de client intégré. **certbot** est le client ACME de référence sous Linux et configure Nginx tout seul. step-ca reste le **serveur** qui vérifie et signe.

> [!tip] Pourquoi aucune règle de pare-feu à ajouter ?
> La PKI (`10.10.20.12`) et Zabbix (`10.10.20.13`) sont **dans le même VLAN** : step-ca joint Zabbix directement, sans passer par OPNsense.

**Vérifier le renouvellement automatique** (en précisant la CA, sinon la simulation part chez Let's Encrypt) :
```bash
sudo grep server /etc/letsencrypt/renewal/zabbix.home.arpa.conf
sudo certbot renew --dry-run --server https://pki.home.arpa/acme/acme/directory
```

![[zbx-14-renouvellement.png]]
*Le certificat est rattaché à la CA interne et la simulation de renouvellement réussit.*

---

### 13. Surveiller les certificats du lab avec l'agent 2

> [!info] But
> Être alertée **avant** qu'un certificat du lab expire ou devienne invalide. Ils durent 90 jours et se renouvellent seuls : si un renouvellement échoue en silence, Zabbix doit le voir.

**Principe** : l'**agent 2** installé sur la VM Zabbix se connecte lui-même à chaque site HTTPS (`web.certificate.get`), fait la poignée de main TLS et lit le certificat (dates, émetteur, validité de la chaîne). Il n'y a **rien à installer** sur OPNsense, Proxmox ou PBS.

| Site surveillé | Adresse | Port |
|---|---|---|
| OPNsense | `opnsense.home.arpa` (10.10.10.1) | 443 |
| Proxmox VE | `pve.home.arpa` (10.10.10.2) | 8006 |
| PBS | `pbs.home.arpa` (10.10.10.3) | 8007 |
| Pi-hole | `pihole.home.arpa` (10.10.20.10) | 443 |
| Homarr (Caddy) | `homarr.home.arpa` (10.10.20.20) | 443 |
| Uptime Kuma (Caddy) | `kuma.home.arpa` (10.10.20.20) | 443 |

#### 13.1 Vérifier l'agent 2
L'hôte **Zabbix server** (créé par défaut) doit afficher une pastille **ZBX verte** dans *Surveillance → Hôtes* : l'agent répond sur `127.0.0.1:10050`.

#### 13.2 Ouvrir le chemin SERVERS → MGMT (OPNsense)
Zabbix est dans le VLAN SERVERS, les interfaces d'administration dans MGMT. La règle flottante 211 « Bloquer vers réseaux privés » coupe ce chemin : il faut une exception **juste avant**.

**Alias** (*Pare-feu → Alias*) :

| Nom | Type | Contenu |
|---|---|---|
| `ZABBIX` | Hôte(s) | `10.10.20.13` |
| `ADMIN_WEB_MGMT` | Hôte(s) | `10.10.10.1`, `10.10.10.2`, `10.10.10.3` (3 étiquettes séparées) |
| `PORTS_ADMIN_WEB` | Port(s) | `443`, `8006`, `8007` |

Enregistrer **puis cliquer sur Appliquer** dans la liste des alias.

**Règle flottante** (*Pare-feu → Règles → Flottant*) : Autoriser, interfaces **ENTREPRISE + SERVERS**, entrée, **TCP**, source `ZABBIX`, destination `ADMIN_WEB_MGMT`, port `PORTS_ADMIN_WEB`, **séquence 181**, description `Zabbix vers interfaces admin - surveillance certificats`.

> [!tip] Pourquoi comme ça ?
> - **Séquence 181** : avant le blocage 211, juste après la règle PKI (171). Les règles flottantes « rapides » s'arrêtent à la première qui correspond.
> - **Deux interfaces** sélectionnées : la règle reste flottante, comme les autres règles du lab.
> - **Refus par défaut** : une seule source, trois destinations, trois ports. Zabbix ne peut **pas** ouvrir de session SSH vers ces machines.
> - **Alias** plutôt que des adresses en dur : une IP qui change se corrige à un seul endroit.

![[zbx-16-regle-flottante.png]]
*La règle Zabbix (ZABBIX → ADMIN_WEB_MGMT sur PORTS_ADMIN_WEB) est placée avant « Bloquer vers réseaux privés ».*

Exporter ensuite la configuration OPNsense **chiffrée** sur les deux clés du coffre.

#### 13.3 Autoriser Zabbix dans le pare-feu Proxmox
Proxmox a son propre pare-feu au niveau du nœud (refus par défaut). *pve → Firewall → Add* : direction `in`, `ACCEPT`, protocole `tcp`, source `10.10.20.13`, port de destination `8006`, commentaire `Zabbix - surveillance certificat`, case **Enable cochée**.

![[zbx-17-regle-proxmox.png]]
*Règle du pare-feu Proxmox : seul Zabbix est autorisé en plus, et seulement vers le port 8006.*

> [!note] Et PBS ?
> PBS n'a pas de pare-feu local activé dans le lab : la règle OPNsense suffit.

#### 13.4 Tester depuis la VM Zabbix
```bash
curl -m 5 -sI https://pbs.home.arpa:8007 | head -1
curl -m 5 -sI https://pve.home.arpa:8006 | head -1
curl -m 5 -sI https://opnsense.home.arpa | head -1
```
- `-m 5` : abandonne après 5 secondes au lieu d'attendre indéfiniment.
- Toute réponse `HTTP/…` est bonne (400, 501 ou 403 : ces serveurs refusent seulement les requêtes « en-têtes seuls »). Elle prouve que **le réseau passe** et que **le certificat est reconnu** (sinon curl afficherait une erreur de certificat).

![[zbx-18-tests-curl.png]]
*Les trois interfaces répondent depuis Zabbix, sans erreur de certificat.*

#### 13.5 Créer un hôte par certificat
*Collecte de données → Hôtes → Créer un hôte* (puis **Cloner** pour les suivants) :

| Champ | Valeur |
|---|---|
| Nom de l'hôte | `Certificat pve.home.arpa` (puis pbs, opnsense) |
| Modèle | `Website certificate by Zabbix agent 2` |
| Groupe d'hôtes | `Certificats` |
| Interface | **Agent**, IP `127.0.0.1`, port **`10050`** (toujours) |

**Macros** (onglet *Macros*) :

| Macro | pve | pbs | opnsense |
|---|---|---|---|
| `{$CERT.WEBSITE.HOSTNAME}` | `pve.home.arpa` | `pbs.home.arpa` | `opnsense.home.arpa` |
| `{$CERT.WEBSITE.PORT}` | `8006` | `8007` | `443` |
| `{$CERT.EXPIRY.WARN}` | `20` | `20` | `20` |

> [!tip] Pourquoi ces choix ?
> - **Un hôte par site** : chaque certificat a sa date d'expiration et ses propres alertes.
> - **Interface 127.0.0.1:10050** : c'est l'agent **local** de la VM Zabbix qui va lire les certificats ; l'« hôte » sert d'étiquette. Le port 10050 est celui de l'agent, **jamais** celui du site (le site se règle dans les macros).
> - **Macros** : variables du modèle qui disent à l'agent quel site lire et sur quel port.
> - **Alerte à 20 jours** (7 par défaut) : les certificats durent 90 jours et se renouvellent à 60 jours. Si le renouvellement échoue, il reste 30 jours ; une alerte à 20 jours laisse le temps de réparer.

![[zbx-19-hotes-certificats.png]]
*Les trois hôtes « Certificat » : 14 éléments, 5 déclencheurs et une pastille ZBX verte chacun.*

> [!note] Ajout de Pi-hole et Homarr (23/12/2026)
> Hôtes clonés (`Certificat pihole.home.arpa`, `Certificat homarr.home.arpa`), port `443`. **Aucune règle de pare-feu** : ils sont dans le même VLAN SERVERS que Zabbix.

![[zbx-22-cinq-certificats.png]]
*Les cinq certificats du lab surveillés : OPNsense, PBS, Proxmox, Pi-hole et Homarr (Uptime Kuma ajouté ensuite, voir [[Installer Uptime Kuma derrière Caddy sur docker01]]).*

#### 13.6 Comprendre ce que fait le modèle
1. **Get data** (toutes les minutes) lit les macros et prépare la liste du site à surveiller.
2. La **découverte** crée à partir de cette liste l'élément **Get** (agent 2, toutes les 15 min), qui lit le certificat.
3. **12 éléments dépendants** découpent la réponse : *Expires on*, *Valid from*, *Issuer*, *Subject*, *Validation result*, *Fingerprint*…
4. **5 déclencheurs** : expiration proche, certificat expiré, certificat invalide, empreinte modifiée (normal à chaque renouvellement), lecture impossible.

#### 13.7 Allonger le délai d'attente pour OPNsense
OPNsense met plus de 3 secondes à répondre (mesuré : ~7,5 s), alors que l'agent abandonne à 3 s par défaut.
```bash
time curl -m 15 -so /dev/null https://opnsense.home.arpa   # ligne "real" = durée totale
```
*Hôte Certificat opnsense.home.arpa → Découverte → Prototypes d'éléments → « [{#CERT.WEBSITE.ITEMNAME}]: Get »* → **Délai d'attente : Remplacer → `15s`** → Mettre à jour. Puis dans *Dernières données*, cocher l'élément **Get** → **Exécuter maintenant**.

> [!tip] Pourquoi seulement pour OPNsense ?
> Pour les autres, 3 s suffisent : si l'un d'eux devient lent, on veut le savoir. On modifie le **prototype** car l'élément réel est fabriqué par la découverte (Get data tourne chaque minute, la modification est recopiée toute seule).

> [!warning] À suivre
> 7,5 s pour afficher la page de connexion d'OPNsense est anormal (moins d'une demi-seconde attendu) : lenteur à analyser (RAM de la VM, CPU). Pour voir où se perd le temps :
> `curl -so /dev/null -w "dns:%{time_namelookup} tcp:%{time_connect} tls:%{time_appconnect} total:%{time_total}\n" https://opnsense.home.arpa`

#### 13.8 Résultat
*Surveillance → Dernières données*, groupe `Certificats` :

![[zbx-20-certificat-opnsense.png]]
*Certificat d'OPNsense lu par Zabbix : valable du 21/12/2026 au 21/03/2027, émis par « Homelab Sophie CA Intermediate », validation « valid » / « certificate verified successfully ».*

Ce que prouve cette capture :
- **Validation result : valid** → Zabbix fait confiance à la chaîne grâce à la racine installée à l'étape 7.
- **Issuer** = la CA intermédiaire du lab → le certificat vient bien de step-ca.
- **Signature ECDSA-SHA384** (clé de l'intermédiaire) / **clé publique RSA** (clé RSA 4096 d'OPNsense).

#### 13.9 Afficher les certificats sur le tableau de bord
*Tableaux de bord → Modifier le tableau de bord → + Ajouter → Ajouter un widget* :

| Champ | Valeur |
|---|---|
| Type | **Top des éléments** |
| Nom | `Certificats du lab` |
| Groupes d'hôtes | `Certificats` |
| Éléments → Ajouter | `*Expires on*` (afficher comme **Numérique**) |

Puis **Ajouter** et **Sauvegarder les modifications**.

> [!tip] Pourquoi les étoiles ?
> Les éléments portent le nom du site (`[pve.home.arpa:8006]: Expires on`, `[opnsense.home.arpa]: Expires on`…). `*` signifie « n'importe quel texte » : un seul modèle attrape tous les certificats, y compris ceux ajoutés plus tard (Pi-hole, Homarr).

![[zbx-21-tableau-de-bord.png]]
*Widget « Certificats du lab » : les dates d'expiration des trois certificats d'un coup d'œil.*

---

## Vérification

```bash
systemctl is-active zabbix-server zabbix-agent2 nginx php8.4-fpm   # 4 × active
ip -br a                                                            # 10.10.20.13/24 uniquement
systemctl list-timers | grep certbot                                # renouvellement planifié
```
Navigateur : `https://zabbix.home.arpa` → cadenas, « La connexion est sécurisée ».

![[zbx-15-connexion-securisee.png]]

La VM 103 est sauvegardée chaque nuit par PBS (la tâche de 02:00 inclut toutes les machines sauf 101 et 900) : [[Installer Proxmox Backup Server et automatiser les sauvegardes]].

## Dépannage

| Symptôme | Cause probable | Solution |
|---|---|---|
| `Login incorrect` dans la console Proxmox | Le collage ne fonctionne pas dans noVNC | Se connecter en SSH depuis PowerShell et coller le mot de passe |
| Mot de passe de `sophie` perdu | — | VM arrêtée, sur pve : `lvchange -ay pve/vm-103-disk-0`, `losetup -fP --show /dev/pve/vm-103-disk-0`, `mount /dev/loop0p1 /mnt/zbx`, `chroot /mnt/zbx passwd sophie`, puis `umount` et `losetup -d` **avant** de redémarrer la VM |
| Deux adresses IP (fixe + `dynamic`) | Client DHCP encore actif | `sudo reboot` |
| `/etc/resolv.conf` vide (`Generated by dhcpcd`) | dhcpcd a réécrit le fichier | Réécrire le fichier, vérifier `pgrep -a dhcpcd` |
| `curl: (6) Could not resolve host` | DNS de la VM absent, ou premier essai en délai dépassé | Vérifier `resolv.conf`, `getent hosts <nom>`, relancer |
| `ERR_CONNECTION_REFUSED` sur `http://zabbix.home.arpa` | Chrome force le HTTPS alors que seul le port 80 écoute | Utiliser `http://10.10.20.13` le temps de l'installation |
| certbot : `All authorizations were not finalized by the CA` | La CA résout le nom vers une ancienne adresse DHCP | Étape 6 : réservation DHCP + vider les caches Unbound et Pi-hole |
| `certbot renew --dry-run` : `rejectedIdentifier … forbidden by policy` | La simulation part chez Let's Encrypt | Ajouter `--server https://pki.home.arpa/acme/acme/directory` |
| `curl` vers MGMT reste bloqué sans réponse | Paquets jetés par la règle 211 | *Pare-feu → Journaux → Vue en direct*, filtre `10.10.20.13` : le libellé indique la règle qui bloque |
| La règle 181 existe mais le trafic est bloqué par 211 | Alias vide dans le pare-feu (non appliqué) | *Pare-feu → Diagnostics → Alias* : vérifier le contenu ; sinon Enregistrer puis **Appliquer** dans la liste des alias |
| Règle Proxmox sans effet | Case **Enable** non cochée | Ouvrir la règle, cocher Enable |
| Hôte certificat : éléments « Non supporté », `Timeout occurred while gathering data` | Le site répond en plus de 3 s | Mesurer avec `time curl`, puis délai d'attente `15s` sur le prototype **Get** (étape 13.7) |
| Hôte fraîchement créé : 1 élément, pastille grise | La découverte n'a pas encore tourné | Attendre 1 à 2 minutes |

## Définitions

- **Supervision** : surveillance continue de l'état des machines et services, avec alertes en cas de problème.
- **LTS** (*Long Term Support*) : version maintenue pendant plusieurs années (correctifs de sécurité).
- **Agent Zabbix 2** : programme installé sur une machine surveillée, qui collecte et transmet ses mesures au serveur.
- **PostgreSQL** : système de base de données relationnelle libre.
- **Nginx** : serveur web léger ; ici il sert l'interface PHP de Zabbix.
- **PHP-FPM** : service qui exécute le code PHP pour le compte de Nginx.
- **sudo** : exécute une commande en administrateur après saisie de son **propre** mot de passe ; les actions sont tracées.
- **dhcpcd** : client DHCP de Debian 13.
- **Réservation DHCP** : association fixe entre une adresse MAC et une adresse IP dans le serveur DHCP.
- **certbot** : client ACME de référence sous Linux (créé pour Let's Encrypt), compatible avec toute CA ACME.
- **Dry-run** : simulation d'une opération sans rien modifier.
- **Hôte (Zabbix)** : objet surveillé ; ici un hôte par certificat, rattaché à l'agent local.
- **Modèle (template)** : ensemble prêt à l'emploi d'éléments, déclencheurs et découvertes, appliqué à un hôte.
- **Élément (item)** : une mesure collectée (ex. date d'expiration).
- **Élément dépendant** : élément calculé à partir de la valeur d'un autre, sans nouvelle collecte.
- **Déclencheur (trigger)** : condition qui crée un problème/une alerte (ex. expiration dans moins de 20 jours).
- **Macro** : variable `{$NOM}` qui personnalise un modèle pour un hôte.
- **Découverte (LLD)** : création automatique d'éléments à partir d'une liste lue sur l'hôte.
- **Prototype** : modèle d'élément utilisé par la découverte pour fabriquer les éléments réels.
- **Alias (OPNsense)** : liste nommée d'adresses ou de ports, utilisée dans les règles.
- **Règle « rapide » (quick)** : règle qui arrête l'évaluation dès qu'elle correspond.

## Voir aussi

- [[Créer une PKI interne avec step-ca]]
- [[Plan d'adressage du lab]]
- [[Résoudre les noms home.arpa du lab]]
- [[Installer Proxmox Backup Server et automatiser les sauvegardes]]
