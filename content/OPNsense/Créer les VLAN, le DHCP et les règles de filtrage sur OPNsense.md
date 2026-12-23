---
type: procédure
domaine: Réseau
os: OPNsense 26.7 sur Proxmox VE 9.3
tags: [procédure, homelab, opnsense, vlan, dhcp, dnsmasq, pare-feu, segmentation]
source: discussion Claude (01/12/2026)
statut: validée
créé: 2026-12-01
---

# Créer les VLAN, le DHCP et les règles de filtrage sur OPNsense

> [!info] Objectif
> Découper le lab en réseaux isolés (VLAN), leur distribuer des adresses par DHCP et appliquer une politique « tout refuser par défaut ».

## Contexte du lab
| Réseau | VLAN | Interface OPNsense | Plage | Passerelle | DHCP | Peut joindre |
|---|---|---|---|---|---|---|
| LAN (administration) | — (sans tag) | `lan` – `vtnet1` | `10.10.10.0/24` | `10.10.10.1` | `.100`–`.200` | tout |
| SERVERS | 20 | `opt1` – `vlan01` | `10.10.20.0/24` | `10.10.20.1` | `.100`–`.200` | DNS d'OPNsense, Internet |
| ENTREPRISE | 30 | `opt2` – `vlan02` | `10.10.30.0/24` | `10.10.30.1` | `.100`–`.200` | DNS d'OPNsense, Internet |
| ATTAQUE | 40 | `opt3` – `vlan03` | `10.10.40.0/24` | `10.10.40.1` | `.100`–`.200` | rien |

Adresses fixes : `.2` à `.99`. Transport : pont Proxmox `vmbr1` (VLAN aware) → carte `vtnet1` d'OPNsense (trunk).

## Prérequis
- OPNsense installé, LAN en `10.10.10.1/24` : [[Installer OPNsense en VM sur Proxmox]].
- `vmbr1` créé avec **VLAN aware** coché.

## Étapes

### 1. Créer les VLAN
**Interfaces → Périphériques → VLAN → +** :

| Parent | Tag | Description |
|---|---|---|
| `vtnet1` | `20` | `SERVERS` |
| `vtnet1` | `30` | `ENTREPRISE` |
| `vtnet1` | `40` | `ATTAQUE` |

Priorité VLAN par défaut. **Sauvegarder** chaque VLAN, puis **Appliquer**. OPNsense les nomme `vlan01`, `vlan02`, `vlan03`.

### 2. Assigner et adresser les interfaces
**Interfaces → Assignations → +** pour chaque VLAN :

| Dispositif | Description | IPv4 statique |
|---|---|---|
| `vlan01` | `SERVERS` | `10.10.20.1/24` |
| `vlan02` | `ENTREPRISE` | `10.10.30.1/24` |
| `vlan03` | `ATTAQUE` | `10.10.40.1/24` |

**Activé** et **Verrouiller** cochés, IPv6 : aucun. **Sauvegarder**, **Appliquer**.

> [!warning] Masque
> Vérifier que chaque interface est en `/24` dans la liste des assignations. Un masque plus court (ex. `/21`) déborderait sur les plages voisines.

### 3. Activer le DHCP (Dnsmasq)
**Services → DNS & DHCP Dnsmasq → Général** :
- **Activer** : coché
- **Interface** : LAN, SERVERS, ENTREPRISE, ATTAQUE (**jamais WAN**)
- **Appliquer**

Le port d'écoute DNS de Dnsmasq reste `53053` : le DNS (port 53) est assuré par Unbound.

**Onglet Plages DHCP → +** :

| Interface | Début | Fin | Description |
|---|---|---|---|
| SERVERS | `10.10.20.100` | `10.10.20.200` | `DHCP SERVERS` |
| ENTREPRISE | `10.10.30.100` | `10.10.30.200` | `DHCP ENTREPRISE` |
| ATTAQUE | `10.10.40.100` | `10.10.40.200` | `DHCP ATTAQUE` |

Domaine vide (reprend `home.arpa`). **Appliquer**.

> [!warning] DHCP sur le WAN
> Activer Dnsmasq sur le WAN ferait d'OPNsense un serveur DHCP pirate sur le réseau de la maison, en concurrence avec la box.

### 4. Créer l'alias des réseaux privés
**Pare-feu → Alias → +** :
- **Nom** : `RESEAUX_PRIVES`
- **Type** : Réseau(x)
- **Contenu** : `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`
- **Description** : `Plages privées RFC1918`
- **Sauvegarder**, **Appliquer**

### 5. Règles SERVERS et ENTREPRISE (règles flottantes)
**Pare-feu → Règles → +**, avec **Interface (rule)** = SERVERS + ENTREPRISE et **Source** = SERVERS network + ENTREPRISE network (jamais ATTAQUE). Dans cet ordre :

| # | Action | Protocole | Destination | Port | Journaliser | Description |
|---|---|---|---|---|---|---|
| 1 | Autoriser | TCP/UDP | Ce pare-feu | DOMAIN (53) | non | `DNS vers OPNsense` |
| 2 | Bloquer | any | `RESEAUX_PRIVES` | any | **oui** | `Bloquer vers réseaux privés` |
| 3 | Autoriser | any | any | any | non | `Accès Internet` |

Direction Entrée, IPv4, **Rapide** coché, état conservé. **Appliquer**.

Sélectionner plusieurs interfaces crée des **règles flottantes**, lues avant les règles propres à chaque interface. Une future exception entre VLAN (supervision, Active Directory) se place **au-dessus** de la règle 2.

### 6. Règle ATTAQUE (isolation totale)
**Pare-feu → Règles → ATTAQUE → +** :
- **Action** : Bloquer
- **Interface (rule)** : ATTAQUE uniquement
- **Version** : any (IPv4 + IPv6), **Protocole** : any
- **Source** : ATTAQUE network, **Destination** : any
- **Journaliser** : coché
- **Description** : `Isolation totale – aucune sortie`
- **Sauvegarder**, **Appliquer**

Sans règle, tout est déjà bloqué ; cette règle rend l'intention explicite et enregistre les tentatives.

### 7. Placer une VM dans un VLAN (Proxmox)
Carte réseau de la VM : **Bridge** `vmbr1`, **VLAN Tag** `20` (SERVERS), `30` (ENTREPRISE) ou `40` (ATTAQUE). La VM reçoit son adresse, sa passerelle et son DNS par DHCP.

## Vérification
- **Interfaces → Assignations** : SERVERS `10.10.20.1/24`, ENTREPRISE `10.10.30.1/24`, ATTAQUE `10.10.40.1/24`, prises vertes.
- **Dnsmasq → Plages DHCP** : une plage par réseau.
- Test réalisé avec un conteneur LXC de test (VLAN 20 puis 40) :

| Depuis | Test | Résultat attendu |
|---|---|---|
| SERVERS / ENTREPRISE | `ping 9.9.9.9`, résolution d'un nom | OK |
| SERVERS | `ping 10.10.30.1` (ENTREPRISE), `ping 10.10.10.1` (LAN) | bloqué |
| ATTAQUE | `ping 9.9.9.9`, `ping 10.10.20.1` | bloqué |

- **Pare-feu → Journaux → Live** : les blocages journalisés apparaissent.

## Captures de validation

> [!success] Preuves que la procédure a fonctionné

![[vlan-01-liste.png]]
*Les trois VLAN créés sur l'interface LAN : 20 SERVERS, 30 ENTREPRISE, 40 ATTAQUE.*

![[vlan-02-interfaces.png]]
*Interfaces assignées et adressées en `.1/24` sur chaque réseau.*

![[vlan-03-regles-flottantes.png]]
*Règles flottantes : DNS vers OPNsense, blocage vers les réseaux privés, puis accès Internet.*

![[vlan-04-test.png]]
*Test avec un conteneur dans le VLAN 20 : bail DHCP reçu (`10.10.20.106`) et accès Internet fonctionnel.*

## Dépannage
| Symptôme | Cause probable | Solution |
|---|---|---|
| Pas d'adresse DHCP sur une VM | Interface absente de Dnsmasq, ou plage manquante | Vérifier **Général → Interface** et **Plages DHCP** |
| VM sans réponse du tout | Tag VLAN absent ou erroné sur la carte de la VM | Vérifier le **VLAN Tag** dans Proxmox et `vmbr1` VLAN aware |
| SERVERS sans Internet | Ordre des règles, ou règle 3 manquante | Vérifier l'ordre DNS → blocage → Internet |
| Menu « VLAN » introuvable | Emplacement selon la version | **Interfaces → Périphériques → VLAN** |

## Définitions
- **VLAN** : réseau logique isolé sur un même équipement, identifié par un tag (802.1Q).
- **Trunk / port d'accès** : lien qui transporte plusieurs VLAN / port rattaché à un seul VLAN.
- **Passerelle** : routeur d'un réseau ; ici OPNsense en `.1`.
- **DHCP** : distribution automatique d'adresse, passerelle et DNS.
- **Dnsmasq** : service DHCP (et DNS secondaire) d'OPNsense ; **Unbound** assure le DNS principal.
- **Alias** : nom regroupant des adresses ou réseaux, réutilisable dans les règles.
- **RFC1918** : plages d'adresses privées.
- **Règle flottante** : règle appliquée à plusieurs interfaces, évaluée avant les règles d'interface.
- **Rapide (quick)** : la première règle qui correspond s'applique, les suivantes sont ignorées.
- **Pare-feu à états** : les réponses d'une connexion autorisée repassent automatiquement.

## Voir aussi
- [[Installer OPNsense en VM sur Proxmox]]
- [[Activer la double authentification TOTP sur OPNsense]]
