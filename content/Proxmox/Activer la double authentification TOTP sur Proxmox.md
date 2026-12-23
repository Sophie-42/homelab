---
type: procédure
domaine: Sécurité
os: Proxmox VE 9.3
tags: [procédure, homelab, proxmox, 2fa, totp, durcissement]
source: discussion Claude (réalisé le 29/11/2026)
statut: validée
créé: 2026-11-29
---

# Activer la double authentification TOTP sur Proxmox

> [!info] Objectif
> Exiger, en plus du mot de passe, un code à usage unique généré par le smartphone pour se connecter à l'interface web de Proxmox, pour `root@pam` comme pour un utilisateur non root (`sophie@pve`).

## Contexte du lab
| Élément | Valeur |
|---|---|
| Serveur | `pve.home.arpa` – `https://192.168.1.200:8006` |
| Comptes protégés | `root@pam` · `sophie@pve` |
| Application TOTP | sur le smartphone (Pixel) |

## Prérequis
- Une application d'authentification installée : Proton Authenticator, Aegis ou Google Authenticator.
- Être connecté avec un compte administrateur.
- Pour un utilisateur non root : le compte doit déjà exister ([[Créer un compte administrateur Proxmox non root]]).

## Étapes

### 1. Ajouter un facteur TOTP
1. **Datacenter → Permissions → Two Factor → Add → TOTP**.
2. **User** : le compte à protéger (`root@pam` ou `sophie@pve`).
3. **Description** : l'appareil, ex. `Pixel`.
4. Scanner le **QR code** avec l'application.
5. Saisir le code à 6 chiffres affiché par l'application dans **Verify Code** → **Add**.

Répéter l'étape pour chaque compte.

### 2. Générer les codes de secours
1. **Two Factor → Add → Recovery Keys**, pour le même utilisateur.
2. Enregistrer les codes dans le gestionnaire de mots de passe, ou les imprimer et les ranger en lieu sûr.

> [!warning] Codes de secours
> Sans codes de secours, la perte du téléphone bloque l'accès web au compte. Ne jamais stocker ces codes sur le serveur lui-même ni dans ce wiki.

### 3. Tester
1. **Compte → Logout** (en haut à droite).
2. Se reconnecter : après le mot de passe, Proxmox demande le code TOTP.

## Vérification
- **Datacenter → Permissions → Two Factor** liste un facteur TOTP et des Recovery Keys pour chaque compte.
- La connexion sans code est refusée.

## Dépannage
| Symptôme | Cause probable | Solution |
|---|---|---|
| Code refusé alors qu'il est juste | Heure du serveur ou du téléphone décalée | Vérifier l'heure du serveur (`timedatectl`) et l'heure automatique du téléphone |
| Téléphone perdu | Facteur TOTP inaccessible | Se connecter avec un code de secours, puis supprimer l'ancien facteur et en recréer un |
| Plus aucun accès web | TOTP et codes de secours perdus | Se connecter sur la **console physique** du serveur avec `root`, puis supprimer le facteur (avec l'aide de la doc officielle) |

## Définitions
- **2FA (authentification à deux facteurs)** : deux preuves d'identité de nature différente (ce que je sais : mot de passe ; ce que j'ai : téléphone).
- **TOTP (Time-based One-Time Password)** : code à usage unique calculé à partir d'un secret partagé et de l'heure, renouvelé toutes les 30 s.
- **Recovery Keys** : codes de secours à usage unique pour se connecter sans le téléphone.
- **Realm** : source d'authentification (`pam` = comptes Linux, `pve` = comptes propres à Proxmox).

## Voir aussi
- [[Créer un compte administrateur Proxmox non root]]
- [[Installer Proxmox VE sur le serveur homelab]]
