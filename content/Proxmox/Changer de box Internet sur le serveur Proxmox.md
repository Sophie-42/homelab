---
type: procédure
domaine: Réseau
os: Proxmox VE 9.3 / OPNsense 26.7
tags: [homelab, proxmox, réseau, passerelle, dns, box, fai, freebox]
source: discussion Claude
statut: validée
créé: 2026-12-11
---

# Changer de box Internet sur le serveur Proxmox

> [!warning] Mise à jour 13/12/2026
> Proxmox n'a plus d'adresse sur le réseau de la maison et sort par OPNsense : voir [[Restreindre l'accès à Proxmox au réseau MGMT]]. Cette fiche décrit l'ancienne configuration.

> [!info] Objectif
> Passer d'une box à une autre (ici Livebox Orange → Freebox) sans perdre l'accès au lab : seule la **passerelle** et le **DNS** de Proxmox changent, OPNsense s'adapte seul.

## Contexte du lab

| Élément | Avant (Livebox) | Après (Freebox) |
|---|---|---|
| Réseau maison | `192.168.1.0/24` | `192.168.1.0/24` |
| Passerelle / DNS de la box | `192.168.1.1` | `192.168.1.254` |
| Proxmox `pve` | `192.168.1.200` (fixe) | `192.168.1.200` (inchangé) |
| OPNsense WAN | DHCP | DHCP (nouvelle IP automatiquement) |
| Pare-feu Proxmox (LAN `192.168.1.0/24`) | — | inchangé |

## Prérequis

- La nouvelle box est branchée et connectée à Internet.
- PC sur le réseau de la nouvelle box (wifi ou câble).

## Étapes

### 1. Relever l'adresse de la nouvelle box
Sur le PC, dans un cmd :

```powershell
ipconfig
```

Ligne **Passerelle par défaut** de la carte active → ici `192.168.1.254`.

> [!note]
> Si le réseau de la nouvelle box n'est pas `192.168.1.0/24`, il faut aussi changer l'IP de `pve` et les règles du pare-feu Proxmox.

### 2. Se connecter à Proxmox en local
Le PC et `pve` sont sur le même réseau : **https://192.168.1.200:8006** → **pve → Shell** (pas besoin d'Internet ni d'écran sur le serveur).

### 3. Changer la passerelle et le DNS

```bash
cp /etc/network/interfaces /root/interfaces.avant-free
sed -i 's/gateway 192.168.1.1$/gateway 192.168.1.254/' /etc/network/interfaces
grep gateway /etc/network/interfaces
printf "search home.arpa\nnameserver 192.168.1.254\nnameserver 9.9.9.9\n" > /etc/resolv.conf
ifreload -a
```

- `cp` : copie de secours.
- `sed` : remplace la passerelle.
- `grep` : vérifie → `gateway 192.168.1.254`.
- `printf` : DNS = box, puis Quad9 en secours.
- `ifreload -a` : applique la configuration réseau.

> [!tip] DNS et Tailscale
> Sur `pve`, Tailscale est réglé avec `tailscale set --accept-dns=false` : il ne réécrit pas `/etc/resolv.conf`, qui se modifie donc directement.

## Vérification

```bash
ping -c 2 9.9.9.9          # Internet
ping -c 2 debian.org       # DNS
tailscale status           # pve, opnsense… en ligne
pct exec 110 -- dig @127.0.0.1 debian.org +short       # Pi-hole → Unbound (OPNsense) OK
pct exec 110 -- dig @127.0.0.1 doubleclick.net +short  # 0.0.0.0 = filtrage OK
```

## Retour arrière

```bash
cp /root/interfaces.avant-free /etc/network/interfaces
printf "search home.arpa\nnameserver 192.168.1.1\nnameserver 9.9.9.9\n" > /etc/resolv.conf
ifreload -a
```

## Captures de validation

> [!success] Preuves que la procédure a fonctionné

![[box-01-bascule-free.png]]
*Bascule vers la Freebox : la passerelle passe à `192.168.1.254`, puis `ping 9.9.9.9` et `ping debian.org` répondent et Tailscale reste connecté.*

> [!warning] À flouter avant tout partage
> Les lignes `tailscale status` affichent l'adresse e-mail du compte Tailscale.

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| `ping 9.9.9.9` échoue | Passerelle incorrecte | `grep gateway /etc/network/interfaces`, comparer avec `ipconfig` |
| `ping 9.9.9.9` OK, `debian.org` KO | DNS | Vérifier `/etc/resolv.conf` |
| Pi-hole : timeout ponctuel vers `10.10.20.1` | Unbound se réajuste après le changement de WAN | Relancer la requête après quelques secondes |
| `tailscale ping` KO depuis l'extérieur pendant la migration | Box sans Internet | Attendre la synchro de la box |

## Définitions

- **Passerelle (gateway)** : l'équipement par lequel sort le trafic vers Internet (la box).
- **FAI** : fournisseur d'accès à Internet.
- **resolv.conf** : fichier Linux qui liste les serveurs DNS à utiliser.
- **ifreload -a** : recharge la configuration réseau de Proxmox sans redémarrer.
- **Quad9 (9.9.9.9)** : DNS public qui bloque les domaines malveillants connus.

## Voir aussi

- [[Installer Proxmox VE sur le serveur homelab]]
- [[Accéder à Proxmox à distance avec Tailscale]]
- [[Installer Pi-hole dans un LXC Proxmox]]
