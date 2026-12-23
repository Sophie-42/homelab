---
type: procédure
domaine: Réseau
os: OPNsense 26.7 / Proxmox VE 9.3
tags: [homelab, opnsense, tailscale, vpn, subnet-router, accès-distant]
source: discussion Claude
statut: validée
créé: 2026-12-10
---

# Accéder au lab à distance avec Tailscale sur OPNsense

> [!info] Objectif
> Faire d'OPNsense un **routeur de sous-réseau** Tailscale : depuis n'importe où (4G), joindre directement le réseau d'administration (MGMT) et les serveurs, sans tunnel SSH et sans rien exposer sur Internet.

## Contexte du lab

| Élément | Valeur |
|---|---|
| Pare-feu | VM 100 — OPNsense — LAN/MGMT `10.10.10.1` |
| Routes annoncées | `10.10.10.0/24` (MGMT), `10.10.20.0/24` (SERVERS) |
| Non annoncées | `10.10.30.0/24` (ENTREPRISE), `10.10.40.0/24` (ATTAQUE) |
| Accès de secours | Tailscale sur Proxmox : `100.x.y.z:8006` |

## Prérequis

- Compte Tailscale et client Tailscale sur le PC portable
- OPNsense à jour (les plugins ne s'installent pas sur une version dépassée)

## Étapes

### 1. Faire un instantané de la VM
Proxmox → **VM 100 → Snapshots → Take Snapshot** → nom `avant-maj-<version>`, RAM non incluse.

### 2. Mettre OPNsense à jour
**Système → Micrologiciel → Statut → Vérifier les mises à jour → Mettre à jour**. OPNsense redémarre.

### 3. Créer une clé d'authentification Tailscale
login.tailscale.com → **Settings → Keys → Generate auth key** :
- Reusable : non
- Ephemeral : non
- Expiration : 1 jour
- Description : `opnsense`

Ranger la clé temporairement dans KeePassXC.

### 4. Installer le plugin
**Système → Micrologiciel → Greffons → « Click to view the community plugins »** → **os-tailscale** → **+**.

> [!tip] Traduction
> Dans l'interface française, Tailscale apparaît sous le nom **« Échelle de la queue »** (menu VPN).

### 5. Configurer Tailscale
**VPN → Échelle de la queue → Authentification** : coller la clé `<CLE_AUTH_TAILSCALE>` → **Appliquer**.

**VPN → Échelle de la queue → Paramètres** (mode avancé) :

| Champ | Valeur |
|---|---|
| Activé | ✅ |
| Port d'écoute | 41641 |
| Accepter le DNS | ❌ (OPNsense est le DNS du lab) |
| Annoncer le nœud de sortie | ❌ |
| Accepter les routes de sous-réseau | ❌ |
| Activer SSH | ❌ |
| Désactiver le SNAT | ❌ |

**Appliquer**.

### 6. Annoncer les routes
**Paramètres → onglet Routes annoncées → +** :
- `10.10.10.0/24` — MGMT
- `10.10.20.0/24` — SERVERS

**Appliquer**.

### 7. Approuver dans la console Tailscale
login.tailscale.com → **Machines → opnsense → ⋯** :
- **Edit route settings** → cocher les 2 routes → **Save**
- **Disable key expiry** (sinon déconnexion au bout de 180 jours)

Supprimer ensuite la clé d'authentification de KeePassXC (usage unique, déjà consommée).

## Vérification

- OPNsense : **VPN → Échelle de la queue → Statut → Homologues** → les autres appareils du tailnet apparaissent en vert.
- Console Tailscale : opnsense affiche **Subnets** et **Expiry disabled**.
- Depuis le PC (hors du réseau du lab) :

```powershell
ping 10.10.10.1
```

Puis ouvrir **https://10.10.10.1** → interface OPNsense.

## Captures de validation

> [!success] Preuves que la procédure a fonctionné

![[opn-tailscale-01-homologues.png]]
*OPNsense voit les autres appareils du réseau Tailscale.*

![[opn-tailscale-02-ping.png]]
*Depuis le PC, `ping 10.10.10.1` répond : le routage vers le réseau du lab passe par Tailscale.*

![[opn-tailscale-03-console-admin.png]]
*Console d'administration Tailscale : OPNsense est connecté, annonce les sous-réseaux du lab (`Subnets`) et l'expiration de sa clé est désactivée.*

> [!warning] À flouter avant tout partage
> Cette capture affiche l'adresse e-mail du compte Tailscale.

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| Plugin non installable : « update is required » | OPNsense pas à jour | Snapshot, puis mise à jour (étapes 1-2) |
| os-tailscale absent de la liste | Plugin communautaire masqué | « Click to view the community plugins » |
| Menu Tailscale introuvable | Traduction française | **VPN → Échelle de la queue** |
| « Service tailscale failed to start » | Clé d'authentification pas encore saisie | Renseigner la clé dans **Authentification** |
| Pas de route vers `10.10.x.x` | Routes non approuvées | Console → Edit route settings |

> [!warning] Bonnes pratiques
> - Hors de chez soi : uniquement en **4G**, pas sur un réseau tiers sans accord.
> - N'annoncer que les réseaux nécessaires (jamais ATTAQUE).
> - À prévoir : **ACL Tailscale** pour limiter quel appareil peut joindre MGMT.
> - Garder Tailscale sur Proxmox comme accès de secours tant que ce routage n'a pas fait ses preuves.

## Définitions

- **Tailscale** : VPN maillé basé sur WireGuard ; chaque appareil reçoit une adresse en `100.x.x.x`.
- **Tailnet** : l'ensemble des appareils de ton compte Tailscale.
- **Route de sous-réseau (subnet route)** : réseau qu'un appareil annonce au tailnet (« pour joindre 10.10.10.0/24, passez par moi »).
- **Nœud de sortie (exit node)** : appareil par lequel passe tout le trafic Internet d'un autre.
- **SNAT** : traduction de l'adresse source ; le trafic venant du tailnet semble provenir d'OPNsense.
- **Clé d'authentification** : jeton qui inscrit un appareil dans le tailnet sans connexion interactive.
- **Instantané (snapshot)** : photo de l'état d'une VM pour revenir en arrière.

## Voir aussi

- [[Accéder à Proxmox à distance avec Tailscale]]
- [[Installer OPNsense en VM sur Proxmox]]
- [[Créer les VLAN, le DHCP et les règles de filtrage sur OPNsense]]
