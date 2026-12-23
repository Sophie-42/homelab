---
type: procédure
domaine: Sécurité
os: Proxmox VE 9.3
tags: [procédure, homelab, proxmox, pare-feu, durcissement]
source: discussion Claude (réalisé le 30/11/2026)
statut: validée
créé: 2026-11-30
---

# Activer le pare-feu Proxmox sans perdre l'accès

> [!info] Objectif
> Activer le pare-feu de Proxmox en politique « tout refuser par défaut », en n'autorisant que l'interface web (8006) et le SSH (22) depuis le réseau local.

## Contexte du lab
| Élément | Valeur |
|---|---|
| Serveur | `pve.home.arpa` – `192.168.1.200` |
| Réseau autorisé | `192.168.1.0/24` (réseau de la Livebox) |
| Ports ouverts | `8006/tcp` (interface web) · `22/tcp` (SSH) |
| Politique d'entrée | `DROP` (tout le reste est bloqué) |
| Niveau | Datacenter |

## Prérequis
- Accès SSH par clé fonctionnel : [[Sécuriser l'accès SSH à Proxmox par clé]].
- Accès de secours disponible : écran et clavier sur le serveur.

> [!warning] Ordre impératif
> D'abord créer les règles d'autorisation, **ensuite** activer le pare-feu. Dans l'ordre inverse, la politique DROP coupe l'accès à l'interface web et au SSH. Garder une session SSH ouverte pendant toute la manipulation.

## Étapes

### 1. Créer la règle pour l'interface web
**Datacenter → Firewall → Add** :

| Champ | Valeur |
|---|---|
| Direction | `in` |
| Action | `ACCEPT` |
| Source | `192.168.1.0/24` |
| Protocol | `tcp` |
| Dest. port | `8006` |
| Comment | `Interface web depuis le LAN` |
| Enable | coché |

### 2. Créer la règle pour le SSH
**Datacenter → Firewall → Add** : mêmes valeurs, avec **Dest. port** `22` et **Comment** `SSH depuis le LAN`.

### 3. Relire les règles
Dans **Datacenter → Firewall**, vérifier les deux lignes : `in` · `ACCEPT` · `tcp` · `192.168.1.0/24` · ports **22** et **8006**.

> [!warning] Erreur de port
> Une faute de frappe (ex. `8086` au lieu de `8006`) suffit à se bloquer dehors après activation. Toujours relire la colonne **D.Port**.

### 4. Activer le pare-feu
1. **Datacenter → Firewall → Options**.
2. Double-cliquer sur **Firewall** → cocher → **OK**.
3. Vérifier **Input Policy** : `DROP`.

## Vérification
1. Recharger l'interface web (F5) : elle s'affiche.
2. Nouvelle fenêtre sur le portable :
```bat
ssh root@192.168.1.200
```
→ connexion par clé OK.
3. Sur le serveur, état du pare-feu :
```bash
pve-firewall status
pve-firewall compile | head -40
```
→ `Status: enabled/running`.

## Captures de validation

> [!success] Preuves que la procédure a fonctionné

![[pve-fw-01-regles.png]]
*Les règles d'autorisation SSH (22) et interface web (8006) créées avant d'activer le pare-feu.*

## Dépannage
| Symptôme | Cause probable | Solution |
|---|---|---|
| Interface web injoignable après activation | Règle 8006 absente, désactivée ou mauvais port | Console physique du serveur : `pve-firewall stop`, corriger la règle, puis `pve-firewall start` |
| SSH refusé après activation | Règle 22 absente ou mauvaise source | Corriger depuis l'interface web ou la console |
| Accès impossible depuis un autre réseau (4G, Tailscale) | Source limitée à `192.168.1.0/24` | Ajouter les règles `100.x.y.z/10` : [[Accéder à Proxmox à distance avec Tailscale]] |
| Les règles ne semblent pas s'appliquer | Pare-feu activé au niveau du nœud mais pas du Datacenter (ou l'inverse) | Vérifier **Options → Firewall** aux deux niveaux |

## Évolutions prévues
- Restreindre la source au réseau **MGMT** (`10.10.10.0/24`) quand OPNsense sera en place.
- Activer la journalisation (**Log level**) sur les règles pour l'envoi vers le SIEM.

## Définitions
- **Pare-feu (firewall)** : filtre qui autorise ou bloque le trafic selon des règles.
- **Politique DROP** : tout ce qui n'est pas explicitement autorisé est rejeté silencieusement.
- **Règle in / ACCEPT** : autorise un trafic entrant correspondant aux critères.
- **Port** : numéro qui identifie un service sur une machine (22 = SSH, 8006 = interface Proxmox).
- **Réseau /24** : plage de 254 adresses (ex. `192.168.1.1` à `192.168.1.254`).
- **Niveau Datacenter / nœud** : les règles du Datacenter s'appliquent à tous les serveurs ; celles du nœud au seul serveur concerné.

## Voir aussi
- [[Accéder à Proxmox à distance avec Tailscale]]
- [[Sécuriser l'accès SSH à Proxmox par clé]]
- [[Installer Proxmox VE sur le serveur homelab]]
