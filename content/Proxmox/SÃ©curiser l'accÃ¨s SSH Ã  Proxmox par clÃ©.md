---
type: procédure
domaine: Sécurité
os: Windows 11 (poste) / Proxmox VE 9.3 (Debian 13)
tags: [procédure, homelab, proxmox, ssh, ed25519, durcissement]
source: discussion Claude (réalisé le 30/11/2026)
statut: validée
créé: 2026-11-30
---

# Sécuriser l'accès SSH à Proxmox par clé

> [!info] Objectif
> Se connecter en SSH au serveur Proxmox avec une paire de clés ed25519, puis interdire toute connexion SSH par mot de passe.

## Contexte du lab
| Élément                | Valeur                                                               |
| ---------------------- | -------------------------------------------------------------------- |
| Poste d'administration | PC portable Windows 11                                               |
| Clé privée             | `C:\Users\sophi\.ssh\id_ed25519` (protégée par une passphrase)       |
| Clé publique           | `C:\Users\sophi\.ssh\id_ed25519.pub` (commentaire `sophie@portable`) |
| Serveur                | `pve.home.arpa` – `192.168.1.200`, compte `root`                     |
| Clés autorisées        | `/root/.ssh/authorized_keys`                                         |
| Réglages SSH ajoutés   | `/etc/ssh/sshd_config.d/10-durcissement.conf`                        |

## Prérequis
- Proxmox installé : [[Installer Proxmox VE sur le serveur homelab]].
- Client OpenSSH présent sur Windows (inclus dans Windows 11).
- Coffre KeePassXC hors lab pour la passphrase.

## Étapes

### 1. Générer la paire de clés sur le portable
```powershell
ssh-keygen -t ed25519 -C "sophie@portable"
```
1. Emplacement : **Entrée** (valeur par défaut).
2. Passphrase : en saisir une (rien ne s'affiche), la confirmer.
3. Ranger la passphrase dans KeePassXC (entrée *SSH – clé portable*) ; en option, joindre le fichier `id_ed25519` à l'entrée (onglet **Avancé → Pièces jointes**) comme sauvegarde.

L'empreinte affichée (`SHA256:...`) identifie la clé ; ce n'est pas un secret. Pour la réafficher :
```powershell
ssh-keygen -lf $env:USERPROFILE\.ssh\id_ed25519.pub
```

> [!warning] Clé privée
> Le fichier `id_ed25519` (sans `.pub`) ne se partage jamais et ne se copie jamais sur un serveur. Seul le `.pub` est déposé.

### 2. Afficher la clé publique
Dans l'invite de commandes (`cmd`) :
```bat
type %USERPROFILE%\.ssh\id_ed25519.pub
```
Copier toute la ligne, de `ssh-ed25519` à `sophie@portable`.

### 3. Déposer la clé publique sur Proxmox
1. Interface web : **pve → Shell**.
2. Ouvrir le fichier des clés autorisées :
```bash
nano /root/.ssh/authorized_keys
```
3. Coller la clé sur une **nouvelle ligne à la fin** du fichier (ne rien effacer).
4. **Ctrl+O**, **Entrée**, **Ctrl+X**.

Sur Proxmox, `/root/.ssh/authorized_keys` est un lien vers `/etc/pve/priv/authorized_keys` : c'est normal.

### 4. Première connexion et vérification de l'empreinte du serveur
1. Afficher l'empreinte du serveur dans **pve → Shell** :
```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```
2. Depuis le portable :
```bat
ssh root@192.168.1.200
```
3. Comparer l'empreinte proposée avec celle du serveur ; si identique : `yes`.
4. La **passphrase de la clé** est demandée (et non le mot de passe root) → invite `root@pve:~#`. `exit` pour sortir.

### 5. Interdire la connexion par mot de passe
> [!warning] Ne pas s'enfermer dehors
> Garder une session SSH ouverte pendant la modification et tester dans une seconde fenêtre. Secours : **pve → Shell** dans l'interface web, ou écran et clavier sur le serveur.

1. Créer un fichier de réglages dédié (le fichier principal `sshd_config` n'est pas modifié, les mises à jour ne l'écraseront pas) :
```bash
nano /etc/ssh/sshd_config.d/10-durcissement.conf
```
2. Contenu :
```
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin prohibit-password
```
3. Tester la syntaxe puis appliquer sans couper les sessions :
```bash
sshd -t
systemctl reload ssh
```

## Vérification
Depuis le portable, dans une nouvelle fenêtre :
```bat
ssh -o PubkeyAuthentication=no root@192.168.1.200
```
→ `Permission denied (publickey).` : le mot de passe est refusé.
```bat
ssh root@192.168.1.200
```
→ demande de passphrase puis connexion : la clé fonctionne.

Sur le serveur, réglages effectifs :
```bash
sshd -T | grep -Ei "passwordauthentication|kbdinteractive|permitrootlogin"
```

## Captures de validation

> [!success] Preuves que la procédure a fonctionné

![[pve-ssh-01-ssh-keygen.png]]
*Génération de la paire de clés `ed25519` sur le PC.*

![[pve-ssh-02-cle-obligatoire.png]]
*Preuve : sans clé, la connexion est refusée (`Permission denied (publickey)`) ; avec la clé, seule sa passphrase est demandée.*

## Dépannage
| Symptôme | Cause probable | Solution |
|---|---|---|
| `La syntaxe du nom de fichier... est incorrecte` | Commande PowerShell (`$env:USERPROFILE`) lancée dans `cmd` | Utiliser `%USERPROFILE%` dans `cmd`, ou ouvrir PowerShell |
| Le mot de passe root est demandé au lieu de la passphrase | Clé publique absente ou mal collée (coupée sur plusieurs lignes) | Vérifier `/root/.ssh/authorized_keys` : une clé = une seule ligne |
| `sshd -t` affiche une erreur | Faute de frappe dans le fichier de réglages | Corriger la ligne indiquée, relancer `sshd -t` avant `reload` |
| `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED` | Serveur réinstallé, ou tentative d'usurpation | Vérifier l'empreinte du serveur ; si légitime : `ssh-keygen -R 192.168.1.200` |
| Plus d'accès SSH du tout | Clé perdue ou erreur de configuration | Corriger via **pve → Shell** ou la console physique |

## Définitions
- **SSH (Secure Shell)** : protocole d'administration à distance chiffré (port 22).
- **Paire de clés** : clé privée (secrète, reste sur le poste) et clé publique (déposée sur les serveurs).
- **ed25519** : algorithme de clé moderne, court et robuste.
- **Passphrase** : phrase qui chiffre la clé privée sur le disque ; protège la clé en cas de vol du poste.
- **authorized_keys** : liste des clés publiques autorisées à se connecter à un compte.
- **Empreinte d'hôte** : identifiant de la clé du serveur, vérifié à la première connexion contre l'usurpation (attaque de l'homme du milieu).
- **sshd** : service serveur SSH ; `sshd_config.d` contient des fichiers de réglages complémentaires.
- **prohibit-password** : root peut se connecter, uniquement par clé.

## Voir aussi
- [[Activer le pare-feu Proxmox sans perdre l'accès]]
- [[Installer Proxmox VE sur le serveur homelab]]
- [[Activer la double authentification TOTP sur Proxmox]]
