---
type: procédure
domaine: Sécurité
os: Proxmox VE 9.3 / OPNsense 26.7
tags: [homelab, proxmox, mgmt, pare-feu, durcissement, réseau]
source: discussion Claude
statut: validée
créé: 2026-12-13
---

# Restreindre l'accès à Proxmox au réseau MGMT

> [!info] Objectif
> Proxmox n'est plus joignable depuis le réseau de la maison (Freebox) : son interface web et SSH ne répondent que depuis le réseau d'administration MGMT (10.10.10.0/24), donc via Tailscale/OPNsense ou la console physique.

> [!question] Pourquoi
> Sur le réseau de la maison, n'importe quel appareil (robot, caméra, PC infecté) pouvait atteindre la page de connexion de Proxmox, tenter des mots de passe ou exploiter une faille. Le réseau d'administration doit être séparé du reste (feuille de route, phase 2).

## Contexte du lab

| Élément | Avant | Après |
|---|---|---|
| `vmbr0` (pont vers la Freebox) | `192.168.1.200/24`, passerelle box | **sans IP** (`manual`) : transporte seulement le WAN d'OPNsense |
| `vmbr1` (MGMT + VLAN) | `10.10.10.2/24` | `10.10.10.2/24` + **passerelle `10.10.10.1`** (OPNsense) |
| DNS de Proxmox | box / Quad9 | **Pi-hole** `10.10.20.10`, secours Unbound `10.10.10.1` |
| `/etc/hosts` | `192.168.1.200 pve.home.arpa pve` | `10.10.10.2 pve.home.arpa pve` |
| Accès | `https://192.168.1.200:8006` | **`https://pve.home.arpa:8006`** |

## Prérequis

- Écran et clavier utilisables sur le serveur (secours)
- Être connecté par `https://pve.home.arpa:8006` (et non par 192.168.1.200)
- Règles du nœud **pve → Firewall** : ACCEPT tcp 22 et 8006 depuis `10.10.10.0/24`

## Étapes

### 1. Sauvegarder les fichiers

```bash
cp /etc/network/interfaces /root/interfaces.avant-mgmt
cp /etc/resolv.conf /root/resolv.avant-mgmt
cp /etc/hosts /root/hosts.avant-mgmt
```

### 2. Modifier la configuration réseau

```bash
sed -i '/address 192.168.1.200\/24/d; /gateway 192.168.1.254/d; s/iface vmbr0 inet static/iface vmbr0 inet manual/; s#address 10.10.10.2/24#address 10.10.10.2/24\n        gateway 10.10.10.1#' /etc/network/interfaces
cat /etc/network/interfaces
```

> [!question] Pourquoi `vmbr0` reste
> Le pont relie toujours la carte physique à la VM OPNsense (son WAN). Il n'a simplement plus d'adresse : Proxmox n'est plus « présent » sur le réseau de la maison.

### 3. Mettre à jour `/etc/hosts`

```bash
sed -i 's/^192\.168\.1\.200\s/10.10.10.2 /' /etc/hosts
```

> [!question] Pourquoi
> Proxmox doit associer son nom à une adresse réellement configurée, sinon certains services refusent de démarrer. Ce fichier définit aussi le « réseau local » que Proxmox autorise implicitement pour l'administration.

### 4. DNS et application

```bash
printf "search home.arpa\nnameserver 10.10.20.10\nnameserver 10.10.10.1\n" > /etc/resolv.conf
ifreload -a
```

La session web ne coupe pas : elle passe par `10.10.10.2`, inchangée.

### 5. Nommer PBS dans Unbound
OPNsense → **Services → Unbound DNS → Substitutions** : `pbs.home.arpa` → `10.10.10.3` (PTR ✅).

### 6. Nettoyer le pare-feu Proxmox
**Datacenter → Firewall** : supprimer les règles `192.168.1.0/24` (22, 8006) et `100.x.y.z/10` (Tailscale direct). Garder les règles MGMT du nœud **pve**.

> [!question] Pourquoi supprimer les règles Tailscale direct
> Tailscale sur pve passe maintenant par OPNsense : si OPNsense tombe, il tombe aussi. Ce n'est plus un chemin de secours. Le seul vrai secours est la console physique.

## Vérification

```bash
ping -c 2 10.10.10.1      # OPNsense
ping -c 2 9.9.9.9         # Internet via OPNsense
ping -c 2 debian.org      # DNS
ping -c 2 pbs.home.arpa   # noms du lab
tailscale status
```

- `https://pve.home.arpa:8006` répond ; `ssh root@pve.home.arpa` fonctionne.
- `https://192.168.1.200:8006` **ne répond plus**.

## Retour arrière (console physique)

```bash
cp /root/interfaces.avant-mgmt /etc/network/interfaces
cp /root/resolv.avant-mgmt /etc/resolv.conf
cp /root/hosts.avant-mgmt /etc/hosts
ifreload -a
```

> [!warning] Conséquences à connaître
> - Si **OPNsense** est arrêté, Proxmox n'a plus Internet et n'est plus joignable à distance : utiliser **écran + clavier** sur le serveur.
> - Un changement de box n'impacte plus Proxmox (seul le WAN d'OPNsense, en DHCP, est concerné).

## Captures de validation

> [!success] Preuves que la procédure a fonctionné

![[mgmt-01-interfaces.png]]
*Nouvelle configuration réseau : `vmbr0` sans adresse, `vmbr1` en `10.10.10.2/24` avec OPNsense comme passerelle.*

![[mgmt-02-regles-noeud.png]]
*Règles du nœud : SSH et interface web acceptés uniquement depuis `10.10.10.0/24`.*

![[mgmt-03-politique-drop.png]]
*Pare-feu du datacenter activé avec une politique d'entrée `DROP`.*

## Définitions

- **MGMT** : réseau d'administration, réservé aux interfaces de gestion.
- **Pont sans IP (`manual`)** : switch virtuel qui transporte du trafic sans que l'hôte y ait d'adresse.
- **Passerelle** : routeur par lequel sortent les paquets vers les autres réseaux et Internet.
- **Règle implicite** : Proxmox autorise automatiquement 8006/22 depuis son propre réseau local.
- **Input DROP** : tout trafic entrant non autorisé explicitement est refusé.

## Voir aussi

- [[Activer le pare-feu Proxmox sans perdre l'accès]]
- [[Résoudre les noms home.arpa du lab]]
- [[Accéder au lab à distance avec Tailscale sur OPNsense]]
