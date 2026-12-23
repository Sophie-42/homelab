---
type: procédure
domaine: Sécurité
os: Debian 13 (LXC Pi-hole) / acme.sh 3.1.9 / step-ca / Zabbix 8.0 / Uptime Kuma 2
tags: [homelab, pki, acme, acme.sh, step-ca, certificats, révocation, crl, ocsp, supervision, zabbix, uptime-kuma, test]
source: test réalisé le 23/12/2026 dans le lab
statut: validée
créé: 2026-12-23
---

# Tester l'expiration, le renouvellement et la révocation d'un certificat ACME

> [!info] Objectif
> Vérifier **en conditions réelles** que la chaîne PKI + supervision réagit correctement aux trois événements de la vie d'un certificat : **expiration proche**, **renouvellement**, **révocation**, et documenter ce que chaque outil voit (ou ne voit pas).

> [!abstract] Résultats en bref
> - **Expiration proche** : Zabbix lève l'alerte (seuil 20 j), le compte à rebours passe au rouge ; Kuma affiche « 0 jours » sur la sonde mais **fait disparaître le badge** sur sa page de statut (limite de l'outil découverte par le test).
> - **Renouvellement** : `acme.sh --renew` obtient **et** installe le certificat seul ; Zabbix passe l'alerte à **RÉSOLU** ; le changement d'empreinte est **acquitté** par l'administratrice (traçabilité).
> - **Révocation** : acceptée et journalisée par step-ca, mais **invisible pour les clients** (navigateur, Kuma, Zabbix) : révocation **passive**, sans CRL ni OCSP. Il faut donc toujours **remplacer** le certificat, et avec une **nouvelle clé**.
> - Trois corrections apportées grâce au test : seuil de renouvellement propre à acme.sh (≈ 60 j restants), option mémorisée `--valid-to` à effacer, clé privée réutilisée par défaut.

> [!tip] Pourquoi tester sur Pi-hole ?
> - **acme.sh** rend chaque étape visible (demande, déploiement, renouvellement, révocation) et sait demander une durée précise.
> - Le certificat ne protège que l'interface web de Pi-hole : le **DNS (port 53) n'est pas affecté** par le test.
> - Retour arrière immédiat par snapshot du conteneur. Les accès critiques (Proxmox, OPNsense) ne sont pas touchés.
> - Mêmes gestes que pour la gestion de certificats Let's Encrypt (sujet de stage).

---

## Contexte du lab

| Élément | Valeur |
|---|---|
| Service testé | Pi-hole, CT 110, `https://pihole.home.arpa/admin` |
| Client ACME | acme.sh 3.1.9 (`/root/.acme.sh`), mode webroot `/var/www/html`, clé `ec-384` |
| CA | step-ca, CT 120 (`pki.home.arpa`), certificats de 90 j |
| Supervision | Zabbix (agent 2, modèle *Website certificate*, seuil 20 j, lecture toutes les 15 min) ; Uptime Kuma (sonde toutes les 60 s, page de statut `lab`) ; compte à rebours dans Homarr |

## Prérequis
- [[Installer Pi-hole dans un LXC Proxmox]] (étape 8 : HTTPS par acme.sh)
- [[Installer Zabbix 8.0 dans une VM Debian]] (étape 13 : surveillance des certificats)
- [[Installer Uptime Kuma derrière Caddy sur docker01]]

## Étapes

### 0. Préparer et relever l'état « avant »
🔧 pve :
```bash
pct snapshot 110 avant-test-certificats
pct enter 110
```
📦 Conteneur Pi-hole :
```bash
/root/.acme.sh/acme.sh --list
echo | openssl s_client -connect pihole.home.arpa:443 -servername pihole.home.arpa 2>/dev/null | openssl x509 -noout -serial -dates
```
- `--list` : certificats gérés et **date du prochain renouvellement** (*Renew*).
- `-serial` : numéro de série, identifiant unique donné par la CA ; il prouvera à chaque étape que le certificat servi a **réellement changé**.

![[certtest-01-avant.png]]
*État initial : série DC292C…9260, valable jusqu'au 23/03/2027 ; renouvellement prévu le 21/01/2027.*

> [!note] Découverte n° 1 — seuil de renouvellement d'acme.sh
> *Renew* = 21/01/2027, soit **≈ 30 jours après l'émission** : acme.sh renouvelle quand il reste **≈ 60 jours**, alors que Proxmox, Caddy, certbot et le plugin OPNsense le font à ≈ 30 jours. Le compte à rebours de Homarr a été corrigé (seuil par service : `SEUILS = { "Pi-hole": 60 }`).

### 1. Simuler une expiration proche : certificat de 2 heures
📦 Conteneur Pi-hole :
```bash
/root/.acme.sh/acme.sh --issue -d pihole.home.arpa -w /var/www/html --keylength ec-384 --valid-to "+2h" --force
```
- `--valid-to "+2h"` : demande à step-ca une durée de 2 heures (acceptée car supérieure à la durée minimale de la CA).
- `--force` : obligatoire, le certificat en place n'étant pas « à renouveler ».

> [!warning] Découverte n° 2 — obtenir ≠ déployer
> Après `--issue`, Pi-hole servait **toujours l'ancien certificat** : `--issue` télécharge dans `/root/.acme.sh/…` mais n'installe pas. Le déploiement (copie + `reloadcmd`) se fait avec `--install-cert` (ou automatiquement lors d'un `--renew`).

```bash
/root/.acme.sh/acme.sh --install-cert -d pihole.home.arpa --ecc \
  --key-file /etc/pihole/pihole.home.arpa.key \
  --fullchain-file /etc/pihole/pihole.home.arpa.crt \
  --reloadcmd "cat /etc/pihole/pihole.home.arpa.crt /etc/pihole/pihole.home.arpa.key > /etc/pihole/tls.pem && chown pihole:pihole /etc/pihole/tls.pem && chmod 600 /etc/pihole/tls.pem && systemctl restart pihole-FTL"
sleep 5
echo | openssl s_client -connect pihole.home.arpa:443 -servername pihole.home.arpa 2>/dev/null | openssl x509 -noout -serial -dates
```
(`sleep 5` : laisser Pi-hole redémarrer, sinon `Could not find certificate`.)

![[certtest-02-certificat-2h.png]]
*Nouveau certificat 1722C8…4136, valable de 14:09 à 16:10 GMT, installé (Reload successful).*

**Réaction de la supervision** :

![[certtest-03-compteur-rouge.png]]
*Compte à rebours Homarr : Pi-hole passe en rouge, en tête de liste.*

![[certtest-04-kuma-0-jour.png]]
*Sonde Kuma : « 0 jours », expiration le 23/12/2026 ; la sonde reste verte (le certificat est encore valide).*

![[certtest-05-kuma-badge-absent.png]]
*Page de statut Kuma : le badge d'expiration de Pi-hole a disparu, alors que celui de Homarr (89 j) est affiché.*

> [!warning] Découverte n° 3 — limite d'Uptime Kuma à « 0 jour »
> L'API de la page de statut ne renvoie le nombre de jours que s'il existe une valeur : à **moins d'un jour**, la valeur 0 est traitée comme « vide » (`certExpiryDaysRemaining` vide, `validCert: false`). Le badge disparaît **au moment où il serait le plus utile**. Le compte à rebours affiche désormais « moins d'1 jour restant ou certificat invalide ». Leçon : **tester un indicateur dans les cas limites** avant de s'y fier.

Zabbix (*Surveillance → Dernières données* → hôte `Certificat pihole.home.arpa`, élément `[pihole.home.arpa]: Get` → **Exécuter maintenant**, puis *Surveillance → Problèmes*) :

![[certtest-06-zabbix-alertes.png]]
*Zabbix : « Fingerprint has changed » (Information) et « SSL certificate expires soon (less than 20 days) » (Avertissement).*

Zabbix lit le certificat **directement** : pas de trou à 0 jour. Kuma et Zabbix se complètent.

### 2. Renouvellement (comme le ferait la tâche cron)
> [!warning] Découverte n° 4 — option mémorisée
> acme.sh **mémorise** `--valid-to "+2h"` dans `pihole.home.arpa.conf` : un renouvellement tel quel redemanderait 2 heures. La ligne est supprimée avant de renouveler.

📦 Conteneur Pi-hole :
```bash
grep -n "Valid_To" /root/.acme.sh/pihole.home.arpa_ecc/pihole.home.arpa.conf
sed -i "/^Le_Valid_To=/d" /root/.acme.sh/pihole.home.arpa_ecc/pihole.home.arpa.conf
grep -c "Valid_To" /root/.acme.sh/pihole.home.arpa_ecc/pihole.home.arpa.conf     # 0
/root/.acme.sh/acme.sh --renew -d pihole.home.arpa --ecc --force
sleep 5
echo | openssl s_client -connect pihole.home.arpa:443 -servername pihole.home.arpa 2>/dev/null | openssl x509 -noout -serial -dates
```
`--renew` relit la configuration mémorisée (CA, webroot, installation) : obtention **et** déploiement automatiques, sans intervention.

![[certtest-07-renouvellement.png]]
*Renouvellement : installation et rechargement automatiques ; série B4E676…1FC9, valable jusqu'au 23/03/2027.*

Retour au vert : le compte à rebours repasse à 89 j (prochain test Kuma, ≤ 1 min) ; Zabbix résout l'alerte à sa lecture suivante (forcée par « Exécuter maintenant »). Chaque outil a **son propre rythme** : un problème n'apparaît et ne disparaît qu'au passage suivant.

**Acquitter le changement d'empreinte** : le déclencheur « Fingerprint has changed » ne se résout pas seul ; un humain confirme que le changement était prévu. *Problèmes* → lien **Actualiser** de la ligne → message `Renouvellement prévu (test des certificats)` → ✅ **Confirmer** + ✅ **Fermer le problème** → Actualiser.

![[certtest-08-zabbix-resolu.png]]
*Les deux problèmes sont RÉSOLUS : l'avertissement automatiquement (15:36:23), l'information par acquittement (15:40:20).*

![[certtest-09-zabbix-tracabilite.png]]
*Traçabilité : Zabbix enregistre qui a résolu le problème.*

> [!todo] Amélioration
> Le problème a été fermé par le compte par défaut « Admin » : créer un **compte nominatif** (rôle Super admin) et désactiver « Admin », pour savoir **qui** agit.

### 3. Révocation
📦 Conteneur Pi-hole :
```bash
/root/.acme.sh/acme.sh --revoke -d pihole.home.arpa --ecc
sleep 2
echo | openssl s_client -connect pihole.home.arpa:443 -servername pihole.home.arpa 2>/dev/null | openssl x509 -noout -serial -dates
```
- La demande est signée avec la **clé du compte ACME** qui a obtenu le certificat (« Trying account key first ») : personne d'autre ne peut le révoquer.

![[certtest-10-revocation.png]]
*« Successfully revoked »… et Pi-hole sert toujours B4E676…1FC9.*

🔧 Preuve côté CA (pve) :
```bash
pct exec 120 -- journalctl -u step-ca --since "15 min ago" --no-pager | grep -i revok
```

![[certtest-11-journal-step-ca.png]]
*Journal de step-ca : `POST /acme/acme/revoke-cert`, statut 200, depuis 10.10.20.10 (Pi-hole), motif « unspecified ».*

Le numéro de série est journalisé en **décimal** : `240457665256917800765406221042300952521` = `0xB4E67637B5E025AE6E7726899D771FC9`, le certificat révoqué.

🌐 Navigateur (navigation privée) sur `https://pihole.home.arpa/admin` :

![[certtest-12-navigateur-revoque.png]]
*Le navigateur accepte le certificat révoqué, sans avertissement.*

> [!important] Leçon principale — révocation passive
> | Acteur | Ce qu'il sait | Pourquoi |
> |---|---|---|
> | step-ca | « révoqué » | inscrit dans son registre |
> | Navigateur, Kuma, Zabbix | « valide » | la CA ne **publie** pas la révocation : ni **CRL**, ni **OCSP** |
> | Pi-hole | le sert toujours | révoquer ne retire rien du serveur |
>
> Révoquer **ne suffit pas** : il faut **remplacer immédiatement** le certificat. Pour que les clients refusent un certificat révoqué, la CA doit publier une CRL ou un service OCSP, et les clients doivent les consulter. Vérification de la configuration de la CA : `pct exec 120 -- grep -ic "crl" /etc/step-ca/config/ca.json` → **`0`** : aucune CRL configurée, révocation passive confirmée.

> [!warning] Découverte n° 5 — même clé privée à chaque renouvellement
> L'empreinte de la clé publique (`bb3571f6…77cb`) était **identique** depuis le premier certificat : acme.sh **réutilise la clé** et ne change que le certificat. Si la révocation est due à une **clé compromise**, un nouveau certificat sur la même clé ne sert à rien.

### 4. Remise en état avec une nouvelle clé
📦 Conteneur Pi-hole :
```bash
/root/.acme.sh/acme.sh --renew -d pihole.home.arpa --ecc --force --always-force-new-domain-key
sleep 5
echo | openssl s_client -connect pihole.home.arpa:443 -servername pihole.home.arpa 2>/dev/null | openssl x509 -noout -pubkey | openssl pkey -pubin -outform der 2>/dev/null | sha256sum
echo | openssl s_client -connect pihole.home.arpa:443 -servername pihole.home.arpa 2>/dev/null | openssl x509 -noout -serial -dates
```
- `--always-force-new-domain-key` : nouvelle clé privée à ce renouvellement **et aux suivants** (option mémorisée) : rotation régulière des clés, bonne pratique.
- acme.sh prépare aussi la clé suivante (`pihole.home.arpa.key.next`).
- `sha256sum` de la clé publique : doit différer de `bb3571f6…`.

![[certtest-13-nouvelle-cle.png]]
*Nouvelle clé ec-384 (empreinte b4656ea0…), nouveau certificat BA2601…146E valable jusqu'au 23/03/2027.*

## Synthèse du test

| Étape | Numéro de série | Clé publique | Expire le | Statut |
|---|---|---|---|---|
| Avant le test | DC292C…9260 | bb3571f6… | 23/03/2027 | remplacé |
| Certificat court | 1722C8…4136 | bb3571f6… | 23/12/2026 16:10 GMT | remplacé |
| Renouvellement | B4E676…1FC9 | bb3571f6… | 23/03/2027 | **révoqué** |
| Remise en état | BA2601…146E | **b4656ea0…** | 23/03/2027 | en service |

| Ce que le test a démontré | Ce qu'il faut retenir |
|---|---|
| L'alerte d'expiration fonctionne (Zabbix, 20 j) | Un renouvellement raté laisse au moins 20 jours pour réagir |
| Le renouvellement est automatique et redéploie seul | Vérifier aussi la `reloadcmd` : obtenir ≠ déployer |
| Kuma masque le badge sous 1 jour | Ne pas se fier à un seul outil ; tester les cas limites |
| La révocation est passive | Révoquer + remplacer + **changer de clé** ; publier CRL/OCSP pour une révocation active |
| Chaque événement est horodaté et acquitté | Traçabilité, idéalement avec un compte nominatif |

## Nettoyage
Une fois le test validé et documenté, supprimer le snapshot (🔧 pve) : `pct delsnapshot 110 avant-test-certificats`.

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| Ancien certificat toujours servi après `--issue` | `--issue` n'installe pas | `--install-cert …` ou `--renew` |
| `Could not find certificate from <stdin>` | Pi-hole en cours de redémarrage | `sleep 5` puis relancer |
| Le renouvellement redemande une courte durée | `Le_Valid_To` mémorisé | Supprimer la ligne dans `pihole.home.arpa.conf` |
| Zabbix toujours en problème après le renouvellement | Lecture toutes les 15 min | *Dernières données* → `Get` → Exécuter maintenant |
| « Fingerprint has changed » ne se ferme pas | Fermeture manuelle prévue par le modèle | Actualiser → Confirmer + Fermer le problème |
| Navigateur qui accepte un certificat révoqué | Révocation passive (ni CRL ni OCSP) | Normal : remplacer le certificat |

## Définitions
- **Révocation** : déclaration par la CA qu'un certificat ne doit plus être utilisé avant sa date d'expiration.
- **Révocation passive** : la CA enregistre la révocation sans la publier ; les clients ne peuvent pas la connaître.
- **CRL** (*Certificate Revocation List*) : liste signée des certificats révoqués, publiée par la CA et téléchargée par les clients.
- **OCSP** (*Online Certificate Status Protocol*) : service interrogé en direct pour savoir si un certificat est révoqué.
- **Numéro de série** : identifiant unique d'un certificat chez une CA (affiché en hexadécimal par `openssl`, en décimal dans les journaux step-ca).
- **Empreinte de clé publique** : condensé SHA-256 de la clé publique ; identique tant que la clé privée ne change pas.
- **Rotation de clé** : remplacement régulier de la clé privée.
- **Acquittement** : confirmation par un humain qu'un événement de supervision a été vu et expliqué.
- **Compte nominatif** : compte rattaché à une personne identifiée (traçabilité).

## Voir aussi
- [[Créer une PKI interne avec step-ca]]
- [[Installer Pi-hole dans un LXC Proxmox]]
- [[Installer Zabbix 8.0 dans une VM Debian]]
- [[Installer Uptime Kuma derrière Caddy sur docker01]]
