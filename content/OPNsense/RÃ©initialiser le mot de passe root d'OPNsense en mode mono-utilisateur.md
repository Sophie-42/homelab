---
type: procédure
domaine: Réseau
os: OPNsense 26.7 (FreeBSD, ZFS) en VM sur Proxmox VE 9.3
tags: [homelab, opnsense, récupération, mot-de-passe, single-user, proxmox, console, break-glass]
source: récupération réalisée le 20/12/2026 dans le lab
statut: validée
créé: 2026-12-23
---

# Réinitialiser le mot de passe root d'OPNsense en mode mono-utilisateur

> [!info] Objectif
> Reprendre la main sur OPNsense quand l'accès administrateur est impossible (mot de passe ou second facteur refusés), en démarrant la VM en **mode mono-utilisateur** depuis la console Proxmox, puis en réinitialisant le mot de passe `root`.

> [!abstract] Résultat obtenu
> - Mot de passe `root` réinitialisé, connexion à l'interface web rétablie.
> - Authentification de l'interface remise sur **Local Database** (le second facteur est à réactiver ensuite).
> - Accès « de secours » à Proxmox documenté pour le cas où OPNsense est arrêté.

> [!warning] Ce que cette procédure démontre
> Quiconque accède à la **console de l'hyperviseur** (ou au clavier d'un pare-feu physique) peut prendre le contrôle d'OPNsense sans connaître son mot de passe. La sécurité du pare-feu repose donc aussi sur celle de Proxmox : compte non root, 2FA, accès limité au réseau MGMT, BIOS protégé.

---

## Contexte du lab

| Élément | Valeur |
|---|---|
| Hyperviseur | Proxmox VE `pve.home.arpa` — `10.10.10.2` (vmbr1), aucune IPv4 sur vmbr0 (WAN) |
| Pare-feu | VM 100 OPNsense — `10.10.10.1` (MGMT) |
| Box | Freebox `192.168.1.254` |
| Secrets | KeePassXC (coffre sur deux clés USB) |

## Prérequis
- Accès **physique** au serveur HP (écran + clavier) **ou** accès au shell de pve.
- KeePassXC ouvert : générer et enregistrer le **nouveau mot de passe root avant** de le saisir.

## Étapes

### 1. Accès de secours à Proxmox si OPNsense est arrêté
Proxmox n'est joignable que par le réseau MGMT, qui passe par OPNsense. OPNsense arrêté = plus d'interface web Proxmox. On ouvre un accès temporaire depuis la **console physique** du serveur.

🖥️ Console physique du HP (si l'écran reste noir, appuyer sur **Entrée** pour le réveiller), connecté en root :
```bash
ip addr add 192.168.1.200/24 dev vmbr0
pve-firewall stop
```
- `ip addr add` : donne temporairement à pve une adresse sur le réseau de la box ; le PC (côté Freebox) peut alors joindre `https://192.168.1.200:8006`.
- `pve-firewall stop` : le pare-feu Proxmox n'autorise l'interface que depuis MGMT ; on le coupe le temps de la récupération.

> [!warning] Accès temporaire
> À annuler dès la fin de la procédure (étape 5) : il contourne le cloisonnement du lab.

### 2. Démarrer OPNsense sur le menu de démarrage
🔧 Shell de pve :
```bash
qm start 100; for i in $(seq 1 40); do qm sendkey 100 spc; sleep 1; done
```
- `qm start 100` démarre la VM ; la boucle envoie la touche **Espace** une fois par seconde pendant 40 s pour **interrompre le compte à rebours** du chargeur de démarrage, trop rapide à attraper à la main dans la console noVNC.
- Ouvrir ensuite la console de la VM 100 dans Proxmox : le menu de démarrage est affiché.

### 3. Démarrer en mode mono-utilisateur
Dans le menu, choisir **2 — Boot Single User**, puis Entrée à l'invite du shell.

**Pourquoi** : le mode mono-utilisateur démarre un shell `root` **sans demander de mot de passe**, avec un minimum de services, et le disque monté en lecture seule.

### 4. Réinitialiser le mot de passe
Dans la console de la VM :
```sh
kbdcontrol -l fr
mount -u /
zfs mount -a
/usr/local/sbin/opnsense-shell password
```
| Commande | Rôle |
|---|---|
| `kbdcontrol -l fr` | Clavier AZERTY (la console démarre en QWERTY) |
| `mount -u /` | Remonte la racine en **lecture-écriture** (sinon impossible d'enregistrer le nouveau mot de passe) |
| `zfs mount -a` | Monte les autres systèmes de fichiers ZFS (dont la configuration) |
| `opnsense-shell password` | Outil officiel d'OPNsense : réinitialise le mot de passe `root` et remet l'authentification de l'interface sur **Local Database** |

Saisir le nouveau mot de passe (copié depuis KeePassXC), confirmer, puis redémarrer :
```sh
reboot
```

### 5. Revenir à la normale
1. Se connecter à `https://opnsense.home.arpa` avec `root` et le nouveau mot de passe.
2. 🖥️ Console physique du HP : annuler l'accès de secours.
```bash
pve-firewall start
ip addr del 192.168.1.200/24 dev vmbr0
```
3. Mettre à jour l'entrée KeePassXC (« OPNsense - local root »), enregistrer, copier le coffre sur les deux clés.
4. Exporter la configuration OPNsense **chiffrée** sur les deux clés du coffre.
5. Réactiver le second facteur : [[Activer la double authentification TOTP sur OPNsense]].

## Vérification
- Connexion à l'interface web OPNsense avec le nouveau mot de passe.
- `https://pve.home.arpa:8006` de nouveau joignable depuis MGMT ; `https://192.168.1.200:8006` ne répond plus (accès de secours fermé).
- 🔧 pve : `pve-firewall status` → `enabled/running`.

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| Le menu de démarrage défile trop vite | Compte à rebours de quelques secondes | Boucle `qm sendkey 100 spc` (étape 2) |
| Caractères faux dans la console | Clavier QWERTY | `kbdcontrol -l fr` |
| `read-only file system` | Racine montée en lecture seule | `mount -u /` |
| Plus d'accès à Proxmox | OPNsense arrêté (MGMT coupé) | Accès de secours depuis la console physique (étape 1) |
| Écran du serveur noir | Mise en veille de l'affichage | Appuyer sur Entrée |

## Définitions
- **Mode mono-utilisateur** (*single user*) : démarrage minimal qui ouvre directement un shell root, sans réseau ni services, prévu pour la maintenance et la récupération.
- **Chargeur de démarrage** (*boot loader*) : programme qui affiche le menu et lance le système.
- **ZFS** : système de fichiers utilisé par OPNsense, qui gère plusieurs « datasets » montés séparément.
- **Accès de secours** (*break-glass*) : accès d'urgence, temporaire et tracé, qui contourne les protections habituelles.
- **noVNC** : console graphique de Proxmox dans le navigateur.

## Voir aussi
- [[Installer OPNsense en VM sur Proxmox]]
- [[Activer la double authentification TOTP sur OPNsense]]
- [[Restreindre l'accès à Proxmox au réseau MGMT]]
- [[Activer le pare-feu Proxmox sans perdre l'accès]]
