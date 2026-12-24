---
type: procédure
domaine: Stockage-Sauvegarde
os: Proxmox VE 9.3 / Proxmox Backup Server 4.2
tags: [homelab, pbs, sauvegarde, proxmox, chiffrement, 3-2-1]
source: discussion Claude
statut: validée
créé: 2026-12-12
---

# Installer Proxmox Backup Server et automatiser les sauvegardes

> [!info] Objectif
> Sauvegarder chaque nuit, de façon chiffrée, les VM et conteneurs du lab dans une VM Proxmox Backup Server (PBS) installée dans MGMT, avec un SSD dédié.

> [!warning] Mise à jour du 21/12/2026
> PBS a désormais un certificat signé par la PKI interne. Dans Proxmox, le stockage `pbs` pointe vers **`pbs.home.arpa`** (et non plus `10.10.10.3`) et **n'a plus d'empreinte épinglée** : la confiance passe par la CA. Voir [[Créer une PKI interne avec step-ca#Partie D — Certificat ACME pour PBS]].

## Contexte du lab

| Élément | Valeur |
|---|---|
| VM PBS | **101** — `pbs.home.arpa` — `10.10.10.3/24` (MGMT, sans VLAN tag) |
| Interface web PBS | `https://10.10.10.3:8007` |
| Disque système PBS | scsi0 — 32 Go sur `local-lvm` |
| Disque de sauvegarde | SSD SanDisk 256 Go (SATA) en passthrough → scsi1, datastore `ssd-backup` (ext4) |
| Compte utilisé par Proxmox | `pve@pbs` — rôle **DatastoreBackup** |
| Stockage côté Proxmox | `pbs` |

## Prérequis

- Second disque branché (câble **données** SATA + câble **alimentation** SATA) et visible avec `lsblk`
- Disque effacé : **pve → Disks → /dev/sdX → Wipe Disk** (vérifier modèle et taille avant !)

## Étapes

### 1. Télécharger et vérifier l'ISO
> [!question] Pourquoi
> Télécharger directement sur `pve` évite l'envoi d'1,5 Go par le navigateur (qui avait échoué pour OPNsense). Le SHA256 prouve que le fichier n'a été ni corrompu ni modifié : on n'installe jamais un logiciel non vérifié.


```bash
cd /var/lib/vz/template/iso
wget https://enterprise.proxmox.com/iso/proxmox-backup-server_4.2-1.iso
sha256sum proxmox-backup-server_4.2-1.iso
```

Comparer avec le SHA256 publié sur proxmox.com → Downloads → Proxmox Backup Server.

### 2. Créer la VM
> [!question] Pourquoi
> PBS dans une **VM** (et pas sur Proxmox lui-même) : il est isolé, sauvegardable et réinstallable. Dans **MGMT** (sans VLAN tag) : c'est un outil d'administration, il ne doit pas être joignable depuis SERVERS ou ENTREPRISE. 32 Go suffisent pour le système : les sauvegardes vont sur le second disque.

**Create VM** : ID `101`, nom `pbs`, ISO PBS, Qemu Agent ✅, disque SCSI 32 Go sur `local-lvm` (Discard ✅, SSD emulation ✅), 2 cœurs, 4096 Mo, `vmbr1` sans tag, Start after created ❌.

### 3. Donner le SSD entier à la VM
> [!question] Pourquoi
> Un disque **dédié** aux sauvegardes (feuille de route) : si le SSD système meurt, les sauvegardes survivent sur l'autre disque. Le passthrough laisse PBS gérer lui-même le disque. `order=3` : PBS démarre après le pare-feu (1) et le DNS (2) dont il dépend.


```bash
ls -l /dev/disk/by-id/ | grep -i sandisk
qm set 101 -scsi1 /dev/disk/by-id/ata-SanDisk_<NUMERO_SERIE>,backup=0,discard=on,ssd=1
qm set 101 --onboot 1 --startup order=3
```

- Nom `by-id` : stable, contrairement à `/dev/sdX`.
- `backup=0` : le disque de sauvegarde n'est pas inclus dans la sauvegarde de la VM.

### 4. Installer PBS
> [!question] Pourquoi
> On vérifie la **taille** du disque cible car les noms changent dans la VM (`sda` = disque système de 32 Go) : installer sur le mauvais disque effacerait le disque de sauvegarde. DNS = Pi-hole pour que PBS résolve aussi les noms `home.arpa`.

Console de la VM :

| Écran | Valeur |
|---|---|
| Target Harddisk | `/dev/sda (32.00GiB, QEMU HARDDISK)` — **vérifier la taille** |
| Filesystem | ext4 |
| Hostname | `pbs.home.arpa` |
| IP / Gateway / DNS | `10.10.10.3/24` / `10.10.10.1` / `10.10.20.10` |
| Mot de passe root | lettres et chiffres uniquement (console noVNC), dans KeePassXC |

Après redémarrage : **VM 101 → Hardware → CD/DVD → Do not use any media**.

### 5. Dépôts gratuits
> [!question] Pourquoi
> Sans abonnement, le dépôt *enterprise* renvoie des erreurs et **aucune mise à jour de sécurité** n'arrive. Le dépôt *no-subscription* est gratuit et maintenu par Proxmox.

**Administration → Repositories** : enterprise → **Disable** ; **Add → No-Subscription** ; puis **Updates → Refresh → Upgrade**.

> [!note]
> La fenêtre « No valid subscription » est sans conséquence : ne pas la supprimer par script (fichier système écrasé à chaque mise à jour, script lancé en root).

### 6. Créer le datastore
> [!question] Pourquoi
> **ext4** plutôt que ZFS : avec un seul disque, ZFS détecte la corruption sans pouvoir la réparer et consomme beaucoup de RAM. L'intégrité est contrôlée par les *verify jobs* de PBS.

**Administration → Storage / Disks → Directory → Create: Directory** : disque `sdb`, ext4, nom `ssd-backup`, **Add as Datastore** ✅.

### 7. Compte dédié à Proxmox (moindre privilège)
> [!question] Pourquoi
> Si Proxmox était compromis, l'attaquant récupèrerait les identifiants stockés pour PBS. Avec `pve@pbs` (rôle DatastoreBackup), il ne peut que sauvegarder/restaurer : ni supprimer le datastore, ni administrer PBS. L'**empreinte** (fingerprint) garantit que Proxmox parle au vrai PBS et pas à un imposteur (attaque de l'homme du milieu).

- **Configuration → Access Control → User Management → Add** : `pve`, realm *Proxmox Backup authentication server*, mot de passe `<MOT_DE_PASSE>`.
- **Datastore → ssd-backup → Permissions → Add → User Permission** : `/datastore/ssd-backup`, `pve@pbs`, **DatastoreBackup**.
- **Dashboard → Show Fingerprint** : copier l'empreinte.

### 8. Relier Proxmox à PBS avec chiffrement
> [!question] Pourquoi
> Chiffrement **côté client** : les données sont chiffrées par Proxmox **avant** d'arriver sur PBS. Même un vol du SSD de sauvegarde, ou plus tard une copie hors site chez un tiers, ne donne accès à rien. La contrepartie : la clé est indispensable à toute restauration, d'où sa place dans le coffre de secours **hors du lab** (principe n°3 : pas de dépendance circulaire).

Proxmox : **Datacenter → Storage → Add → Proxmox Backup Server** :
- ID `pbs`, Server `10.10.10.3` (Proxmox ne résout pas `home.arpa`), Username `pve@pbs`, Datastore `ssd-backup`, Fingerprint.
- Onglet **Encryption** : **Auto-generate a client encryption key**.

> [!warning] Clé de chiffrement
> Télécharger la clé, la joindre à une entrée KeePassXC (**Avancé → Pièces jointes**), recopier le `.kdbx` sur les 2 clés USB, puis supprimer le fichier des Téléchargements. **Sans cette clé, les sauvegardes sont illisibles.**

### 9. Première sauvegarde de test
> [!question] Pourquoi
> On valide toute la chaîne (réseau, compte, empreinte, chiffrement) sur un petit conteneur avant d'automatiser. Mode **Snapshot** : sauvegarde à chaud, sans arrêter le service.

**CT 110 → Backup → Backup now** : Storage `pbs`, Mode **Snapshot**. Dans PBS → Content : la sauvegarde apparaît **Encrypted** 🔒, propriétaire `pve@pbs`.

### 10. Automatiser
> [!question] Pourquoi
> - **2 h / 4 h / 5 h** : sauvegarde, puis ménage, puis libération d'espace, dans cet ordre, la nuit quand le lab est peu utilisé.
> - Rétention gérée **dans PBS uniquement** : une seule politique, pas deux règles concurrentes.
> - **Prune** supprime les index des vieilles sauvegardes ; **GC** libère réellement l'espace des blocs inutilisés (sans GC, le disque se remplit).
> - **Verify** relit les données pour détecter un disque qui se dégrade *avant* d'avoir besoin de restaurer.
> - PBS (101) exclu : se sauvegarder sur son propre disque ne protège de rien.


| Où | Tâche | Réglage |
|---|---|---|
| Proxmox → Datacenter → Backup | Sauvegarde | `02:00`, exclure 101 (pbs) et 900 (test), Snapshot, Retention : **Keep all** |
| PBS → Prune & GC Jobs | Prune | `04:00`, Keep Daily **7**, Keep Weekly **4** |
| PBS → Prune & GC Jobs | Garbage Collection | `05:00` |
| PBS → Verify Jobs | Vérification | `sat 06:00`, Skip Verified ✅, Re-Verify After 30 jours |

### 11. Tester une restauration (OPNsense)

> [!question] Pourquoi
> Une sauvegarde « TASK OK » peut être inutilisable (clé perdue, données corrompues, VM qui ne démarre pas). On ne le découvre qu'en restaurant : autant le faire au calme. Principe n°6 : une sauvegarde non testée n'est pas une sauvegarde.

1. **VM 100 → Backup → Backup now** → Storage `pbs`, Snapshot.
2. **Stockage `pbs` → Backups → vm/100 → Restore** :
   - VM `199`, Name `OPNsense-TEST-restauration`
   - **Unique** ✅ (nouvelles adresses MAC)
   - **Start after restore** ❌, **Live restore** ❌
3. **Avant de démarrer** :
   - **Hardware → net0 et net1 → Edit → Disconnect** ✅ (`link_down=1`)
   - **Options → Start at boot → No**

> [!warning] Pourquoi débrancher
> La copie est un clone parfait : mêmes IP, même serveur DHCP, même identité Tailscale. Branchée, elle entrerait en conflit avec le vrai OPNsense et casserait le réseau. *Start at boot* est hérité de la sauvegarde (Yes).

4. **Start → Console** : le menu affiche les interfaces ATTAQUE, ENTREPRISE, LAN, SERVERS avec leurs adresses (WAN vide car débranché) → **restauration validée**.
5. **Stop** (Overrule ✅, copie jetable), puis **More → Remove** : *Purge from job configurations* ✅, *Destroy unreferenced disks* ✅.

> [!question] Pourquoi supprimer
> La tâche de sauvegarde est en mode « exclure » : toute nouvelle VM est sauvegardée automatiquement. Et un clone du pare-feu ne doit pas pouvoir être démarré par erreur.

Rythme prévu : restaurer **une VM au hasard chaque mois**.

### 12. Double authentification sur PBS

> [!question] Pourquoi
> PBS contient toutes les sauvegardes. Un attaquant root pourrait les supprimer avant de s'en prendre au reste : technique classique des rançongiciels. La double authentification protège le compte qui peut tout effacer.

1. **Configuration → Access Control → Two Factor Authentication → Add → TOTP** : user `root@pam`, scanner le QR code, saisir le code → **Add**.
2. **Add → Recovery Keys** → `root@pam` : copier les codes dans les **Notes** de l'entrée KeePassXC « PBS root » (ils ne sont affichés qu'une fois), **Ctrl + S**, puis recopier le `.kdbx` sur les 2 clés USB (Explorateur → copier/remplacer → éjecter).
3. Tester dans une **fenêtre privée** en gardant une session ouverte : PBS demande le code TOTP après le mot de passe.

> [!note]
> `pve@pbs` n'a pas de 2FA : compte de service utilisé sans humain. Sa protection = droits limités (DatastoreBackup) + mot de passe fort.

### 13. Copie hors site sur support amovible (règle 3-2-1)

> [!question] Pourquoi
> Les sauvegardes de `ssd-backup` sont dans le serveur : un incendie, un vol ou un rançongiciel pourrait tout emporter. Une copie sur un support **rangé hors de la maison** complète la règle 3-2-1 (3 copies, 2 supports, 1 hors site). Les données restent **chiffrées** : un support perdu ne révèle rien.

Support actuel : clé USB **Kingston DataTraveler G3 16 Go** dédiée (en attendant un disque dur externe de 2 To). **Jamais** une clé du coffre de secours.

1. Tester la clé avec **H2testw** (Windows) : *Write + Verify* sans erreur.
2. Brancher la clé sur un port USB 3 du serveur. **VM 101 → Hardware → Add → USB Device → Use USB Vendor/Device ID** → la clé (USB3 ✅).
   *Pourquoi* : la VM reconnaît cette clé précise, quel que soit le port.
3. PBS → **Administration → Storage / Disks → Disks** → Reload : identifier la clé par **modèle et taille** (`sdc`, DataTraveler_G3, 16 Go) → **Wipe Disk**.
4. **Directory → Create: Directory** : disque `sdc`, ext4, nom `usb-offsite`, **Add as Datastore** ✅, **Removable datastore** ✅.
5. **Datastore → usb-offsite → Sync Jobs → Add Pull Sync Job** :

| Champ | Valeur | Pourquoi |
|---|---|---|
| Location | Local | Source sur le même PBS |
| Source Datastore | `ssd-backup` | Sauvegardes de chaque nuit |
| Local Owner | `root@pam` | Propriétaire des copies |
| Sync Schedule | aucun | Déclenché au branchement |
| Remove Vanished | ✅ | Miroir de la rétention de `ssd-backup` (sinon la clé se remplit) |
| Encrypted Only | ✅ | Seules des sauvegardes chiffrées sortent de la maison |
| Run on Mount | ✅ | Synchro automatique au branchement |
| Unmount when done | ✅ | Démontage automatique : on peut débrancher sans risque |

6. Première fois : **Run now**, attendre **OK** (première copie lente : 5 à 15 min sur une vieille clé).
7. Vérifier **Content** (sauvegardes 🔒) et **Summary** (espace utilisé).

**Routine hebdomadaire** : brancher la clé → attendre la fin (Status OK, clé démontée) → débrancher → ranger **hors de la maison**.

> [!warning]
> - Ne jamais débrancher pendant une synchro (roue qui tourne) : risque de corruption.
> - 20 Go affichés pour une VM = taille du disque virtuel, pas l'espace occupé (zones vides ignorées, compression, déduplication).
> - Au-delà de 80 % d'occupation (Summary) : passer au disque externe 2 To, en refaisant les étapes 2 à 6.

## Objectifs de sauvegarde : RPO, RTO, rétention

> [!info] Trois notions à ne pas confondre
> | Notion | Définition | Dans le lab |
> |---|---|---|
> | **RPO** (*Recovery Point Objective*) | Perte de données maximale admissible = temps écoulé depuis la **dernière** sauvegarde | **24 h** (une sauvegarde par nuit) |
> | **RTO** (*Recovery Time Objective*) | Durée maximale d'interruption = temps pour **remettre en service** | **15 à 30 min** par VM (mesuré lors du test de restauration) |
> | **Rétention** | Profondeur d'historique = jusqu'à **quand** on peut remonter | **~5 semaines** |

**Exemple** : un rançongiciel n'est découvert qu'au bout de 10 jours. La **rétention** permet de restaurer une version d'**avant** l'infection ; le **RPO** limite la perte à ce qui a changé depuis cette sauvegarde. Pour réduire le RPO : sauvegarder plus souvent (ex. toutes les 6 h).

### Comment la rétention fonctionne

- Chaque sauvegarde **s'ajoute** aux précédentes, rien n'est écrasé.
- Le Prune Job garde **7 quotidiennes** (7 derniers jours) **+ 4 hebdomadaires** (la dernière de chaque semaine, **parmi les sauvegardes plus anciennes** que ces 7 jours).
- Soit **11 sauvegardes maximum par machine**, atteintes au bout d'environ 5 semaines.
- **Déduplication** : un morceau (*chunk*) identique d'une nuit à l'autre n'est stocké qu'une fois. Une nouvelle sauvegarde ne coûte que les changements, mais **chaque sauvegarde reste complète** et restaurable seule.
- Les noms de sauvegarde sont en **UTC** (suffixe `Z`) : `01:00:09Z` = 2 h 00 heure française.
- La taille affichée (ex. 20 GiB) est celle du disque de la VM ; l'espace réellement occupé est visible dans **Datastore → Summary**.

## Vérification

- PBS → Datastore → ssd-backup → **Content** : sauvegardes récentes, chiffrées.
- Proxmox → Tasks : tâches de sauvegarde en **OK**.
- PBS → Prune & GC Jobs / Verify Jobs : *Next Run* renseigné.

## Captures de validation

> [!success] Preuves que la procédure a fonctionné

![[pbs-01-disque-passthrough.png]]
*Le SSD SanDisk est donné en direct à la VM PBS par son identifiant stable (`/dev/disk/by-id`) et PBS démarre en 3ᵉ position.*

![[pbs-02-tache-sauvegarde.png]]
*Tâche de sauvegarde nocturne à 02:00, en excluant PBS lui-même (101) et le conteneur de test (900).*

![[pbs-03-retention.png]]
*Politique de rétention : 7 sauvegardes quotidiennes et 4 hebdomadaires.*

![[pbs-04-sauvegardes-chiffrees.png]]
*Les sauvegardes arrivent dans le datastore et sont marquées chiffrées.*

![[pbs-05-test-restauration.png]]
*Test de restauration d'OPNsense sur un nouvel identifiant (199), avec l'option Unique.*

![[pbs-06-copie-hors-site.png]]
*Copie hors site : le datastore amovible `usb-offsite` contient bien les sauvegardes synchronisées.*

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| Disque absent de `lsblk` | Câble de données ou d'alimentation SATA manquant | Brancher les deux câbles (au besoin ceux du lecteur DVD) |
| Mauvais disque proposé à l'installation | Noms différents dans la VM | Vérifier la taille (32 Go) avant Install |
| Espace jamais libéré | GC sans planification (*None*) | Planifier la Garbage Collection |

## Définitions

- **PBS** : serveur de sauvegarde de Proxmox, avec déduplication, chiffrement et vérification.
- **Datastore** : espace de stockage des sauvegardes dans PBS.
- **Déduplication** : un bloc identique n'est stocké qu'une fois.
- **Passthrough** : donner un disque physique entier à une VM.
- **Prune** : suppression des sauvegardes au-delà de la rétention.
- **Garbage Collection** : libération de l'espace des blocs devenus inutiles.
- **Verify job** : relecture des sauvegardes pour détecter une corruption.
- **Moindre privilège** : chaque compte n'a que les droits nécessaires.
- **Règle 3-2-1** : 3 copies, 2 supports, 1 hors site.
- **RPO / RTO** : perte de données maximale admissible / durée maximale d'interruption admissible.

## Voir aussi

- [[Tester la restauration de la PKI depuis Proxmox Backup Server]] — test de restauration d'un service critique
- [[Démarrer OPNsense automatiquement après une coupure de courant]]
- [[Résoudre les noms home.arpa du lab]]
- Vérifier l'empreinte SHA256 d'une image ISO
