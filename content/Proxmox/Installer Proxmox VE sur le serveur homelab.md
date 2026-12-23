---
type: procédure
domaine: Virtualisation
os: Proxmox VE 9.3 (Debian 13 Trixie)
tags: [procédure, homelab, proxmox, hyperviseur, installation]
source: discussion Claude (installation réalisée les 28 et 29/11/2026)
statut: validée
créé: 2026-11-29
---

# Installer Proxmox VE sur le serveur homelab

> [!info] Objectif
> Installer l'hyperviseur Proxmox VE sur le HP EliteDesk 705 G5 SFF et y accéder depuis le PC portable.

## Contexte du lab
| Élément | Valeur |
|---|---|
| Serveur | HP EliteDesk 705 G5 SFF – Ryzen 5 3400G, 32 Go RAM |
| Disque système | SSD NVMe KIOXIA 512 Go (`/dev/nvme0n1`), système de fichiers ext4 |
| Carte réseau | `nic0` – Realtek (pilote r8169) |
| Nom (FQDN) | `pve.home.arpa` |
| Adresse IP | `192.168.1.200/24` (fixe) |
| Passerelle / DNS | `192.168.1.1` (Livebox) |
| Interface web | `https://192.168.1.200:8006` |
| Version | Proxmox VE 9.3.1 |
| Comptes | `root@pam` (urgence) · `sophie@pve` (usage quotidien) |

## Prérequis
- Clé USB (USB-C ou USB-A) dont le contenu peut être effacé.
- ISO **Proxmox VE 9.x** téléchargée sur proxmox.com (pas l'ISO *Backup Server*), empreinte vérifiée : Vérifier l'empreinte SHA256 d'une image ISO.
- **Rufus** (version portable) sur le PC portable.
- Écran, clavier filaire et câble Ethernet relié à la box, pour l'installation uniquement.

## Étapes

### 1. Préparer la clé USB avec Rufus
1. Lancer Rufus, choisir la clé dans **Périphérique** (vérifier la taille affichée).
2. **Type de démarrage** → **SÉLECTION** → ISO `proxmox-ve_9.x.iso`.
3. **DÉMARRER** → choisir **« Écrire en mode Image DD »** (seul mode valable pour l'ISO Proxmox) → confirmer l'effacement.
4. Attendre la barre verte **PRÊT**. Windows ne sait plus lire la clé ensuite : c'est normal, **ne pas la formater**.

### 2. Vérifier le BIOS du HP (touche F10)
1. Allumer en appuyant plusieurs fois par seconde sur **Échap** → menu de démarrage → **F10** (BIOS Setup).
2. **Main → System Information** : vérifier la quantité de RAM (*Memory Size*).
3. **Advanced → System Options** : **SVM CPU Virtualization** coché (virtualisation AMD).
4. **Advanced → Boot Options** : **USB Storage Boot** coché, **Fast Boot** décoché.
5. **Main → Save Changes and Exit**.

> [!warning] AMD DASH
> AMD DASH est une fonction d'administration à distance au niveau matériel. Si elle n'est pas utilisée, la désactiver : c'est une surface d'attaque en moins.

### 3. Démarrer sur la clé
1. Brancher la clé **avant** d'allumer.
2. **Échap** → **F9** → choisir la ligne **UEFI – [nom de la clé]** (ici *JetFlash Mass Storage Device*), jamais une ligne *Legacy*.
3. Menu Proxmox : **Install Proxmox VE (Graphical)**.

### 4. Installer Proxmox VE
1. **EULA** : *I agree*.
2. **Target Harddisk** : `/dev/nvme0n1` (KIOXIA 512 Go), options par défaut (**ext4**).
3. **Location and Time Zone** : France · Europe/Paris · French.
4. **Password and Email** : mot de passe `root` solide (`<MOT_DE_PASSE_ROOT>`, conservé dans le gestionnaire de mots de passe) et adresse e-mail pour les alertes.
5. **Management Network Configuration** :
   - Interface : `nic0`
   - Hostname (FQDN) : `pve.home.arpa`
   - IP : `192.168.1.200/24`
   - Gateway : `192.168.1.1`
   - DNS : `192.168.1.1`
6. **Summary** : vérifier, laisser *Automatically reboot* coché → **Install**.
7. **Retirer la clé USB** au redémarrage.

> [!warning] IP fixe et DHCP de la box
> L'adresse est fixée sur le serveur, mais la Livebox distribue aussi des adresses (DHCP). Pour éviter un conflit, vérifier que `192.168.1.200` est **hors de la plage DHCP** de la box, ou créer une **réservation (bail statique)** pour l'adresse MAC de `nic0`.

### 5. Se connecter à l'interface web
1. Depuis le PC portable (même réseau) : `https://192.168.1.200:8006`.
2. Avertissement du navigateur : **Paramètres avancés → Continuer** (certificat auto-signé).
3. Utilisateur `root`, realm **Linux PAM standard authentication**.
4. Fenêtre *No valid subscription* : **OK** (normal sans abonnement).

### 6. Suite : mise à jour et sécurisation
Une fois Proxmox installé, enchaîner dans cet ordre :
1. [[Configurer les dépôts gratuits et mettre à jour Proxmox]]
2. [[Activer la double authentification TOTP sur Proxmox]]
3. [[Créer un compte administrateur Proxmox non root]]
4. [[Sécuriser l'accès SSH à Proxmox par clé]]
5. [[Activer le pare-feu Proxmox sans perdre l'accès]]
6. [[Accéder à Proxmox à distance avec Tailscale]]

### 7. Éteindre proprement
- **pve → Shutdown** (bouton en haut, à côté de *Reboot*) → **Yes**. Attendre l'extinction du voyant avant de débrancher.
- Ne pas utiliser *Bulk Actions → Bulk Shutdown* : il n'arrête que les VM et conteneurs.

## Vérification
- `https://192.168.1.200:8006` affiche la page de connexion depuis le PC portable.
- Dans **pve → Shell** :
```bash
pveversion      # version de Proxmox
ip -br a        # adresse IP de vmbr0
cat /etc/hosts  # association pve.home.arpa ↔ IP
```

## Captures de validation

> [!success] Preuves que la procédure a fonctionné

![[pve-install-01-empreinte-iso.png]]
*L'empreinte SHA-256 de l'ISO calculée avec `Get-FileHash` correspond à celle publiée par Proxmox : le fichier est intact.*

![[pve-install-02-reseau.jpg]]
*Configuration réseau de l'installateur : nom `pve.home.arpa`, IP fixe, passerelle et DNS.*

![[pve-install-03-premiere-connexion.jpg]]
*Première connexion à l'interface web de Proxmox sur le port 8006.*

## Dépannage
| Symptôme | Cause probable | Solution |
|---|---|---|
| Impossible d'entrer dans le BIOS | Démarrage trop rapide, clavier détecté trop tard | Éteindre (appui long), rallumer en appuyant sur **Échap** en continu, clavier filaire sur un port arrière |
| Bloqué sur la configuration initiale de Windows | Windows préinstallé demande un compte Microsoft | Inutile de le terminer : éteindre et passer par **Échap → F9 / F10** |
| `shutdown /r /fw /t 0` → erreur 203 | Redémarrage direct vers le firmware non pris en charge sur cette machine | Utiliser les touches **Échap → F10** |
| La clé USB n'apparaît pas dans le menu F9 | Clé branchée après l'allumage, Fast Boot actif, clé mal écrite | Brancher avant l'allumage, décocher **Fast Boot**, refaire la clé en mode **DD** |
| Écran noir sur le serveur après l'installation | Affichage console avec la carte graphique intégrée Ryzen | Sans gravité : tester `https://192.168.1.200:8006` depuis le PC |
| Tâche *Update package database* en erreur | Dépôt *enterprise* actif sans abonnement | [[Configurer les dépôts gratuits et mettre à jour Proxmox]] |
| « Non sécurisé » dans le navigateur | Certificat auto-signé | Connexion chiffrée quand même ; à remplacer par un certificat signé par une CA interne |

## Définitions
- **Hyperviseur** : logiciel qui fait tourner plusieurs machines virtuelles sur une machine physique.
- **ISO** : image d'un disque d'installation, en un seul fichier.
- **Clé bootable / mode DD** : clé sur laquelle un ordinateur peut démarrer ; le mode DD copie l'image octet par octet.
- **BIOS / UEFI** : micrologiciel de la carte mère qui démarre la machine ; UEFI est sa version moderne (*Legacy* = ancien mode).
- **SVM / AMD-V** : virtualisation matérielle des processeurs AMD, indispensable pour les VM.
- **ext4** : système de fichiers standard de Linux.
- **FQDN** : nom complet d'une machine (nom + domaine), ex. `pve.home.arpa`.
- **home.arpa** : domaine réservé aux réseaux domestiques (RFC 8375), jamais attribué sur Internet.
- **CIDR (/24)** : notation de la taille du réseau ; `/24` = adresses `192.168.1.1` à `192.168.1.254`.
- **Passerelle** : routeur par lequel passe le trafic vers les autres réseaux (ici la box).
- **Certificat auto-signé** : certificat signé par le serveur lui-même, non reconnu par les navigateurs.

## Voir aussi
- [[Configurer les dépôts gratuits et mettre à jour Proxmox]]
- [[Activer la double authentification TOTP sur Proxmox]]
- [[Créer un compte administrateur Proxmox non root]]
- [[Sécuriser l'accès SSH à Proxmox par clé]]
- [[Activer le pare-feu Proxmox sans perdre l'accès]]
- [[Accéder à Proxmox à distance avec Tailscale]]
- [[Installer Pi-hole dans un LXC Proxmox]]
