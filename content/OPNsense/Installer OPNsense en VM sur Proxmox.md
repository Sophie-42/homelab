---
type: procédure
domaine: Réseau
os: OPNsense 26.7 (FreeBSD) sur Proxmox VE 9.3
tags: [procédure, homelab, opnsense, pare-feu, proxmox, vm, tunnel-ssh]
source: discussion Claude (réalisé le 30/11/2026)
statut: validée
créé: 2026-11-30
---

# Installer OPNsense en VM sur Proxmox

> [!info] Objectif
> Installer le pare-feu OPNsense dans une VM Proxmox, avec le WAN sur le réseau de la box et le LAN sur un réseau interne au serveur, puis l'administrer par un tunnel SSH.

## Contexte du lab
| Élément                   | Valeur                                                                                                        |
| ------------------------- | ------------------------------------------------------------------------------------------------------------- |
| VM                        | ID `100` – `OPNSense` – 2 cœurs `host`, 4 Go RAM (ballooning désactivé), disque 20 Go `scsi0` sur `local-lvm` |
| WAN                       | `net0` → `vmbr0` (box) → `vtnet0` – DHCP de la Livebox (`192.168.1.50`)                                       |
| LAN                       | `net1` → `vmbr1` (interne, VLAN aware) → `vtnet1` – `10.10.10.1/24`, DHCP `.100` à `.200`                     |
| Proxmox sur le LAN du lab | `vmbr1` = `10.10.10.2/24` (sans passerelle)                                                                   |
| Interface web             | `https://10.10.10.1` via tunnel SSH → `https://localhost:8443`                                                |
| Nom                       | `opnsense.home.arpa`                                                                                          |
| Version                   | OPNsense 26.7 (amd64), système de fichiers ZFS                                                                |

```
Livebox ── nic0 ── vmbr0 ── net0/vtnet0 [WAN]  OPNsense  [LAN] vtnet1/net1 ── vmbr1 ── lab (VLAN à venir)
```

## Prérequis
- Proxmox installé et durci : [[Installer Proxmox VE sur le serveur homelab]].
- Image **dvd** (`.iso.bz2`) d'OPNsense, empreinte vérifiée : Vérifier l'empreinte SHA256 d'une image ISO. L'image *vga* (`.img`) sert pour une clé USB, pas pour une VM.
- Coffre KeePassXC pour le mot de passe root.
- Être sur le réseau local (pas en 4G : l'ISO pèse environ 2 Go).

## Étapes

### 1. Mettre l'ISO sur Proxmox (téléchargement direct par le serveur)
L'envoi par le navigateur (**local → ISO Images → Upload**) a échoué (`Error '0' occurred while receiving the document`). Méthode fiable, en SSH sur Proxmox :
```bash
cd /var/lib/vz/template/iso
wget https://pkg.opnsense.org/releases/26.7/OPNsense-26.7-dvd-amd64.iso.bz2
sha256sum OPNsense-26.7-dvd-amd64.iso.bz2   # comparer avec l'empreinte officielle
bunzip2 OPNsense-26.7-dvd-amd64.iso.bz2
ls -lh
```
Vérifier qu'aucun reste d'envoi raté n'encombre `/var/tmp` (`ls -lh /var/tmp`).

### 2. Créer le pont interne vmbr1
**pve → System → Network → Create → Linux Bridge** :

| Champ | Valeur |
|---|---|
| Name | `vmbr1` |
| IPv4/CIDR | vide (renseigné à l'étape 8) |
| Gateway | vide |
| Bridge ports | vide (aucune carte physique : réseau interne) |
| VLAN aware | coché |
| Comment | `LAN du lab – VLAN` |

**Create**, puis **Apply Configuration** (sinon le pont reste *Active : No*).

### 3. Créer la VM
**Create VM** :

| Onglet | Réglage |
|---|---|
| General | VM ID `100`, nom `OPNSense`, *Start at boot* coché, ordre de démarrage `1` |
| OS | ISO `OPNsense-26.7-dvd-amd64.iso`, type `Other` |
| System | Qemu Agent coché, le reste par défaut (SeaBIOS, i440fx, VirtIO SCSI single) |
| Disks | **Bus SCSI** (pas IDE), `local-lvm`, 20 Go, Discard + SSD emulation + IO thread |
| CPU | 2 cœurs, type `host` |
| Memory | 4096 Mo, ballooning décoché |
| Network | `vmbr0`, VirtIO, **Firewall décoché** |

Ne pas démarrer. Puis **Hardware → Add → Network Device** : `vmbr1`, VirtIO, **VLAN Tag vide** (trunk), Firewall décoché.

> [!warning] Bus du disque
> Avec le type d'OS *Other*, Proxmox propose un disque **IDE** (lent, émulé). Choisir **SCSI** (paravirtualisé VirtIO).

### 4. Installer OPNsense
1. **Start** → **Console**. Ne rien taper pendant le démarrage (sinon l'importeur de configuration se lance : laisser vide et **Entrée**).
2. Connexion `installer` / `opnsense`.
3. Keymap : **French (accent keys)** → *Continue*.
4. **Install (ZFS)** → **stripe** → cocher `da0` → confirmer l'effacement. Si `zroot is already taken` (réinstallation) : garder `zroot` pour écraser.
5. L'étape *Preparing target system* peut rester plusieurs minutes à 90 % : attendre.
6. Mot de passe root : saisir `opnsense` (deux fois) ; le vrai mot de passe sera défini dans l'interface web (étape 9).
7. **Complete Install** → **Halt now**.
8. Proxmox : **Hardware → CD/DVD → Do not use any media**, **Options → Boot Order** : `scsi0` en premier, puis **Start**.

> [!warning] Clavier de la console noVNC
> La console web de Proxmox transmet mal les caractères spéciaux (AltGr…). Un mot de passe saisi dans la console peut différer de celui qu'on croit taper. Ne définir les mots de passe définitifs que dans l'interface web.

### 5. Corriger l'affectation des interfaces
OPNsense a pris `vtnet0` (réseau de la box) comme LAN en `192.168.1.1`, **comme la Livebox** : conflit d'adresse et risque de DHCP parasite sur le réseau de la maison.
1. Protection immédiate : **Hardware → net0 → Edit → Disconnect** coché.
2. Console : `root` / `opnsense`, option **1** (*Assign interfaces*) : LAGG `n`, VLAN `n`, WAN `vtnet0`, LAN `vtnet1`, optionnelle vide, `y`.

Correspondance : `net0` = `vtnet0` = `vmbr0` (WAN) ; `net1` = `vtnet1` = `vmbr1` (LAN).

### 6. Readresser le LAN
Option **2** (*Set interface IP address*) :

| Question | Réponse |
|---|---|
| Interface | `1` (LAN) |
| IPv4 via DHCP | `n` |
| Adresse | `10.10.10.1` |
| Masque | `24` |
| Passerelle amont | Entrée (aucune) |
| IPv6 via WAN tracking / DHCP6 | `n` / `n`, adresse IPv6 vide |
| Serveur DHCP sur le LAN | `y`, de `10.10.10.100` à `10.10.10.200` |
| Passer l'interface web en HTTP | `n` |
| Nouveau certificat auto-signé | `y` |
| Restaurer les accès par défaut | `n` |

### 7. Rebrancher le WAN
**net0 → Edit → Disconnect** décoché, puis option **11** (*Reload all services*). Le WAN obtient une adresse de la box (`192.168.1.50/24`).

> [!warning] Ordre
> Ne rebrancher le WAN qu'après les étapes 5 et 6 : sinon LAN et WAN se retrouvent dans le même réseau `192.168.1.0/24`.

### 8. Accéder à l'interface web par tunnel SSH
L'interface n'est joignable que depuis le LAN du lab. Proxmox sert de relais.
1. **pve → System → Network → vmbr1 → Edit** : IPv4/CIDR `10.10.10.2/24`, passerelle vide → **OK** → **Apply Configuration**.
2. Vérifier en SSH :
```bash
ip -br a show vmbr1      # doit afficher 10.10.10.2/24
ping -c 3 10.10.10.1
```
3. Sur le portable (fenêtre à laisser ouverte) :
```bat
ssh -L 8443:10.10.10.1:443 root@192.168.1.200
```
4. Navigateur : `https://localhost:8443` → avertissement de certificat → `root` / `opnsense`.

### 9. Assistant de configuration
| Écran | Réglage |
|---|---|
| General Information | Hostname `OPNsense`, domaine `home.arpa`, langue French, fuseau Europe/Paris, DNS vide, *Override DNS* coché, Unbound activé, DNSSEC recommandé |
| WAN | DHCP, **Block RFC1918 décoché** (le WAN est lui-même dans un réseau privé), **Block bogon coché** |
| LAN | `10.10.10.1/24`, serveur DHCP coché |
| Deployment type | *Optimize for Multiwan* décoché (un seul accès Internet), *Automatic DHCP/DNS registration* coché, *IPsec* décoché |
| Root password | mot de passe fort généré et stocké dans KeePassXC (copie du coffre sur la clé de secours) |

### 10. Mises à jour
**Système → Firmware → État → Rechercher des mises à jour**, installer si besoin.

## Vérification
- Console : `LAN (vtnet1) -> 10.10.10.1/24` et `WAN (vtnet0) -> 192.168.1.x/24 (DHCP4)`.
- **Interfaces → Diagnostics → Ping** vers `9.9.9.9` : 0 % de perte.
- Connexion web avec le nouveau mot de passe root.
- Proxmox : `ping -c 3 10.10.10.1` répond.

## Captures de validation

> [!success] Preuves que la procédure a fonctionné

![[opn-install-01-empreinte.png]]
*Empreinte SHA-256 de l'image OPNsense vérifiée avant installation.*

![[opn-install-02-materiel-vm.png]]
*Matériel de la VM : 2 cœurs, 4 Go, disque 20 Go et deux cartes réseau (WAN sur `vmbr0`, LAN sur `vmbr1`).*

![[opn-install-03-console.png]]
*Console après configuration : LAN en `10.10.10.1/24` et adresse de l'interface web.*

## Dépannage
| Symptôme | Cause probable | Solution |
|---|---|---|
| `Error '0' occurred while receiving the document` à l'envoi de l'ISO | Envoi de 2 Go interrompu par le navigateur | Télécharger directement sur le serveur avec `wget` (étape 1) |
| Fichier `.img` après décompression | Image *vga* au lieu de *dvd* | Décompresser `...-dvd-amd64.iso.bz2` |
| `Select device to import from` au démarrage | Touche pressée pendant le boot (importeur de configuration) | Laisser vide, **Entrée** |
| Installation figée à 90 %, mémoire VM à 100 % | Étape longue ; la mémoire pleine est normale en mode live | Attendre ; au-delà de 15 min, réinstaller (option UFS si besoin) |
| `Login incorrect` en root après installation | Mot de passe modifié par une saisie console mal transmise | Réinstaller en tapant `opnsense` comme mot de passe |
| LAN en `192.168.1.1` sur `vtnet0` | Interfaces affectées à l'envers | Déconnecter `net0`, option 1 puis 2 (étapes 5 à 7) |
| `ERR_TIMED_OUT` sur `https://localhost:8443` | `vmbr1` sans adresse IPv4 sur Proxmox (configuration non appliquée) | Renseigner `10.10.10.2/24` puis **Apply Configuration** |

## Suite prévue
- MFA (TOTP) sur l'interface web d'OPNsense, journaux sur les règles.
- Création des VLAN 10 (MGMT), 20 (SERVERS), 30 (ENTREPRISE), 40 (ATTAQUE) sur `vtnet1`, DHCP par VLAN, règles « tout refuser par défaut ».
- Plugin Tailscale sur OPNsense, puis retrait de Tailscale de l'hôte Proxmox.
- Passage à Free : reconfiguration du WAN (passerelle, mode bridge possible).

## Définitions
- **OPNsense** : pare-feu et routeur open source basé sur FreeBSD.
- **WAN / LAN** : interface côté Internet / côté réseau interne.
- **vtnet** : nom donné par FreeBSD aux cartes réseau VirtIO.
- **Pont (bridge) / vmbr** : switch virtuel de Proxmox ; avec une carte physique, il est relié au réseau réel, sans carte il reste interne.
- **VLAN aware / trunk** : le pont transporte plusieurs VLAN ; une carte de VM sans tag reçoit tous les VLAN.
- **Paravirtualisation (VirtIO)** : pilotes qui savent qu'ils sont virtualisés, plus rapides que l'émulation de matériel.
- **ZFS** : système de fichiers robuste avec protection contre la corruption et instantanés.
- **Double NAT** : traduction d'adresses faite deux fois (box puis OPNsense), sans gêne pour un lab.
- **RFC1918** : plages d'adresses privées (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`).
- **Bogons** : adresses qui ne devraient jamais circuler sur Internet.
- **Tunnel SSH (`-L`)** : redirection d'un port local vers une machine joignable depuis le serveur SSH.
- **DNSSEC** : vérification de la signature des réponses DNS.

## Voir aussi
- [[Activer la double authentification TOTP sur OPNsense]]
- [[Créer les VLAN, le DHCP et les règles de filtrage sur OPNsense]]
- [[Installer Proxmox VE sur le serveur homelab]]
- Vérifier l'empreinte SHA256 d'une image ISO
- [[Sécuriser l'accès SSH à Proxmox par clé]]
- [[Accéder à Proxmox à distance avec Tailscale]]
