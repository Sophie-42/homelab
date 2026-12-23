---
type: procédure
domaine: Sécurité
os: Proxmox VE 9.3
tags: [procédure, homelab, proxmox, utilisateurs, permissions, moindre-privilège]
source: discussion Claude (réalisé le 29/11/2026)
statut: validée
créé: 2026-11-29
---

# Créer un compte administrateur Proxmox non root

> [!info] Objectif
> Créer un compte nominatif d'administration (`sophie@pve`) protégé par la 2FA, pour ne plus utiliser `root` au quotidien.

## Contexte du lab
| Élément | Valeur |
|---|---|
| Serveur | `pve.home.arpa` – `https://192.168.1.200:8006` |
| Nouveau compte | `sophie@pve` |
| Realm | Proxmox VE authentication server (`pve`) |
| Rôle | Administrator sur `/` (propagé) |

## Prérequis
- Être connecté en `root@pam`.
- Application TOTP sur le smartphone.

## Étapes

### 1. Créer l'utilisateur
1. **Datacenter → Permissions → Users → Add**.
2. **User name** : `sophie`.
3. **Realm** : **Proxmox VE authentication server**.
4. **Password** : `<MOT_DE_PASSE>` (solide, dans le gestionnaire de mots de passe) → **Add**.

### 2. Donner les droits d'administratrice
1. **Datacenter → Permissions → Add → User Permission**.
2. **Path** : `/`.
3. **User** : `sophie@pve`.
4. **Role** : **Administrator**.
5. **Propagate** : coché → **Add**.

### 3. Activer la 2FA sur ce compte
Suivre [[Activer la double authentification TOTP sur Proxmox]] avec **User** `sophie@pve` (TOTP + Recovery Keys).

### 4. Tester
1. Se déconnecter de `root@pam`.
2. Se connecter avec `sophie`, realm **Proxmox VE authentication server**, puis le code TOTP.
3. Le nom affiché en haut à droite est `sophie@pve`.

> [!warning] Usage de root
> `root@pam` reste protégé par la 2FA mais n'est utilisé qu'en cas d'urgence. Le rôle *Administrator* donne tous les droits : pour d'autres personnes ou services, créer des comptes avec un rôle limité (ex. *PVEVMUser*, *PVEAuditor*).

## Vérification
- **Permissions → Users** : `sophie@pve` est listé et activé.
- **Permissions** : ligne `/` · `sophie@pve` · Administrator · Propagate `true`.
- **Two Factor** : TOTP et Recovery Keys présents pour `sophie@pve`.

## Captures de validation

> [!success] Preuves que la procédure a fonctionné

![[pve-admin-01-permission.png]]
*Permission `Administrator` accordée à `sophie@pve` sur `/`, avec propagation.*

![[pve-admin-02-connexion.png]]
*Connexion réussie avec le compte nominatif `sophie@pve`.*

## Dépannage
| Symptôme | Cause probable | Solution |
|---|---|---|
| Échec de connexion avec `sophie` (401) | Mauvais realm sélectionné (journal : `user=sophie@pam ... no such user`) | Choisir **Proxmox VE authentication server**, ou saisir `sophie@pve` comme nom d'utilisateur. Diagnostic : `journalctl -u pvedaemon --since "15 min ago" \| grep -i "authentication failure"` |
| `ssh sophie@...` refusé | `sophie@pve` n'est pas un compte Linux | Utiliser `root` en SSH, avec la clé |
| Connexion OK mais menus vides ou grisés | Permission absente ou non propagée | Vérifier l'étape 2 (Path `/`, Propagate coché) |
| `sophie` introuvable dans la liste des utilisateurs TOTP | Utilisateur pas encore créé | Faire l'étape 1 d'abord |

## Définitions
- **Compte nominatif** : compte attribué à une personne identifiée, ce qui permet la traçabilité des actions dans les journaux.
- **Moindre privilège** : n'accorder que les droits nécessaires ; le compte `root` est réservé aux urgences.
- **Realm `pve`** : comptes propres à Proxmox, distincts des comptes Linux du serveur (realm `pam`).
- **Rôle** : ensemble de privilèges (ex. *Administrator*, *PVEAuditor*).
- **Propagate** : les droits donnés sur un chemin s'appliquent aussi à tout ce qui est en dessous.

## Voir aussi
- [[Activer la double authentification TOTP sur Proxmox]]
- [[Installer Proxmox VE sur le serveur homelab]]
