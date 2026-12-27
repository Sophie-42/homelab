---
type: procédure
domaine: Sécurité
os: OPNsense 26.7
tags: [procédure, homelab, opnsense, 2fa, totp, durcissement]
source: discussion Claude (01/12/2026)
statut: validée
créé: 2026-12-01
---

# Activer la double authentification TOTP sur OPNsense

> [!info] Objectif
> Exiger un code TOTP en plus du mot de passe pour se connecter à l'interface web d'OPNsense.

## Contexte du lab
| Élément | Valeur |
|---|---|
| Pare-feu | `opnsense.home.arpa` – LAN `10.10.10.1` |
| Accès à l'interface | tunnel SSH via Proxmox → `https://localhost:8443` |
| Compte protégé | `root` |
| Serveur d'authentification | `TOTP local` (Local + Timebased One Time Password) |

## Prérequis
- Accès à l'interface web d'OPNsense : [[Installer OPNsense en VM sur Proxmox]].
- Application d'authentification sur le smartphone (Proton Authenticator, Aegis, Google Authenticator).
- Coffre KeePassXC hors lab.

## Étapes

### 1. Créer le serveur d'authentification TOTP
**Système → Accès → Serveurs → + Ajouter** :
- **Nom descriptif** : `TOTP local`
- **Type** : **Local + Timebased One Time Password**
- le reste par défaut → **Enregistrer**

### 2. Générer la graine OTP du compte root
1. **Système → Accès → Utilisateurs → root** (modifier).
2. **Graine OTP** → **montrer** → générer une nouvelle graine.
3. Scanner le QR code avec l'application (entrée « OPNsense – root »).
4. Laisser le champ **Mot de passe** vide (le mot de passe actuel est conservé).
5. **Enregistrer**.
6. Ranger la graine dans KeePassXC (entrée OPNsense – root), comme secours en cas de perte du téléphone.

### 3. Tester avant d'activer
**Système → Accès → Testeur** :
- **Serveur d'authentification** : `TOTP local`
- **Nom d'utilisateur** : `root`
- **Mot de passe** : code TOTP **suivi** du mot de passe, sans espace (voir ci-dessous) → **Tester**

Résultat attendu : `Utilisateur: root authentification réussie.`

### 4. Activer le TOTP pour l'interface web
**Système → Paramètres → Administration → Authentification** :
- **Serveur** : `TOTP local`
- **Sudo** : `Refuser`
- **Enregistrer**

### 5. Vérifier la connexion
Sans fermer la session en cours, ouvrir une fenêtre de navigation privée et se connecter avec la méthode ci-dessous.

## Saisie du mot de passe avec TOTP
OPNsense n'a qu'un seul champ : on y met **le code puis le mot de passe**, collés.

| Code affiché | Mot de passe | À saisir |
|---|---|---|
| `482913` | `MonMotDePasse` | `482913MonMotDePasse` |

Méthode fiable (le champ masque la saisie) :
1. Dans le Bloc-notes, taper le code à 6 chiffres qui vient d'apparaître.
2. Coller juste derrière le mot de passe depuis KeePassXC.
3. **Ctrl+A**, **Ctrl+C**, puis coller dans le champ **Mot de passe** d'OPNsense.
4. Fermer le Bloc-notes sans enregistrer.

Le code change toutes les 30 secondes : utiliser un code qui vient d'apparaître.

> [!warning] Ne pas s'enfermer dehors
> Activer le TOTP seulement après un test réussi dans le Testeur, et garder une session ouverte pendant la première connexion. En cas de problème, remettre **Serveur : Local Database** depuis la session ouverte.

> [!tip] Saisie du mot de passe
> - Code et mot de passe **collés**, sans espace ni « + » : `456123motdepasse`.
> - Toujours tester d'abord avec **Système → Accès → Testeur** (serveur *TOTP local*) : sans risque de blocage.
> - Un code TOTP n'est accepté **qu'une fois** : ne pas réutiliser celui du testeur. Attendre un **nouveau** code, l'écrire devant le mot de passe dans le Bloc-notes, effacer le champ (le navigateur peut le préremplir), coller et valider aussitôt.
> - Garder un onglet connecté pendant l'activation : il permet de revenir sur *Local Database* en cas de problème.

> [!question] Pourquoi
> OPNsense contrôle tous les réseaux du lab : avec le TOTP, voler le mot de passe ne suffit plus, il faut aussi le téléphone. On retire *Local Database* du serveur d'authentification, sinon le mot de passe seul resterait accepté.

## Vérification
- Testeur avec `TOTP local` : authentification réussie.
- Connexion en navigation privée avec code + mot de passe.
- Une connexion avec le mot de passe seul est refusée.

## Captures de validation

> [!success] Preuves que la procédure a fonctionné

![[opn-totp-01-serveur.png]]
*Serveur d'authentification de l'interface web réglé sur `TOTP local`.*

![[opn-totp-02-testeur.png]]
*Le Testeur valide l'authentification `TOTP local` (code + mot de passe) avant toute bascule.*

## Dépannage
| Symptôme | Cause probable | Solution |
|---|---|---|
| Échec avec le code + mot de passe | Code expiré, ou code d'une autre entrée de l'application | Attendre un nouveau code, vérifier l'entrée « OPNsense – root » |
| Interface injoignable après plusieurs échecs | Adresse source bloquée 1 h par la protection anti-force brute (alias `sshlockout`) | **Pare-feu → Diagnostics → Alias → sshlockout** : supprimer l'adresse |
| Codes toujours refusés | Heure d'OPNsense décalée | Vérifier l'heure du tableau de bord (NTP) |
| Testeur réussi, mais connexion refusée ; le journal **Système → Fichiers journaux → Audit** indique `OPNsense\Auth\Local` | L'interface web utilise encore *Local Database* : elle reçoit « code + mot de passe » alors qu'elle attend le mot de passe seul | **Système → Paramètres → Administration → Authentification** : **Serveur** = `TOTP local` seul (retirer *Local Database*) → **Enregistrer** tout en bas de la page |
| Blocage dès le premier essai, adresse `10.10.20.1` dans `sshlockout` | Les échecs précédents sont comptés ; les connexions à l'interface arrivent par l'adresse d'OPNsense sur SERVERS | **Pare-feu → Diagnostics → Alias → sshlockout** → **Vider**, corriger la cause, puis un seul essai |

> [!question] Pourquoi lire le journal Audit
> Il indique quel mécanisme a vérifié la connexion (`Local` ou `TOTP`) : c'est le moyen le plus rapide de voir si le réglage du serveur d'authentification a bien été enregistré.

## Définitions
- **2FA / MFA** : authentification par deux facteurs (mot de passe + objet possédé).
- **TOTP** : code à usage unique calculé à partir d'une graine et de l'heure, valable 30 s.
- **Graine OTP (seed)** : secret partagé entre OPNsense et l'application, transmis par le QR code.
- **Testeur** : outil d'OPNsense qui vérifie une authentification sans risque de blocage.
- **sshlockout** : liste des adresses bloquées temporairement après des échecs de connexion.

## Voir aussi
- [[Installer OPNsense en VM sur Proxmox]]
- [[Activer la double authentification TOTP sur Proxmox]]
