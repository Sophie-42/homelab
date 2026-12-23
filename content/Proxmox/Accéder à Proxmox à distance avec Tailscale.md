---
type: procédure
domaine: Réseau
os: Proxmox VE 9.3 (Debian 13) / Windows 11
tags: [procédure, homelab, proxmox, tailscale, vpn, accès-distant]
source: discussion Claude (réalisé le 30/11/2026)
statut: validée
créé: 2026-11-30
---

# Accéder à Proxmox à distance avec Tailscale

> [!warning] Mise à jour 13/12/2026
> Proxmox n'a plus d'adresse sur le réseau de la maison et sort par OPNsense : voir [[Restreindre l'accès à Proxmox au réseau MGMT]]. Cette fiche décrit l'ancienne configuration.

> [!info] Objectif
> Joindre l'interface web et le SSH de Proxmox depuis l'extérieur (4G, déplacement) à travers Tailscale, sans ouvrir aucun port sur la box.

## Contexte du lab
| Élément | Valeur |
|---|---|
| Serveur | `pve.home.arpa` – LAN `192.168.1.200` |
| Adresse Tailscale du serveur | `100.x.y.z` |
| Plage Tailscale | `100.x.y.z/10` |
| Interface web à distance | `https://100.x.y.z:8006` |
| SSH à distance | `ssh root@100.x.y.z` (clé uniquement) |
| Appareils Tailscale | PC portable, Pixel, serveur `pve` |

> [!warning] Solution provisoire
> Tailscale est installé directement sur l'hôte Proxmox en attendant OPNsense. La cible (phase 2) : Tailscale sur OPNsense en routeur de sous-réseau, annonçant seulement MGMT et SERVERS. Désinstaller alors Tailscale de l'hôte et retirer les règles 100.x.y.z/10.

> [!warning] Réseau de la mairie
> Ne pas établir de tunnel vers le lab depuis le réseau de la mairie sans accord du RSSI (charte informatique). Utiliser le partage de connexion 4G du Pixel.

## Prérequis
- Compte Tailscale protégé par MFA, client Tailscale installé et connecté sur le portable et le Pixel.
- Accès SSH par clé : [[Sécuriser l'accès SSH à Proxmox par clé]].
- Pare-feu Proxmox actif : [[Activer le pare-feu Proxmox sans perdre l'accès]].
- Être sur le réseau local pour l'installation.

## Étapes

### 1. Installer Tailscale sur Proxmox
Depuis le réseau local :
```bash
ssh root@192.168.1.200
curl -fsSL https://tailscale.com/install.sh | sh
```
Le script officiel ajoute le dépôt signé de Tailscale et installe le paquet (mises à jour ensuite via `apt`). Il peut être relu avant exécution : `https://tailscale.com/install.sh`.

### 2. Rattacher le serveur au compte Tailscale
```bash
tailscale up
```
1. Ouvrir le lien `https://login.tailscale.com/a/...` affiché, sur le portable.
2. Se connecter (MFA) et autoriser la machine `pve`.
3. Le terminal affiche `Success.`

### 3. Relever l'adresse Tailscale
```bash
tailscale ip -4
```
→ `100.x.y.z`. La noter dans KeePassXC (entrée Proxmox).

### 4. Autoriser Tailscale dans le pare-feu Proxmox
**Datacenter → Firewall → Add**, deux règles :

| Champ | Règle web | Règle SSH |
|---|---|---|
| Direction | `in` | `in` |
| Action | `ACCEPT` | `ACCEPT` |
| Source | `100.x.y.z/10` | `100.x.y.z/10` |
| Protocol | `tcp` | `tcp` |
| Dest. port | `8006` | `22` |
| Comment | `Interface web via Tailscale` | `SSH via Tailscale` |

Relire les ports avant de valider.

### 5. Tester en conditions réelles
1. Couper le Wi-Fi de la maison, activer le partage 4G du Pixel ; vérifier que Tailscale est connecté sur le portable.
2. Navigateur : `https://100.x.y.z:8006` → page de connexion.
3. Connexion avec `sophie`, realm **Proxmox VE authentication server**, puis code TOTP.
4. SSH :
```bat
ssh root@100.x.y.z
```
→ passphrase de la clé, puis `root@pve:~#`. L'empreinte du serveur proposée est la même que sur `192.168.1.200`.

## Vérification
```bash
tailscale status            # pve et les appareils apparaissent
tailscale ip -4             # adresse 100.x du serveur
pve-firewall status         # pare-feu actif
last -n 5                   # dernières connexions SSH et leur origine
```
La ligne `Last login: ... from 100.x.x.x` à la connexion SSH indique une connexion passée par Tailscale.

## Captures de validation

> [!success] Preuves que la procédure a fonctionné

![[pve-tailscale-01-ip.png]]
*Tailscale connecté sur pve, avec son adresse du réseau privé Tailscale.*

![[pve-tailscale-02-ssh.png]]
*Connexion SSH à pve à travers Tailscale, authentifiée par clé.*

## Dépannage
| Symptôme | Cause probable | Solution |
|---|---|---|
| Page Proxmox injoignable en 4G | Tailscale déconnecté sur le portable, ou règle 100.x.y.z/10 absente | Vérifier l'icône Tailscale, puis les règles du pare-feu |
| `Login failed: authentication failure (401)` avec `sophie` | Realm laissé sur *Linux PAM* | Choisir **Proxmox VE authentication server**, ou saisir `sophie@pve` comme nom d'utilisateur |
| `ssh sophie@...` → `Permission denied (publickey)` | `sophie@pve` est un compte de l'interface web, pas un compte Linux | Se connecter en SSH avec `root` et la clé |
| Avertissement « authenticity of host ... can't be established » | Nouvelle adresse (100.x) pour un serveur déjà connu | Vérifier que l'empreinte est identique à celle déjà connue, puis `yes` |

**Diagnostiquer un échec de connexion web dans les journaux :**
```bash
journalctl -u pvedaemon --since "15 min ago" | grep -i "authentication failure"
```
- `user=sophie@pam ... no such user` → mauvais realm.
- `user=sophie@pve ... invalid credentials` → mot de passe erroné (réinitialiser : `pveum passwd sophie@pve`).
- `rhost=` → adresse d'origine de la tentative ; une adresse inconnue est un signal d'alerte.

## Définitions
- **Tailscale** : VPN maillé basé sur WireGuard ; chaque appareil reçoit une adresse `100.x` et communique en direct, chiffré, sans ouverture de port.
- **VPN** : réseau privé virtuel, tunnel chiffré entre des machines à travers Internet.
- **100.x.y.z/10** : plage d'adresses partagée (CGNAT) utilisée par Tailscale (`100.x.y.z` à `100.x.y.z`).
- **Routeur de sous-réseau (subnet router)** : appareil Tailscale qui rend joignable un réseau entier.
- **Realm** : source d'authentification de Proxmox (`pam` = comptes Linux, `pve` = comptes Proxmox).
- **journalctl** : outil de lecture des journaux système (systemd).
- **rhost** : adresse distante d'où provient une connexion.

## Voir aussi
- [[Activer le pare-feu Proxmox sans perdre l'accès]]
- [[Sécuriser l'accès SSH à Proxmox par clé]]
- [[Créer un compte administrateur Proxmox non root]]
