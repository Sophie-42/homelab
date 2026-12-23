---
type: procédure
domaine: Sécurité
os: HP EliteDesk 705 G5 SFF / Proxmox VE 9.3
tags: [homelab, bios, uefi, secure-boot, durcissement, proxmox]
source: discussion Claude
statut: validée
créé: 2026-12-11
---

# Durcir le BIOS du serveur HP EliteDesk

> [!info] Objectif
> Protéger le serveur au niveau matériel : redémarrage automatique après une coupure de courant, mot de passe administrateur du BIOS, démarrage réseau désactivé et Secure Boot actif.

## Contexte du lab

| Élément | Valeur |
|---|---|
| Serveur | HP EliteDesk 705 G5 SFF — `pve` — `192.168.1.200` |
| Système | Proxmox VE 9.3 (démarrage UEFI) |
| Accès au BIOS | **F10** au logo HP (menu complet : **Échap**) |

## Prérequis

- Écran et clavier branchés sur le serveur
- Mot de passe BIOS généré dans KeePassXC (entrée « BIOS HP EliteDesk »), **sans caractères spéciaux** (clavier QWERTY dans le BIOS)

## Étapes

### 1. Arrêter proprement
Proxmox → **pve → Shutdown** (les VM et conteneurs s'arrêtent d'abord).

> [!tip]
> Depuis le menu GRUB, l'entrée **UEFI Firmware Settings** ouvre directement le BIOS.

### 2. Redémarrage après coupure
**Advanced → Boot Options** :
- **After Power Loss** : **Power On**
- **Network (PXE) Boot** : décoché (démarrage par le réseau inutile, surface d'attaque en moins)

### 3. Mot de passe administrateur
**Security → Create BIOS Administrator Password** → saisir deux fois `<MOT_DE_PASSE_BIOS>`.

### 4. Secure Boot
**Advanced → Secure Boot Configuration** :
- **Configure Legacy Support and Secure Boot** : **Legacy Support Disable and Secure Boot Enable**
- **Enable MS UEFI CA key** : **laisser coché** (Proxmox démarre via *shim*, signé par cette autorité Microsoft)

### 5. Enregistrer
**F10** → **Save Changes** → **Yes**. Si un code à 4 chiffres s'affiche au redémarrage, le taper pour confirmer le changement de Secure Boot.

## Vérification

Dans le shell de `pve` :

```bash
mokutil --sb-state   # SecureBoot enabled
qm list              # VM 100 OPNsense : running
pct list             # CT 110 pihole : running
```

Test de coupure : débrancher l'alimentation 10 secondes puis rebrancher → le serveur démarre seul, OPNsense puis Pi-hole se lancent automatiquement.

## Captures de validation

> [!success] Preuves que la procédure a fonctionné

![[bios-01-boot-options.jpg]]
*Démarrage réseau (PXE) désactivé et redémarrage automatique après coupure (`After Power Loss = Power On`).*

![[bios-02-secure-boot.jpg]]
*Secure Boot activé (Legacy désactivé), avec la clé Microsoft UEFI CA conservée.*

![[bios-03-mokutil.jpg]]
*Vérification depuis Proxmox : `mokutil --sb-state` affiche `SecureBoot enabled`.*

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| Serveur éteint après une coupure | After Power Loss sur Power Off | Advanced → Boot Options → **Power On** |
| « Save Changes? » ne sauvegarde pas | Sélection restée sur Cancel | Flèche haut jusqu'à **Yes** |
| Proxmox ne démarre plus après Secure Boot | Clé MS UEFI CA décochée ou démarrage non UEFI | Recocher la clé, ou remettre Secure Boot sur Disable |
| Mot de passe BIOS refusé | Clavier QWERTY | Mot de passe sans caractères spéciaux |

> [!warning] Bonnes pratiques
> - Ne jamais choisir **Update System and Supported Device Firmware** par erreur dans le menu Échap.
> - Mot de passe BIOS uniquement dans KeePassXC (coffre hors ligne).
> - Un onduleur reste recommandé : le redémarrage automatique n'évite pas les arrêts brutaux.

## Définitions

- **BIOS / UEFI** : micrologiciel qui initialise le matériel et lance le système ; l'UEFI est son successeur moderne.
- **Secure Boot** : n'autorise au démarrage que des programmes signés, contre les logiciels malveillants de démarrage (*bootkits*).
- **shim** : petit chargeur signé par Microsoft qui permet à Linux de démarrer avec Secure Boot.
- **Legacy Support** : ancien mode de démarrage (BIOS classique), incompatible avec Secure Boot.
- **PXE** : démarrage d'un système par le réseau.
- **mokutil** : outil Linux qui affiche et gère l'état du Secure Boot.

## Voir aussi

- [[Installer Proxmox VE sur le serveur homelab]]
- [[Démarrer OPNsense automatiquement après une coupure de courant]]
