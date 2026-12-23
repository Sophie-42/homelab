---
type: procédure
domaine: Virtualisation
os: Proxmox VE 9.3 (Debian 13 Trixie)
tags: [procédure, homelab, proxmox, mises-à-jour, apt]
source: discussion Claude (réalisé le 29/11/2026)
statut: validée
créé: 2026-11-29
---

# Configurer les dépôts gratuits et mettre à jour Proxmox

> [!info] Objectif
> Remplacer les dépôts payants (*enterprise*) par le dépôt gratuit *no-subscription*, puis appliquer les mises à jour de sécurité.

## Contexte du lab
| Élément | Valeur |
|---|---|
| Serveur | `pve.home.arpa` – `192.168.1.200` |
| Interface web | `https://192.168.1.200:8006` |
| Version | Proxmox VE 9.3.1 (Debian 13 Trixie) |
| Fichiers des dépôts | `/etc/apt/sources.list.d/*.sources` |

## Prérequis
- Proxmox installé et accessible : [[Installer Proxmox VE sur le serveur homelab]].
- Accès Internet depuis le serveur.

## Étapes

### 1. Désactiver les dépôts enterprise
1. **pve → Updates → Repositories**.
2. Sélectionner la ligne `https://enterprise.proxmox.com/debian/ceph-...` (fichier `ceph.sources`) → **Disable**.
3. Sélectionner la ligne `https://enterprise.proxmox.com/debian/pve` (fichier `pve-enterprise.sources`) → **Disable**.

### 2. Ajouter le dépôt no-subscription
1. **Add** → **OK** sur l'avertissement d'abonnement.
2. Choisir **No-Subscription** → **Add**.
3. Le statut affiche **« You get updates for Proxmox VE »** (l'avertissement jaune *not recommended for production* est normal pour un homelab).

> [!warning] Dépôts Debian
> Ne pas désactiver `deb.debian.org` ni `security.debian.org` : ce sont les mises à jour du système Debian sous-jacent, dont les correctifs de sécurité.

### 3. Mettre à jour
1. **pve → Updates → Refresh** → attendre *TASK OK*, fermer.
2. **Upgrade** → la console s'ouvre → `Y` puis Entrée si demandé.
3. Si un nouveau noyau (*proxmox-kernel*) a été installé : **Reboot**.

Équivalent en ligne de commande (**pve → Shell**) :
```bash
apt update
apt full-upgrade
reboot
```

## Vérification
```bash
apt update                              # aucune erreur 401 Unauthorized
grep -r "Enabled\|URIs" /etc/apt/sources.list.d/   # enterprise : Enabled: no
pveversion -v | head -3                 # versions installées
uname -r                                # noyau actif après redémarrage
```

## Captures de validation

> [!success] Preuves que la procédure a fonctionné

![[pve-depots-01-no-subscription.png]]
*Dépôts payants désactivés, dépôt `pve-no-subscription` activé.*

![[pve-depots-02-mise-a-jour.png]]
*Mise à jour complète du système en cours (nouveau noyau, paquets Proxmox).*

## Dépannage
| Symptôme | Cause probable | Solution |
|---|---|---|
| Tâche *Update package database* en erreur (`401 Unauthorized`) | Dépôt enterprise actif sans abonnement | Étape 1 |
| *Refresh* ne trouve rien à installer | Dépôt no-subscription non ajouté | Étape 2 |
| Erreur de résolution de nom pendant `apt update` | DNS ou passerelle incorrects | Vérifier `/etc/resolv.conf` et la passerelle dans **System → Network** |

## Définitions
- **Dépôt (repository)** : serveur d'où le système télécharge ses paquets et mises à jour.
- **APT** : gestionnaire de paquets de Debian (`apt update` met à jour la liste, `apt full-upgrade` installe les mises à jour).
- **Dépôt enterprise** : dépôt réservé aux abonnés, mises à jour plus testées.
- **Dépôt no-subscription** : dépôt gratuit, adapté aux tests et homelabs.
- **Noyau (kernel)** : cœur du système Linux ; une mise à jour du noyau impose un redémarrage.
- **MCS (maintien en conditions de sécurité)** : appliquer régulièrement les correctifs pour réduire les vulnérabilités.

## Voir aussi
- [[Installer Proxmox VE sur le serveur homelab]]
- [[Activer la double authentification TOTP sur Proxmox]]
