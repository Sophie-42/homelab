---
type: procédure
domaine: homelab
os: Debian 13
tags: [procédure, homelab, docker, homarr, dashboard, proxmox, opnsense, caddy, https, acme, pki]
source: discussion Claude du 20/12/2026, doc officielle homarr.dev
statut: validée
créé: 2026-12-21
---

# Installer Homarr dans une VM Docker sur Proxmox

> [!info] Objectif
> Avoir un tableau de bord perso (Homarr) qui affiche les liens et l'état du lab (Proxmox, OPNsense, Pi-hole) en direct, servi en HTTPS par Caddy, avec un style « Matrix », sans ouvrir plus que nécessaire le réseau MGMT.

## Contexte du lab
| Élément | Valeur |
|---|---|
| VM | `docker01` (VM 102), Debian 13 netinst, 2 vCPU `host`, 2 Go RAM, disque 16 Go |
| Réseau | VLAN 20 SERVERS, bridge `vmbr1`, tag `20` |
| Adresse IP | `10.10.20.20` (réservation DHCP Dnsmasq, MAC `bc:24:11:xx:xx:xx`) |
| Accès Homarr | `https://homarr.home.arpa` (Caddy + certificat de la CA interne, étape 13) — l'accès direct `:7575` est fermé |
| Pi-hole | `http://10.10.20.10` (même VLAN, pas de règle de pare-feu nécessaire) |
| Proxmox | `https://pve.home.arpa:8006` (`10.10.10.2`, MGMT) |
| Compte Proxmox | `homarr@pve`, jeton `homarr`, rôle `PVEAuditor` (lecture seule) |
| Version | Homarr v2.17.1, image `ghcr.io/homarr-labs/homarr:latest` |

## Prérequis
- Proxmox, OPNsense (VLAN SERVERS) et Pi-hole en place
- ISO Debian netinst dans le stockage `local`
- Certificat racine de la PKI (`root_ca.crt`) : le certificat de Proxmox est signé par « Homelab Sophie CA Intermediate CA »
- KeePassXC ouvert pour noter les secrets

## Étapes

### 1. Créer la VM `docker01`
**Pourquoi une VM et pas un LXC :** Proxmox déconseille Docker dans un conteneur LXC (problèmes de droits et d'isolation). Cette VM accueillera aussi les futurs conteneurs (Uptime Kuma…).
1. **Create VM** : nom `docker01`, ISO Debian, **Qemu Agent** coché (Proxmox voit l'IP et arrête proprement la VM).
2. Disque 16 Go, **Discard** coché (rend au SSD l'espace libéré), `virtio-scsi-single` + iothread.
3. CPU 2 cœurs, type `host` ; RAM 2048 Mo.
4. Réseau : `vmbr1`, **VLAN Tag 20**, carte `virtio`.

### 2. Installer Debian sans interface graphique
1. Menu de démarrage : **Install** (mode texte, plus fluide dans la console).
2. Nom de machine `docker01`, domaine `home.arpa`, **mot de passe root vide** (l'utilisateur devient sudoer).
3. Partitionnement assisté, disque entier, tout dans une partition.
4. **Sélection des logiciels : décocher « environnement de bureau Debian » ET « GNOME »**, garder seulement **serveur SSH** et **utilitaires usuels**.

> [!warning] Piège
> Décocher seulement GNOME ne suffit pas : si « environnement de bureau Debian » reste coché, GNOME s'installe quand même. Un serveur sans bureau est plus léger et a moins de failles possibles. Si ça arrive, supprimer la VM et réinstaller plutôt que désinstaller GNOME (il en reste toujours des paquets).

5. Après le redémarrage :
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y qemu-guest-agent
sudo systemctl enable --now qemu-guest-agent
```
Les messages de `systemctl enable` sont normaux : l'agent démarre tout seul quand Proxmox le contacte.

### 3. Fixer l'IP par réservation DHCP (OPNsense)
**Pourquoi :** le navigateur, Pi-hole et les règles de pare-feu s'appuient sur cette adresse, elle ne doit pas changer. Une réservation garde toutes les adresses gérées au même endroit (OPNsense).
1. **Services → DNS & DHCP Dnsmasq → Plages DHCP** : la plage dynamique de SERVERS est `.100`–`.200`, donc l'IP réservée doit être en dehors.
2. **Hôtes → +** : Hôte `docker01`, Domaine `home.arpa`, IP `10.10.20.20`, Adresse matérielle `bc:24:11:xx:xx:xx`, Description `VM Docker - Homarr`.
3. **Enregistrer → Appliquer**, puis `sudo reboot` sur la VM et vérifier avec `ip a`.

### 4. Installer Docker
Se connecter en SSH depuis le PC : `ssh sophie@10.10.20.20`.
```bash
sudo apt install -y ca-certificates curl
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker sophie
exit
```
Se reconnecter (le groupe n'est pris en compte qu'à la connexion suivante), puis :
```bash
docker run --rm hello-world
```

> [!warning] Sécurité
> Le groupe `docker` donne en pratique les droits administrateur sur la VM : n'y mettre que son propre compte.

### 5. Installer Homarr avec Docker Compose
1. Dossier dédié et clé de chiffrement :
```bash
mkdir ~/homarr && cd ~/homarr
openssl rand -hex 32
```
La clé (64 caractères hexadécimaux) chiffre les identifiants des intégrations. **La noter dans KeePassXC : elle ne doit jamais changer**, sinon les intégrations deviennent illisibles.

2. `nano docker-compose.yml` :
```yaml
services:
  homarr:
    container_name: homarr
    image: ghcr.io/homarr-labs/homarr:latest
    restart: unless-stopped
    volumes:
      - ./appdata:/appdata
    environment:
      - SECRET_ENCRYPTION_KEY=<CLE_DE_CHIFFREMENT>
    ports:
      - '7575:7575'
```
- `restart: unless-stopped` : redémarre avec la VM, sauf arrêt manuel.
- `./appdata:/appdata` : la base et la configuration survivent aux mises à jour du conteneur (sauvegardées avec la VM par PBS).
- **Pas de `/var/run/docker.sock`** : le socket Docker donnerait à Homarr le contrôle total de la VM. Les services sont ajoutés à la main.

3. Protéger le fichier (il contient la clé) et démarrer :
```bash
chmod 600 docker-compose.yml
docker compose up -d
docker ps
```

*Preuve : image téléchargée, conteneur démarré.*
![[homarr-03-conteneur-demarre.png]]

### 6. Assistant de premier lancement
Ouvrir `http://10.10.20.20:7575` → **Get started** (adresse de l'installation initiale ; depuis l'étape 13 : `https://homarr.home.arpa`).
- Compte admin avec mot de passe solide (KeePassXC).
- Écran « Discover » : Docker socket *unavailable* = voulu ; Kubernetes inutile.
- Intégrations : ne cocher que les services réellement installés.
- Cadre **Usual server address** : cliquer sur **This looks right** (sinon *Continue* reste grisé), puis corriger l'URL de chaque service (les services ne sont pas sur docker01).
- **Assistant : désactivé** (les questions partiraient vers homarr.dev). Workshop et MCP non utilisés. À rebrancher plus tard sur l'IA locale (API compatible OpenAI).
- Thème sombre.

### 7. Intégration Pi-hole
1. Dans Pi-hole : **Settings → Web interface / API**, mode **Expert** → **Configure app password** → copier dans KeePassXC → **Enable new app password**.
2. Dans Homarr : URL `http://10.10.20.10`, **Api Key** = `<MOT_DE_PASSE_APPLICATION_PIHOLE>` → **Test connection**.

> [!warning] Sécurité
> Le mot de passe d'application Pi-hole donne tous les droits (pas seulement la lecture). Ne pas le réutiliser ailleurs.

### 8. Compte Proxmox en lecture seule
**Pourquoi :** si Homarr était compromis, ce compte ne permettrait de rien modifier.
1. **Datacenter → Permissions → Users → Add** : `homarr`, realm *Proxmox VE authentication server* (`pve`), mot de passe aléatoire (KeePassXC, non utilisé).
2. **API Tokens → Add** : user `homarr@pve`, Token ID `homarr`, **Privilege Separation coché** → copier le secret (affiché une seule fois).
3. **Permissions → Add → User Permission** : path `/`, `homarr@pve`, rôle `PVEAuditor`, Propagate.
4. **Add → API Token Permission** : path `/`, `homarr@pve!homarr`, rôle `PVEAuditor`, Propagate (avec la séparation des privilèges, le jeton n'a que les droits communs à l'utilisateur et au jeton).

### 9. Ouvrir le chemin docker01 → Proxmox (deux pare-feu)
SERVERS n'a normalement pas accès à MGMT. On crée l'exception la plus étroite possible.

**OPNsense**
1. **Pare-feu → Alias** (type *Hôte(s)*) : `docker01` = `10.10.20.20`, `pve` = `10.10.10.2` ; (type **Port(s)**) : `pve_web` = `8006` → **Appliquer**.
2. **Pare-feu → Règles → +** : Interfaces **SERVERS + ENTREPRISE** (2 interfaces = règle **flottante**), Rapide, Autoriser, Entrée, IPv4, **TCP**, source `docker01`, destination `pve`, port `pve_web`, Journaliser, description `Homarr -> Proxmox API (lecture seule)`.
3. La placer **au-dessus de « Bloquer vers réseaux privés »** (cocher la règle → bouton ← sur la ligne de blocage), **« Accès Internet » toujours en dernier** → **Appliquer**.

Ordre final des règles flottantes : DNS vers OPNsense → ENTREPRISE vers Pi-hole → PKI vers MGMT → **Homarr → Proxmox** → Zabbix vers interfaces admin → **Homarr → OPNsense** → **Homarr → PBS** → Bloquer vers réseaux privés → Accès Internet.

> [!warning] Ordre des règles
> Les règles flottantes « Rapide » passent avant les règles d'interface, et la première qui correspond gagne. Une règle d'interface SERVERS ne serait jamais atteinte. Si « Accès Internet » passe au-dessus du blocage, tout le cloisonnement tombe (SERVERS et ENTREPRISE joignent MGMT). Toujours vérifier l'ordre avant d'appliquer.

> [!note] Interface ENTREPRISE
> Elle est ajoutée seulement pour que la règle soit flottante. Aucun risque : la source est limitée à `docker01`, qui n'existe que dans SERVERS.

**Pare-feu Proxmox**
**Datacenter → Firewall → Add** : `in`, `ACCEPT`, source `10.10.20.20`, `tcp`, port `8006`, commentaire `Homarr (docker01) -> API Proxmox`. Ne toucher à aucune autre règle.

*Preuve : ordre final des règles flottantes.*
![[homarr-07-regles-flottantes.png]]

### 10. Intégration Proxmox
1. Dans Homarr (paramètres → **Certificats**) : importer **`root_ca.crt`** de la PKI.
2. Intégration Proxmox : URL **`https://pve.home.arpa:8006`** (le nom, pas l'IP : le certificat est établi pour `CN=pve.home.arpa`), utilisateur `homarr`, ID du jeton `homarr`, clé API `<SECRET_JETON_PROXMOX>`, domaine `pve` → **Tester la connexion et créer**.
3. Ajouter le widget Proxmox sur le tableau : nœuds, VMs, LXCs, stockage, CPU et RAM.

*Preuves : certificat de Proxmox signé par la PKI, widget Proxmox opérationnel.*
![[homarr-09-certificat-pki.png]]
![[homarr-11-widget-proxmox.png]]

### 11. Intégration OPNsense
**Pourquoi un compte dédié :** comme pour Proxmox, Homarr ne doit pouvoir que **lire**. Si Homarr était compromis, le pare-feu resterait intact.

1. **Système → Accès → Utilisateurs → +** : nom `homarr-api`, nom complet `API lecture seule pour Homarr`, **Mot de passe brouillé** coché (personne ne connaît le mot de passe, le compte ne sert qu'à l'API), **shell de connexion laissé vide** (pas de session en ligne de commande) → Enregistrer.
2. Rouvrir l'utilisateur (**crayon**) → champ **Privilèges effectifs** : `Lobby: Dashboard` et `Reporting: Traffic` uniquement (moindre privilège, doc Homarr) → Enregistrer.
3. Icône **ticket** de la ligne `homarr-api` → **Oui** → téléchargement de `apikey.txt`. Copier `key=` (nom d'utilisateur) et `secret=` (mot de passe) dans une entrée KeePassXC « OPNsense - API homarr », enregistrer la base, puis **supprimer le fichier et vider la corbeille** (il contient l'accès en clair).
4. **Alias** `opnsense` (*Hôte(s)*) = `10.10.10.1` ; `opnsense_web` (**Port(s)**) = `443` → Appliquer.
5. **Règle flottante** SERVERS + ENTREPRISE, Rapide, Autoriser, Entrée, IPv4, **TCP**, `docker01` → `opnsense` port `opnsense_web`, description `Homarr -> OPNsense API (lecture)`, au-dessus de « Bloquer vers réseaux privés » → Appliquer.
6. **Imposer l'adresse MGMT au conteneur.** `opnsense.home.arpa` renvoie plusieurs adresses (une par interface, plus une IPv6 publique côté WAN) ; la règle n'autorise que `10.10.10.1`. Dans `docker-compose.yml`, bloc **homarr**, sous `restart: unless-stopped` :
```yaml
    extra_hosts:
      - "opnsense.home.arpa:10.10.10.1"
```
```bash
docker compose config --quiet && echo "Syntaxe OK"
docker compose up -d
docker exec homarr grep opnsense /etc/hosts
docker exec homarr getent ahosts opnsense.home.arpa    # 10.10.10.1
```
> [!note] Piège de `getent hosts`
> `getent hosts` cherche d'abord une adresse IPv6, n'en trouve pas dans l'entrée `extra_hosts` (IPv4) et la demande au DNS : il affiche l'IPv6 publique. `getent ahosts` interroge comme une application et montre bien `10.10.10.1`. Le réseau Docker étant en IPv4 seulement, Homarr ne peut de toute façon pas utiliser l'IPv6.

![[homarr-dash-01-extra-hosts.png]]
*Dans le conteneur Homarr, `opnsense.home.arpa` pointe bien vers l'adresse MGMT `10.10.10.1`.*

7. **Homarr → `https://homarr.home.arpa/manage/integrations`** → **Nouvelle intégration** → **OPNsense** : nom `OPNsense`, URL **`https://opnsense.home.arpa`** (le nom, pas l'IP : le certificat de la PKI est établi pour ce nom), **Api Key (Key)** et **Api Key (Secret)** depuis KeePassXC → **Tester la connexion** → **Créer**.
8. Widget **Surveillance du pare-feu** (*Firewall Monitoring*), intégration `OPNsense`, taille 4 × 2.

![[homarr-dash-02-widget-opnsense.png]]
*Widget « Surveillance du pare-feu » : version d'OPNsense, CPU et mémoire en direct.*

### 12. Afficher Homarr sans l'interface de Chrome
- **F11** : plein écran rapide (F11 pour revenir).
- **Fenêtre d'application** : menu ⋮ → *Caster, enregistrer et partager* → **Installer la page en tant qu'application** (fenêtre dédiée, icône sur le bureau).
- **Mode kiosque** (écran dédié, future PhoneBox) : raccourci avec la cible ci-dessous, quitter avec **Alt + F4**. Variante fenêtrée : `--app=https://homarr.home.arpa`.
```powershell
"C:\Program Files\Google\Chrome\Application\chrome.exe" --kiosk https://homarr.home.arpa
```

### 13. Publier Homarr en HTTPS avec Caddy et la CA interne

> [!info] But
> Remplacer `http://10.10.20.20:7575` (non chiffré) par **`https://homarr.home.arpa`**, avec un certificat signé par la CA du lab et renouvelé automatiquement, puis fermer l'accès HTTP direct.

**Principe** : on place **Caddy** devant Homarr. Caddy est un serveur web **reverse proxy** : il reçoit les connexions HTTPS (ports 80/443) et les transmet à Homarr par le réseau interne de Docker. Il demande et renouvelle **lui-même** son certificat par ACME auprès de step-ca. Le même Caddy pourra plus tard servir d'autres services de docker01 (ex. `kuma.home.arpa`).

> [!note] Pourquoi aucune règle de pare-feu ?
> La PKI (`10.10.20.12`), docker01 (`10.10.20.20`) et Zabbix (`10.10.20.13`) sont dans le même VLAN SERVERS.

#### 13.1 Créer le nom DNS (OPNsense)
*Services → Dnsmasq DNS & DHCP → Hôtes* → ouvrir l'entrée **docker01** → **Enregistrements alias** : `homarr.home.arpa` → Enregistrer → **Appliquer**.

- **Alias** plutôt qu'une nouvelle entrée : c'est la même machine avec un **second nom** ; si son IP change, les deux noms suivent.
- Le champ **Domaine** peut rester vide : Dnsmasq ajoute automatiquement le domaine du lab (`home.arpa`).

Test depuis pve : `getent hosts homarr.home.arpa` → `10.10.20.20` (au besoin `pct exec 110 -- /usr/local/bin/pihole reloaddns` pour vider le cache de Pi-hole).

#### 13.2 Snapshot et racine de la CA (docker01)
Sur pve : `qm snapshot 102 avant-caddy`. Puis sur docker01 :
```bash
mkdir -p ~/homarr/caddy
curl -k -s https://pki.home.arpa/roots.pem -o ~/homarr/caddy/root_ca.crt
openssl x509 -in ~/homarr/caddy/root_ca.crt -noout -subject -fingerprint -sha256
```
- step-ca publie sa racine sur `/roots.pem`. Téléchargement avec `-k` (sans vérification) puisqu'on n'a pas encore la racine…
- … **donc on contrôle l'empreinte SHA-256** : elle doit être identique à celle notée dans KeePassXC (`F9:D8:0A:8A … EE:AA:94:EB`). Identique = c'est bien notre racine, personne ne l'a remplacée en chemin.

![[homarr-https-01-empreinte-racine.png]]
*Racine « Homelab Sophie CA Root CA » téléchargée ; empreinte identique à celle du coffre.*

#### 13.3 Configurer Caddy
`nano ~/homarr/caddy/Caddyfile` :
```
homarr.home.arpa {
	tls {
		ca https://pki.home.arpa/acme/acme/directory
		ca_root /etc/caddy/root_ca.crt
	}
	reverse_proxy homarr:7575
}
```
- **`tls { ca … }`** : demander le certificat à **step-ca** par ACME ; **`ca_root`** : faire confiance à la racine vérifiée ci-dessus.
- **`reverse_proxy homarr:7575`** : transmettre à Homarr ; `homarr` est le **nom du conteneur**, résolu par le réseau interne de Docker Compose.

> [!warning] Le bloc `tls` doit être dans le site
> Caddy considère les noms en `.home.arpa` comme « privés » et les signe d'office avec **sa propre CA interne** (`"issuer":"local"` dans le journal), même avec une option globale `acme_ca`. Le navigateur afficherait alors un avertissement. Une directive `tls` placée **dans le bloc du site** passe avant ce choix automatique.

Ajouter le service dans `~/homarr/docker-compose.yml` (aligné sur `homarr:`) :
```yaml
  caddy:
    container_name: caddy
    image: caddy:2
    restart: unless-stopped
    ports:
      - '80:80'
      - '443:443'
    volumes:
      - ./caddy/Caddyfile:/etc/caddy/Caddyfile:ro
      - ./caddy/root_ca.crt:/etc/caddy/root_ca.crt:ro
      - ./caddy/data:/data
      - ./caddy/config:/config
    depends_on:
      - homarr
```
- **80/443** : 80 pour le défi ACME et la redirection vers HTTPS, 443 pour le HTTPS.
- **`:ro`** : fichiers en lecture seule pour le conteneur.
- **`./caddy/data`** : certificats et compte ACME conservés (sinon nouvelle demande à chaque redémarrage).

Vérifier la syntaxe **sans afficher le fichier** (il contient la clé de chiffrement) :
```bash
cd ~/homarr && docker compose config --quiet && echo "Syntaxe OK"
docker compose config --services     # homarr, caddy
```

#### 13.4 Démarrer et vérifier
```bash
docker compose up -d
docker logs caddy 2>&1 | grep -i "certificate obtained" | tail -3
```
Attendu : `certificate obtained successfully` avec **`"issuer":"pki.home.arpa-acme-acme-directory"`** (et non `local`). Après une modification du Caddyfile : `docker exec caddy caddy reload --config /etc/caddy/Caddyfile` (rechargement sans coupure).

![[homarr-https-02-caddy-certificat.png]]
*Premier essai signé par la CA interne de Caddy (`local`), puis, avec le bloc `tls`, certificat obtenu auprès de step-ca.*

```bash
echo | openssl s_client -connect homarr.home.arpa:443 -servername homarr.home.arpa 2>/dev/null | openssl x509 -noout -issuer -subject -dates
echo | openssl s_client -connect homarr.home.arpa:443 -servername homarr.home.arpa 2>/dev/null | openssl x509 -noout -ext subjectAltName
```
- Émetteur : **Homelab Sophie CA Intermediate CA**, validité 90 jours.
- `subject=` **vide** : normal. Caddy suit la pratique moderne et met le nom uniquement dans le **SAN** (`DNS:homarr.home.arpa`, marqué *critical*), le champ que les navigateurs vérifient.

![[homarr-https-03-verification.png]]
*Certificat servi par Caddy : émis par la CA intermédiaire du lab, valable du 23/12/2026 au 23/03/2027.*

![[homarr-https-04-navigateur.png]]
*Vu par le navigateur sur `https://homarr.home.arpa` : connexion sécurisée, certificat de la CA du lab.*

#### 13.5 Fermer l'accès HTTP direct (port 7575)
Dans `docker-compose.yml`, **bloc homarr uniquement**, supprimer :
```yaml
    ports:
      - '7575:7575'
```
(dans nano : **Ctrl+K** supprime la ligne entière). Puis :
```bash
docker compose up -d
docker ps --format "table {{.Names}}\t{{.Ports}}"
curl -m 3 -s -o /dev/null -w "%{http_code}\n" http://10.10.20.20:7575    # 000
```
**Pourquoi** : porte d'entrée unique. Homarr n'est plus joignable qu'à l'intérieur du réseau Docker (`7575/tcp` sans `0.0.0.0`), donc uniquement via Caddy en HTTPS : plus aucun chemin non chiffré où un mot de passe pourrait circuler en clair. Les données restent dans `appdata`.

![[homarr-https-05-ports.png]]
*Seul Caddy publie des ports (80/443) ; Homarr n'expose plus que son port interne 7575.*

#### 13.6 Surveillance du certificat
Hôte Zabbix `Certificat homarr.home.arpa` (clone d'un hôte « Certificat »), macros `homarr.home.arpa` / `443` : voir [[Installer Zabbix 8.0 dans une VM Debian]], étape 13.

### 14. Construire le tableau de bord (structure et style « Matrix »)

> [!info] But
> Un tableau de bord **fonctionnel** (état du lab, accès admin en un clic, veille cyber) et **visuellement soigné** (thème vert terminal, fond « pluie de code », halo néon).

#### 14.1 Organisation en zones
| Zone | Contenu |
|---|---|
| Bannière | Animation « HOMELAB » (14.6) |
| En-tête | Horloge, météo (Arles), calendrier |
| État du lab | Proxmox (nœud, VM, LXC, stockage), OPNsense (Surveillance du pare-feu), Pi-hole (requêtes, bloqués, listes) |
| Accès admin | Tuiles OPNsense, Proxmox, PBS, Pi-hole, Zabbix, Uptime Kuma, Free, Tailscale (+ emplacements Wazuh, Vaultwarden) avec pastille de disponibilité |
| Supervision | Uptime Kuma et compte à rebours des certificats (14.7) |
| Veille cyber | Flux RSS du CERT-FR |

Ménage : suppression des widgets non configurés et des éléments inutiles (*crayon* → **⋯** de l'élément → **Supprimer** → Enregistrer).

> [!warning] Widgets communautaires
> Les widgets marqués d'une icône de **boutique** sont écrits par des tiers et s'exécuteraient dans Homarr, qui détient les clés d'API. On s'en tient aux widgets officiels.

#### 14.2 Tuiles « Accès admin »
Deux temps pour chaque tuile :
1. **Créer l'application** : `https://homarr.home.arpa/manage/apps` → **Nouvelle application** → Nom, URL de l'icône (recherche par nom), Description, **URL** en `https://` avec le vrai nom ; **URL de ping** vide (identique à l'URL).
2. **La poser** : *crayon* → **Ajouter du contenu (+)** → **Widget** → **Application** → choisir l'application → glisser dans le groupe **ACCÈS ADMIN** → **Enregistrer**.

| Tuile | URL |
|---|---|
| Proxmox | `https://pve.home.arpa:8006` |
| PBS | `https://pbs.home.arpa:8007` |
| OPNsense | `https://opnsense.home.arpa` |
| Zabbix | `https://zabbix.home.arpa` |
| Pi-hole | `https://pihole.home.arpa/admin` |

La pastille verte est un test fait **par le serveur Homarr (docker01)** : chaque destination doit donc être joignable depuis docker01. Zabbix et Pi-hole sont dans le même VLAN ; Proxmox et OPNsense avaient déjà leur règle. **PBS a demandé une exception** :
- Alias `pbs` (*Hôte(s)*) = `10.10.10.3`, `pbs_web` (**Port(s)**) = `8007` → **Appliquer**.
- Règle flottante SERVERS + ENTREPRISE, Rapide, Autoriser, Entrée, IPv4, TCP, `docker01` → `pbs` port `pbs_web`, **séquence 195**, description `Homarr -> PBS (disponibilité)` → Appliquer.
- Test depuis docker01 : `curl -k -m 5 -s -o /dev/null -w "%{http_code}\n" https://pbs.home.arpa:8007` → `200` (`-k` seulement pour tester le réseau : docker01 n'a pas la racine, Homarr si).
- Export chiffré de la configuration OPNsense sur les deux clés du coffre.

![[homarr-dash-03-acces-admin.png]]
*Les cinq interfaces d'administration, toutes joignables (pastilles vertes).*

#### 14.3 Veille cyber (RSS)
Widget **Flux RSS**, plusieurs adresses dans **URLs du flux** (« Ajouter des valeurs supplémentaires », une adresse puis Entrée) :
- Alertes : `https://cert.cyber.gouv.fr/alerte/feed/`
- Menaces cyber : `https://cert.cyber.gouv.fr/cti/feed/`
- Bulletins d'actualité : `https://cert.cyber.gouv.fr/actualite/feed/`

Le CERT-FR (centre d'alerte de l'ANSSI) est passé sur le domaine `cert.cyber.gouv.fr`. Le flux « Avis de sécurité » n'est pas ajouté : plusieurs avis par jour noieraient les alertes. Réglages : description sur 2 lignes, 150 caractères, **Nombre maximum de publications : 100**.

> [!warning] Ne pas réduire le nombre de publications
> Les flux du CERT-FR sont rangés **du plus ancien au plus récent**. Homarr garde les N **premières** publications puis les trie : avec 15, il ne conservait que les plus anciennes (articles de juin et décembre 2025 affichés en tête). Avec 100, il récupère tout le flux et les publications récentes passent en haut.

Vérification de la fraîcheur d'un flux depuis docker01 :
```bash
curl -s https://cert.cyber.gouv.fr/actualite/feed/ | grep -oE "<pubDate>[^<]*"
```

![[homarr-dash-04-flux-rss-ordre.png]]
*Les dates sont croissantes : la publication la plus récente (17/12/2026) est en fin de flux.*

#### 14.4 Style « Matrix »
*Gestion → Tableaux → **⋯** du tableau → **Paramètres***.

**Fond** : image `homarr-fond-matrix.png` (pluie de caractères verts sur noir, créée pour le lab, libre de droits) importée avec le bouton **⬆** ; **Fixe**, **Couvrir**, **Pas de répétition**. Image volontairement sombre pour garder les widgets lisibles.

![[homarr-fond-matrix.png]]

**Apparence** :
| Champ | Valeur | Pourquoi |
|---|---|---|
| Couleur principale | `#00FF41` | Vert néon des terminaux |
| Couleur secondaire | `#008F11` | Vert sombre pour les accents |
| Rayon de l'élément | `Discret` | Angles presque droits, aspect « console » |
| Transparence | `75 %` | La pluie de code se devine derrière les tuiles |
| Couleur de l'icône | vide | Les logos gardent leurs couleurs, reconnaissables d'un coup d'œil |

**CSS personnalisé** :
```css
/* Couleur principale de l'interface */
:root {
  --mantine-primary-color-filled: #00FF41;
}

/* Cadre et halo vert sur chaque widget */
.mantine-Card-root {
  border: 1px solid rgba(0, 255, 65, 0.35) !important;
  box-shadow: 0 0 10px rgba(0, 255, 65, 0.18), inset 0 0 12px rgba(0, 255, 65, 0.05);
  backdrop-filter: blur(4px);
}

/* Le halo s'intensifie au survol */
.mantine-Card-root:hover {
  border-color: rgba(0, 255, 65, 0.8) !important;
  box-shadow: 0 0 18px rgba(0, 255, 65, 0.4);
}

/* Police façon terminal */
body {
  font-family: "Consolas", "DejaVu Sans Mono", monospace;
}
```
- `:root` : redéfinit la variable de couleur principale de Mantine (bibliothèque d'interface de Homarr).
- `.mantine-Card-root` : nom **stable** du cadre des widgets (ne pas utiliser les classes générées du type `mantine-Card-x2fske`, qui changent à chaque version) ; `backdrop-filter: blur` floute le fond derrière chaque tuile pour la lisibilité.
- Si un sélecteur cesse de fonctionner après une mise à jour : donner une **classe personnalisée** au widget (*Modifier l'élément → Options avancées*) et la cibler dans le CSS.

![[homarr-dash-05-tableau-matrix.png]]
*Tableau final : thème vert terminal, halo néon, fond « pluie de code ».*

#### 14.5 Vérifier Pi-hole quand le widget affiche « 0 bloqué »
Sur 24 h, 0 requête bloquée peut être normal : le PC et le téléphone sont côté Freebox et n'utilisent pas Pi-hole ; seuls les serveurs du lab l'interrogent, et ils ne demandent pas de domaines publicitaires. Test du blocage (shell de pve) :
```bash
pct exec 110 -- /usr/local/bin/pihole status
pct exec 110 -- dig @127.0.0.1 doubleclick.net +short    # 0.0.0.0 = bloqué
```
Le compteur « Bloqué aujourd'hui » passe alors à 1, dans Pi-hole et dans Homarr. Pour filtrer aussi le PC et le téléphone : Pi-hole comme DNS de Tailscale (à faire).

#### 14.6 Bannière animée « HOMELAB »
Une petite page web (pluie de caractères verts sur canevas HTML, titre « HOMELAB » qui « glitche », messages tapés comme dans un terminal) est servie par Caddy et affichée dans un widget **iFrame**. Plus légère et plus nette qu'une vidéo : quelques Ko, animation infinie, aucune ressource externe, pause automatique quand l'onglet est caché.

- Fichier : homarr-matrix-index.html (copie de référence), déployé dans `~/homarr/caddy/site/matrix/index.html`.
- 🐧 docker01 : `mkdir -p ~/homarr/caddy/site/matrix`
- 🖥️ PowerShell du PC (et **pas** dans la session docker01 : `$env:USERPROFILE` n'existe que sous Windows) :
```powershell
scp "$env:USERPROFILE\Downloads\index.html" sophie@docker01.home.arpa:~/homarr/caddy/site/matrix/index.html
```
- 🐧 docker01 : donner le dossier à Caddy, en lecture seule (ligne insérée par `sed` pour éviter les erreurs d'indentation) :
```bash
cd ~/homarr
sed -i '/\.\/caddy\/config:\/config/a\      - ./caddy/site:/srv:ro' docker-compose.yml
docker compose config --quiet && echo "Syntaxe OK"
```
- Caddyfile, site `homarr.home.arpa` :
```
	handle_path /matrix/* {
		root * /srv/matrix
		file_server
	}
	handle {
		reverse_proxy homarr:7575
	}
```
`handle_path /matrix/*` sert les fichiers de l'animation (préfixe retiré) ; `handle { … }` envoie tout le reste à Homarr.
- 🐧 `docker compose up -d`, puis test : `curl -s -o /dev/null -w "%{http_code}\n" --cacert ~/homarr/caddy/root_ca.crt https://homarr.home.arpa/matrix/` → `200`.
- Homarr : widget **iFrame**, URL `https://homarr.home.arpa/matrix/` (**avec** le `/` final, sinon la requête part vers Homarr), toutes les autorisations désactivées (moindre privilège), placé en bandeau tout en haut.
- Taille du titre réglée directement sur la VM : `sed -i 's/clamp(28px, 9vw, 110px)/clamp(14px, 3.5vw, 40px)/' ~/homarr/caddy/site/matrix/index.html` puis **Ctrl+F5** dans le navigateur.

![[homarr-dash-06-matrix-200.png]]
*Le fichier est en place et Caddy le sert (200).*

#### 14.7 Supervision dans le tableau
- Widget **Uptime Kuma** et compte à rebours des certificats (iFrame `https://kuma.home.arpa/compteur/`) : voir [[Installer Uptime Kuma derrière Caddy sur docker01]].
- Tuiles supplémentaires dans **Accès admin** : Uptime Kuma (créée avec l'intégration), Free (`https://mafreebox.freebox.fr`), Tailscale (`https://login.tailscale.com/admin`), et des emplacements réservés pour Wazuh et Vaultwarden (sans vérification de statut tant que les services n'existent pas).

![[homarr-dash-07-tableau-final.png]]
*Tableau final : bannière animée, 10 accès admin, Proxmox, Uptime Kuma, OPNsense, météo, veille CERT-FR.*

## Vérification
```bash
# IP réservée
ip a show ens18
# Conteneur actif
docker ps
# Résolution DNS de Proxmox
getent hosts pve.home.arpa
# Chemin réseau vers Proxmox (attendu : 200)
curl -k -m 5 -sS -o /dev/null -w "%{http_code}\n" https://10.10.10.2:8006
# Émetteur du certificat Proxmox
echo | openssl s_client -connect pve.home.arpa:8006 2>/dev/null | openssl x509 -noout -subject -issuer
# Test du jeton (attendu : "version" puis 200) — effacer l'historique après
curl -k -sS -w "\n%{http_code}\n" -H 'Authorization: PVEAPIToken=homarr@pve!homarr=<SECRET_JETON_PROXMOX>' https://10.10.10.2:8006/api2/json/version
history -c && history -w
```

## Dépannage
| Symptôme | Cause probable | Solution |
|---|---|---|
| Bureau GNOME après installation | « environnement de bureau Debian » resté coché | Supprimer la VM (Purge + Destroy disks) et réinstaller |
| `Impossible de trouver le paquet y` | Espace dans `- y` | Écrire `-y` |
| IP toujours en `.188` | Réservation non faite ou non appliquée | Créer l'hôte Dnsmasq, Appliquer, `sudo reboot` |
| *Continue* grisé dans l'assistant | Intégration incomplète ou adresse non confirmée | Retirer les intégrations inutiles, cliquer **This looks right** |
| Port de destination refusé | Protocole sur *any* ou alias de type *Hôte(s)* | Protocole **TCP**, alias port de type **Port(s)** |
| Impossible de saisir une IP dans la règle | Nouvelle interface des règles OPNsense | Passer par des **alias** |
| `curl` → `timed out` / `000` | Règle OPNsense absente ou sous le blocage | Règle flottante au-dessus de « Bloquer vers réseaux privés » |
| Journal OPNsense en *pass* mais toujours `timed out` | Pare-feu Proxmox | Règle `ACCEPT` 10.10.20.20 tcp/8006 au niveau Datacenter |
| Jeton OK en `curl -k` mais échec dans Homarr | Certificat non reconnu, URL en `http://` ou par IP | `https://pve.home.arpa:8006` + importer `root_ca.crt` |
| Import du certificat refusé | Mauvais fichier ou format (`.crt.txt`, BOM) | Vérifier l'émetteur avec `openssl`, importer la bonne racine en PEM UTF-8 |
| Secret affiché sur une capture | Fuite du jeton | **Regenerate** le jeton dans Proxmox, mettre à jour Homarr et KeePassXC |
| Journal Caddy : `"issuer":"local"`, avertissement dans le navigateur | Caddy signe les noms `.home.arpa` avec sa CA interne | Bloc `tls { ca … ca_root … }` **dans le site**, puis `caddy reload` |
| `Caddyfile` introuvable, fichier `Caddyfilenano` présent | Commande `nano` collée deux fois | `mv ~/homarr/caddy/Caddyfilenano ~/homarr/caddy/Caddyfile` |
| `subject=` vide dans `openssl` | Nom placé uniquement dans le SAN (normal) | Vérifier avec `-ext subjectAltName` |
| `http://10.10.20.20:7575` ne répond plus | Port volontairement fermé (étape 13.5) | Utiliser `https://homarr.home.arpa` |
| `yaml: line N: did not find expected key` | Lignes ajoutées dans le mauvais bloc ou collées à une autre | `cat -n docker-compose.yml \| sed 's/\(SECRET_ENCRYPTION_KEY=\).*/\1<masquée>/'` pour voir le fichier sans la clé, corriger l'indentation |
| `getent hosts opnsense.home.arpa` affiche une IPv6 publique | `getent hosts` cherche d'abord l'IPv6 | Vérifier avec `getent ahosts` (doit afficher `10.10.10.1`) |
| Widget pare-feu introuvable | Interface en français | Chercher « pare-feu » : **Surveillance du pare-feu** |
| Pastille PBS rouge | docker01 n'a pas accès à 10.10.10.3:8007 | Règle flottante `docker01` → `pbs:pbs_web` (14.2) |
| Flux RSS qui n'affiche que de vieux articles | Flux rangés du plus ancien au plus récent + nombre de publications limité | Nombre maximum de publications : 100 (14.3) |

## Définitions
- **Homarr** : tableau de bord web auto-hébergé qui regroupe liens et widgets de supervision.
- **Docker / conteneur** : une appli emballée avec tout ce dont elle a besoin, isolée du reste du système.
- **Docker Compose** : fichier texte (YAML) qui décrit les conteneurs à lancer, pour une installation reproductible.
- **Volume** : dossier de la VM relié à un dossier du conteneur, pour garder les données.
- **Socket Docker** (`docker.sock`) : porte de contrôle du moteur Docker ; y accéder revient à être administrateur.
- **Réservation DHCP** : le DHCP donne toujours la même IP à une carte réseau reconnue par son adresse MAC.
- **Adresse MAC** : identifiant unique d'une carte réseau.
- **Bail DHCP** : durée de prêt d'une adresse IP.
- **Alias (OPNsense)** : nom donné à une IP ou un port, pour des règles lisibles et faciles à maintenir.
- **Règle flottante** : règle appliquée à plusieurs interfaces, évaluée avant les règles d'interface.
- **Clé / jeton d'API** : accès réservé à un programme, limitable et révocable sans toucher au compte.
- **PVEAuditor** : rôle Proxmox intégré qui permet de tout voir, mais rien modifier.
- **Chaîne de confiance** : racine → intermédiaire → certificat du serveur ; faire confiance à la racine suffit.
- **Healthcheck** : test régulier par lequel Docker vérifie qu'un conteneur répond.
- **Reverse proxy** : serveur placé devant une application, qui reçoit les connexions (souvent en HTTPS) et les lui transmet.
- **Caddy** : serveur web / reverse proxy qui obtient et renouvelle automatiquement ses certificats par ACME.
- **Caddyfile** : fichier de configuration de Caddy.
- **SAN** (*Subject Alternative Name*) : champ du certificat qui liste les noms couverts ; c'est lui que vérifient les navigateurs.
- **Empreinte (fingerprint)** : résumé unique d'un certificat ; deux empreintes identiques = même certificat.
- **Porte d'entrée unique** : un seul point d'accès (ici Caddy en HTTPS), aucun accès direct à l'application.
- **Privilèges effectifs (OPNsense)** : droits accordés directement à un utilisateur, en plus de ceux de ses groupes.
- **Moindre privilège** : n'accorder que les droits strictement nécessaires.
- **extra_hosts** : entrée ajoutée au fichier `/etc/hosts` d'un conteneur, qui force la résolution d'un nom.
- **Flux RSS** : liste de publications au format XML qu'un lecteur récupère régulièrement.
- **CSS** : langage qui décrit l'apparence d'une page web (couleurs, bordures, polices).
- **Mantine** : bibliothèque de composants d'interface utilisée par Homarr.

## Voir aussi
- [[Plan d'adressage du lab]]
- [[Créer les VLAN, le DHCP et les règles de filtrage sur OPNsense]]
- [[Activer le pare-feu Proxmox sans perdre l'accès]]
- [[Restreindre l'accès à Proxmox au réseau MGMT]]
- [[Installer Pi-hole dans un LXC Proxmox]]
- [[Créer une PKI interne avec step-ca]]
- [[Installer Proxmox Backup Server et automatiser les sauvegardes]]
- [[Installer Uptime Kuma derrière Caddy sur docker01]]
