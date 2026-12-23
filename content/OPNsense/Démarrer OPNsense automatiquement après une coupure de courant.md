---
type: procédure
domaine: Virtualisation
os: Proxmox VE 9.3 / OPNsense 26.7
tags: [homelab, proxmox, opnsense, démarrage, onboot, coupure]
source: discussion Claude
statut: validée
créé: 2026-12-10
---

# Démarrer OPNsense automatiquement après une coupure de courant

> [!info] Objectif
> Après une coupure de courant, le serveur redémarre tout seul (option du BIOS). Proxmox doit ensuite lancer **automatiquement** la VM OPNsense, en premier, pour que le réseau du lab revienne sans intervention.

## Contexte du lab

| Élément | Valeur |
|---|---|
| Serveur | HP EliteDesk 705 G5 SFF — `pve.home.arpa` — 192.168.1.200 |
| VM | 100 — OPNsense |
| Accès distant | Tailscale (pve : 100.x.y.z) |

## Prérequis

- BIOS : **Power On after power loss** activé (F10 → Advanced → Power-On Options)
- Accès au shell Proxmox en root (**pve → Shell** ou SSH)

## Étapes

### 1. Vérifier l'état des VM

```bash
qm list
```

La VM 100 doit être `running`. Si elle est `stopped`, la démarrer :

```bash
qm start 100
```

### 2. Vérifier les options de démarrage

```bash
qm config 100 | grep -E "onboot|startup"
```

- `onboot: 1` → la VM démarre avec le serveur
- `startup: order=1` → elle démarre **en premier** (le pare-feu avant tout le reste)

### 3. Activer le démarrage automatique

```bash
qm set 100 --onboot 1 --startup order=1
```

> [!tip] Équivalent dans l'interface web
> VM 100 → **Options** → **Start at boot** = Yes, **Start/Shutdown order** = 1.

### 4. Activer l'agent QEMU (arrêt propre par Proxmox)

1. OPNsense : **Système → Micrologiciel → Greffons → community plugins** → **os-qemu-guest-agent** → **+**
2. Proxmox : **VM 100 → Options → QEMU Guest Agent** → cocher **Use QEMU Guest Agent**, **décocher Freeze/thaw** (bloque les sauvegardes sur FreeBSD) → **OK**
3. Arrêt complet puis démarrage (un simple reboot ne suffit pas) :

```bash
qm shutdown 100 && qm start 100
```

4. Une fois OPNsense démarré :

```bash
qm agent 100 ping && echo "Agent OK"
```

Si l'agent ne répond pas : OPNsense → **Système → Diagnostics → Services** → démarrer **qemu-guest-agent**.

## Vérification

```bash
qm config 100 | grep -E "onboot|startup"
```

Résultat attendu :

```
onboot: 1
startup: order=1
```

Test complet (quand c'est possible) : redémarrer le nœud (**pve → Reboot**), puis `qm list` → VM 100 `running`.

Depuis l'extérieur, vérifier que le serveur est revenu :

```powershell
tailscale ping 100.x.y.z
```

## Captures de validation

> [!success] Preuves que la procédure a fonctionné

![[opn-autostart-01-qm-config.png]]
*`qm config 100` : démarrage automatique en 1ʳᵉ position (`startup: order=1`), VM en marche.*

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| VM 100 `stopped` après une coupure | `onboot` absent (seul `startup: order=1` réglé) | `qm set 100 --onboot 1` |
| `tailscale ping` → `timed out` | Serveur éteint ou box sans Internet | Vérifier la box, puis le voyant du serveur |
| Le serveur ne redémarre pas seul | Option BIOS non enregistrée | F10 → Power-On Options → **Power On** |

> [!warning] Bonne pratique
> Une coupure brutale peut abîmer les disques des VM. Prévoir un **onduleur** (UPS) qui alimente le serveur pendant la coupure et l'arrête proprement.

## Définitions

- **onboot** : option Proxmox qui démarre une VM automatiquement au démarrage du serveur.
- **startup order** : ordre de démarrage des VM ; la plus petite valeur démarre en premier.
- **Agent QEMU** : petit service dans la VM qui permet à Proxmox de connaître ses IP et de l'arrêter proprement.
- **qm** : commande Proxmox de gestion des VM (*QEMU Manager*).
- **Onduleur (UPS)** : batterie qui alimente les appareils pendant une coupure.

## Voir aussi

- [[Installer OPNsense en VM sur Proxmox]]
- [[Installer Proxmox VE sur le serveur homelab]]
- [[Accéder à Proxmox à distance avec Tailscale]]
