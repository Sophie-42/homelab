---
type: procédure
domaine: Supervision
os: Debian 13 / Docker Compose / Uptime Kuma 2 / Caddy 2
tags: [homelab, supervision, uptime-kuma, docker, caddy, certificats, acme, pki, homarr, mfa]
source: discussion Claude + doc Uptime Kuma (Docker Hub, wiki) + doc Homarr
statut: validée
créé: 2026-12-23
---

# Installer Uptime Kuma derrière Caddy sur docker01

> [!info] Objectif
> Superviser la **disponibilité** des services du lab et la **validité de leurs certificats** avec Uptime Kuma, publié en HTTPS par Caddy (`https://kuma.home.arpa`), protégé par MFA, et affiché dans le tableau de bord Homarr.

> [!abstract] Résultat obtenu
> - Uptime Kuma 2 (image `2-slim`) dans Docker sur docker01, **sans port publié** : seul Caddy le joint.
> - Certificat `kuma.home.arpa` délivré et renouvelé automatiquement par la PKI interne (step-ca).
> - 6 sondes HTTP(s) toutes les 60 s : OPNsense, Proxmox, PBS, Pi-hole, Zabbix, Homarr ; erreurs TLS **non ignorées**.
> - Page de statut `lab` (jours restants avant expiration de chaque certificat), widget Uptime Kuma dans Homarr, compte à rebours des certificats sur mesure.
> - Compte admin protégé par mot de passe fort (KeePassXC) **et TOTP** ; certificat de Kuma lui-même surveillé par Zabbix.

> [!tip] Pourquoi Uptime Kuma en plus de Zabbix ?
> Zabbix est l'outil de supervision complet (métriques, historique, alertes). Uptime Kuma est plus simple et très visuel : il répond à « le service répond-il, et son certificat est-il valide ? » et s'affiche directement dans Homarr. Les deux se complètent et **se surveillent mutuellement** (Kuma ne voit pas son propre certificat : Zabbix le surveille).

---

## Contexte du lab

| Élément | Valeur |
|---|---|
| Hôte Docker | VM 102 `docker01` — `10.10.20.20` (VLAN 20 SERVERS) |
| Nom | `kuma.home.arpa` (alias DNS de docker01 dans Dnsmasq) |
| Conteneurs | `homarr`, `caddy`, `uptime-kuma` (même fichier Compose `~/homarr/docker-compose.yml`) |
| Accès | `https://kuma.home.arpa` (Caddy → `uptime-kuma:3001`) |
| PKI | step-ca `https://pki.home.arpa/acme/acme/directory` |
| Page de statut | `https://kuma.home.arpa/status/lab` (slug `lab`) |

## Prérequis
- docker01 avec Docker, Homarr et Caddy en place : [[Installer Homarr dans une VM Docker sur Proxmox]] (étape 13).
- Racine de la PKI dans `~/homarr/caddy/root_ca.crt` (empreinte vérifiée).
- Chemins réseau docker01 → MGMT déjà ouverts : Proxmox 8006, OPNsense 443, PBS 8007 (règles flottantes Homarr). Les autres services sont dans le même VLAN.
- KeePassXC ouvert.

## Étapes

### 1. Nom DNS et snapshot
🌐 OPNsense : *Services → Dnsmasq DNS & DHCP → Hôtes* → entrée **docker01** → **Enregistrements alias** : `kuma.home.arpa` → Enregistrer → **Appliquer**.

🔧 Shell de pve :
```bash
qm snapshot 102 avant-kuma
pct exec 110 -- /usr/local/bin/pihole reloaddns
getent hosts kuma.home.arpa        # 10.10.20.20
```
- Alias : même machine, nom supplémentaire ; si l'IP change, tous les noms suivent.
- `reloaddns` vide le cache de Pi-hole pour que le nouveau nom soit vu tout de suite.

### 2. Déclarer Uptime Kuma dans Docker Compose
🐧 docker01 (le bloc est ajouté **à la fin** du fichier, sans éditeur, pour éviter les erreurs d'indentation YAML) :
```bash
cd ~/homarr
cp docker-compose.yml docker-compose.yml.avant-kuma
echo >> docker-compose.yml
cat >> docker-compose.yml <<'FIN'
  uptime-kuma:
    container_name: uptime-kuma
    image: louislam/uptime-kuma:2-slim
    restart: unless-stopped
    volumes:
      - ./kuma-data:/app/data
      - ./caddy/root_ca.crt:/certs/root_ca.crt:ro
    environment:
      - NODE_EXTRA_CA_CERTS=/certs/root_ca.crt
    extra_hosts:
      - "opnsense.home.arpa:10.10.10.1"
FIN
docker compose config --services      # homarr, caddy, uptime-kuma
```
| Ligne | Pourquoi |
|---|---|
| `louislam/uptime-kuma:2-slim` | Tag `2` recommandé par le projet (`latest` est déconseillé) ; variante **slim** ≈ 180 Mo au lieu de 590 (pas de MariaDB intégrée, inutile ici) |
| `./kuma-data:/app/data` | Base SQLite, sondes et historique ; sauvegardés avec la VM par PBS |
| `NODE_EXTRA_CA_CERTS` | Kuma (Node.js) fait confiance à **notre racine** en plus des autorités publiques : sans cela, tous les certificats du lab seraient jugés invalides |
| `extra_hosts` | `opnsense.home.arpa` renvoie plusieurs adresses ; la règle de pare-feu n'autorise que l'adresse MGMT |
| Aucune ligne `ports:` | Kuma n'est joignable que par Caddy (porte d'entrée unique) |

### 3. Publier Kuma par Caddy
Ajouter le site dans `~/homarr/caddy/Caddyfile` (bloc final, avec le compte à rebours de l'étape 9) :
```
kuma.home.arpa {
	tls {
		ca https://pki.home.arpa/acme/acme/directory
		ca_root /etc/caddy/root_ca.crt
	}
	handle_path /compteur/* {
		root * /srv/compteur
		file_server
	}
	handle {
		reverse_proxy uptime-kuma:3001
	}
}
```
- Un Caddyfile peut contenir **plusieurs sites** : un certificat par nom, demandé à step-ca.
- `tls { ca … }` dans le site : indispensable, sinon Caddy signe les noms `.home.arpa` avec sa propre CA interne.

### 4. Démarrer et vérifier
🐧 docker01 :
```bash
docker compose up -d
docker ps --format "table {{.Names}}\t{{.Status}}"
docker exec caddy caddy reload --config /etc/caddy/Caddyfile
docker logs caddy 2>&1 | grep -i "certificate obtained" | tail -2
curl -s -o /dev/null -w "%{http_code}\n" --cacert ~/homarr/caddy/root_ca.crt https://kuma.home.arpa    # 302
```
> [!warning] Recharger Caddy
> `docker compose up -d` ne recrée **pas** Caddy si sa section Compose n'a pas changé : il ne relit donc pas le Caddyfile. Toujours lancer `caddy reload` après une modification du Caddyfile (rechargement sans coupure).

- `--cacert` : `curl` fait confiance à notre racine, sans désactiver la vérification (`-k`).
- `302` : Kuma redirige vers son assistant de premier lancement.

![[kuma-01-conteneurs.png]]
*Les trois conteneurs tournent ; Uptime Kuma est « healthy ».*

![[kuma-02-certificat-caddy.png]]
*Certificat de `kuma.home.arpa` obtenu auprès de step-ca ; Kuma répond (302).*

### 5. Premier lancement
🔐 KeePassXC : entrée **« Uptime Kuma - admin »**, nom d'utilisateur `sophie` (en minuscules), mot de passe fort généré **avant** de le saisir.

🌐 `https://kuma.home.arpa` :
1. Base de données : **SQLite** (un simple fichier dans `kuma-data`, suffisant pour quelques dizaines de sondes).
2. Création du compte admin.
3. *Profil → Paramètres* : **Apparence** → Langue Français, thème Sombre ; **Proxy inverse** → **Faire confiance au proxy : Oui** (Kuma voit la vraie adresse du client et non celle de Caddy, utile dans les journaux).

### 6. Créer les sondes
*+ Ajouter une nouvelle sonde* :

| Champ | Valeur |
|---|---|
| Type de sonde | `HTTP(s)` |
| Intervalle de vérification | `60` s |
| Nouvelles tentatives | `2` |
| Avancé | ✅ Notification d'expiration du certificat — ❌ **Ignorer les erreurs TLS/SSL** décoché |

| Sonde | URL |
|---|---|
| OPNsense | `https://opnsense.home.arpa` |
| Proxmox | `https://pve.home.arpa:8006` |
| PBS | `https://pbs.home.arpa:8007` |
| Pi-hole | `https://pihole.home.arpa/admin/` |
| Zabbix | `https://zabbix.home.arpa` |
| Homarr | `https://homarr.home.arpa` |

- **2 nouvelles tentatives** : 3 échecs de suite avant de déclarer une panne (pas de fausse alerte).
- **Ne jamais ignorer les erreurs TLS** : c'est ce qu'on veut surveiller ; un certificat expiré ou une chaîne cassée fait passer la sonde au rouge.
- Aucune nouvelle règle de pare-feu : les chemins docker01 → MGMT existent déjà.

![[kuma-03-sondes.png]]
*Les six sondes répondent (100 %).*

### 7. Page de statut `lab`
*Pages de statut → + Nouvelle page de statut* : Nom `Lab`, **Chemin** (= slug) `lab` → Continuer → menu **Ajouter une sonde** : les 6 sondes (groupe « Services » créé automatiquement) → colonne de gauche : ✅ **Afficher l'expiration du certificat** → **Enregistrer**.

> [!note] Page publique
> Une page de statut se lit **sans authentification** (Homarr en a besoin). Acceptable ici : `kuma.home.arpa` n'est joignable que depuis le lab ou par Tailscale, rien n'est exposé sur Internet.

![[kuma-04-page-statut-certificats.png]]
*Page de statut : jours restants avant l'expiration de chaque certificat.*

### 8. Intégration et widget dans Homarr
`https://homarr.home.arpa/manage/integrations` → **Nouvelle intégration** → **Uptime Kuma** :

| Champ | Valeur |
|---|---|
| Nom | `Uptime Kuma` |
| URL | `https://kuma.home.arpa` (racine uniquement, pas `/status/…`) |
| External URL | vide |
| Secrets | onglet **Slug de la page de statut** → `lab` (pas de clé API : la page est publique) |
| Créer une application | coché (crée la tuile « Uptime Kuma » pour la zone Accès admin) |

Tester la connexion → Créer → **Ajouter** le widget **Uptime Kuma** (options par défaut, *Certificate warnings* activé), hauteur 4 pour voir les 6 services.

![[kuma-05-widget-homarr.png]]
*Widget Uptime Kuma dans Homarr : 6 services en ligne, temps de réponse, disponibilité 24 h.*

**Lire le widget** :
- **Barres** : un test par barre (une par minute), le plus récent à droite ; vert = OK, orange = nouvelle tentative, rouge = panne.
- **ms** : temps de réponse (TLS compris) ; une hausse brutale signale un ralentissement.
- **%** : part des tests réussis sur 24 h.

### 9. Compte à rebours des certificats (widget sur mesure)
Le widget officiel ne signale un certificat que lorsqu'il approche de l'échéance. Pour voir **en permanence** les jours restants dans Homarr, une petite page HTML lit la page de statut de Kuma : en activant l'expiration du certificat, l'API publique `/api/status-page/lab` fournit pour chaque sonde `certExpiryDaysRemaining` et `validCert`.

- Fichier : kuma-compteur-index.html (copie de référence), déployé dans `~/homarr/caddy/site/compteur/index.html` (volume `./caddy/site:/srv:ro` de Caddy).
- Servi sous **`kuma.home.arpa/compteur/`** : même origine que l'API de Kuma, donc le navigateur autorise la lecture sans réglage CORS.
- Homarr : widget **iFrame** → `https://kuma.home.arpa/compteur/` (avec le `/` final), toutes les autorisations désactivées.

🖥️ Copie depuis le PC (PowerShell), puis 🐧 rechargement :
```powershell
scp "$env:USERPROFILE\Downloads\compteur.html" sophie@docker01.home.arpa:~/homarr/caddy/site/compteur/index.html
```
```bash
docker exec caddy caddy reload --config /etc/caddy/Caddyfile
curl -s -o /dev/null -w "%{http_code}\n" --cacert ~/homarr/caddy/root_ca.crt https://kuma.home.arpa/compteur/    # 200
```

| Affichage | Signification |
|---|---|
| **87 j** (à droite) | Jours avant **expiration** du certificat |
| « renouvellement auto dans ~57 j (quand il restera 30 j) » | Les clients ACME renouvellent quand il reste ≈ 30 j : 87 − 30 = 57 |
| 🟢 vert | > 30 j : normal |
| 🟠 orange | ≤ 30 j : le renouvellement devrait avoir lieu maintenant |
| 🔴 rouge | ≤ 20 j (même seuil que Zabbix) : le renouvellement a échoué, intervenir ; ou certificat invalide |

Les services les plus urgents remontent en haut ; rafraîchissement toutes les 5 minutes. Le seuil est une **estimation** par service : 30 j par défaut (Proxmox, PBS, Caddy, certbot, plugin OPNsense), **60 j pour Pi-hole** (acme.sh renouvelle ≈ 30 j après l'émission, constaté lors du test : `SEUILS = { "Pi-hole": 60 }` dans la page).

> [!warning] Limite de Kuma à moins d'un jour
> À moins d'1 jour restant, Kuma renvoie une valeur vide (0 traité comme « pas de valeur ») : le badge disparaît de la page de statut et le compte à rebours affiche « moins d'1 jour restant ou certificat invalide ». Zabbix, qui lit le certificat directement, n'a pas ce défaut. Voir [[Tester l'expiration, le renouvellement et la révocation d'un certificat ACME]].

![[homarr-dash-08-compteur-certificats.png]]
*Compte à rebours des certificats dans Homarr, style « Matrix ».*

### 10. MFA sur Kuma
🔐 KeePassXC, entrée « Uptime Kuma - admin » ouverte.
1. Kuma : *Profil → Paramètres → Sécurité → Configurer l'A2F*.
2. Copier la **clé secrète** affichée sous le QR code → KeePassXC : menu **Entrées → TOTP → Paramétrer TOTP…** → coller → OK → **Ctrl+S**.
3. Scanner le QR code avec Authenticator sur le téléphone.
4. Vérifier : *Entrées → TOTP → Afficher le TOTP* donne le **même code** que le téléphone.
5. Saisir le code dans Kuma → **Activer l'A2F**.
6. Test : déconnexion / reconnexion → le code à 6 chiffres est demandé.

> [!warning] Graine TOTP
> Ne jamais faire de capture du QR code ni de la clé secrète. La graine est conservée dans KeePassXC (copie sur les deux clés du coffre) : la perte du téléphone ne bloque pas l'accès.

### 11. Surveiller le certificat de Kuma dans Zabbix
Kuma surveille les autres certificats mais pas le sien. Zabbix : *Collecte de données → Hôtes* → `Certificat homarr.home.arpa` → **Cloner** → nom `Certificat kuma.home.arpa`, macro `{$CERT.WEBSITE.HOSTNAME}` = `kuma.home.arpa` (port 443, alerte 20 j) → Ajouter. Voir [[Installer Zabbix 8.0 dans une VM Debian]], étape 13.

![[kuma-06-zabbix-certificats.png]]
*Zabbix surveille désormais les six certificats du lab, dont celui de Kuma.*

---

## Vérification

```bash
docker ps --format "table {{.Names}}\t{{.Status}}"          # uptime-kuma healthy
curl -s -o /dev/null -w "%{http_code}\n" --cacert ~/homarr/caddy/root_ca.crt https://kuma.home.arpa              # 302
curl -s --cacert ~/homarr/caddy/root_ca.crt https://kuma.home.arpa/api/status-page/lab | head -c 300               # JSON avec certExpiryDaysRemaining
```
Navigateur : `https://kuma.home.arpa` (cadenas, MFA demandée), `https://kuma.home.arpa/status/lab` (jours restants).

## Cycle de vie d'un certificat (ce que l'on verra)

| Moment | Événement | Visible dans |
|---|---|---|
| J0 → J60 | Tout va bien | Tout vert ; compteur « renouvellement auto dans ~N j » |
| ≈ J60 (30 j restants) | Renouvellement automatique par le client ACME | Compteur qui repart à ≈ 90 j ; Zabbix note le changement d'empreinte |
| Échec, 20 j restants | Alerte | Zabbix : problème « Avertissement » ; compteur rouge ; signal *Certificate warnings* dans le widget Kuma |
| J90 : expiré | Panne | Sonde Kuma rouge, « 1 down » dans Homarr ; navigateur en erreur |

> [!todo] À venir
> Aucune alerte « poussée » n'est encore configurée : tout est visuel. Prochaine étape : un canal de notification auto-hébergé (ex. **ntfy** sur docker01, vers le téléphone via Tailscale) pour Kuma et Zabbix.

## Dépannage

| Symptôme | Cause probable | Solution |
|---|---|---|
| `kuma.home.arpa` non résolu | Alias non appliqué ou cache Pi-hole | Appliquer dans Dnsmasq, `pihole reloaddns` |
| Pas de ligne `certificate obtained` pour kuma | Caddy n'a pas relu le Caddyfile | `docker exec caddy caddy reload --config /etc/caddy/Caddyfile` |
| Toutes les sondes rouges avec une erreur de certificat | Racine absente de Kuma | Vérifier le volume `root_ca.crt` et `NODE_EXTRA_CA_CERTS`, puis `docker compose up -d` |
| Sonde OPNsense en échec | Mauvaise adresse d'OPNsense | `extra_hosts` vers `10.10.10.1` |
| Homarr : slug saisi dans « External URL » | Champ mal choisi | External URL vide ; slug dans l'onglet **Slug de la page de statut** |
| Compteur : « Lecture impossible » | Option non cochée ou mauvais slug | Cocher « Afficher l'expiration du certificat » sur la page `lab` |
| Compteur sur fond blanc | Fond clair des iFrames Homarr | Fond `#030803` défini dans la page |
| « Nom d'utilisateur ou mot de passe incorrects » | Majuscule dans le nom, ou mot de passe rempli par le navigateur | `sophie` en minuscules ; copier le mot de passe depuis KeePassXC |

## Définitions
- **Uptime Kuma** : outil auto-hébergé de surveillance de disponibilité (sites web, ports, DNS…).
- **Sonde** (*monitor*) : test répété à intervalle fixe sur un service.
- **Page de statut** : page publique qui résume l'état d'un ensemble de sondes ; le **slug** (champ « Chemin ») est son nom dans l'adresse (`/status/lab`).
- **Disponibilité** (*uptime*) : pourcentage de tests réussis sur une période.
- **Temps de réponse** : délai entre la requête et la réponse du service.
- **SQLite** : base de données contenue dans un simple fichier.
- **NODE_EXTRA_CA_CERTS** : variable qui ajoute des autorités de confiance à une application Node.js.
- **Même origine** : règle du navigateur qui n'autorise une page à lire une API que si elles partagent protocole, nom et port.
- **iFrame** : cadre qui affiche une page web à l'intérieur d'une autre.
- **TOTP** : code à usage unique basé sur l'heure, généré à partir d'une graine secrète partagée.

## Voir aussi
- [[Installer Homarr dans une VM Docker sur Proxmox]]
- [[Installer Zabbix 8.0 dans une VM Debian]]
- [[Créer une PKI interne avec step-ca]]
- [[Plan d'adressage du lab]]
