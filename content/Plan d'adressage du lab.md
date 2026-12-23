---
type: référence
domaine: Réseau
os: OPNsense 26.7 / Proxmox VE 9.3
tags: [homelab, réseau, adressage, vlan, dhcp, dns, ipam]
source: discussion Claude
statut: validée
créé: 2026-12-13
---

# Plan d'adressage du lab

> [!info] Objectif
> Référence unique de toutes les adresses, plages et noms du homelab. À mettre à jour **à chaque nouvelle machine** (avant de lui attribuer une IP).

> [!question] Pourquoi un plan d'adressage
> Il évite les conflits d'adresses (deux machines sur la même IP), permet de deviner le rôle d'une machine à son adresse, et sert de base aux règles de pare-feu. En entreprise, ce document s'appelle souvent l'**IPAM** (*IP Address Management*).

## Règles de construction

| Règle | Valeur | Pourquoi |
|---|---|---|
| Plages du lab | `10.10.x.x` | Le VPN de formation utilise `10.0.0.0/16` : aucun chevauchement |
| Numéro de VLAN = 3e octet | VLAN 20 → `10.10.20.0/24` | On lit le VLAN dans l'adresse |
| Passerelle | toujours **`.1`** (OPNsense) | Repère fixe dans chaque réseau |
| IP fixes | **`.2` à `.99`** | Serveurs et équipements d'infrastructure |
| DHCP | **`.100` à `.200`** | Clients et machines de test |
| Domaine interne | `home.arpa` | Suffixe réservé aux réseaux domestiques (RFC 8375) |

## Réseaux

| Réseau           | VLAN             | Plage             | Passerelle                | DHCP                   | Interface OPNsense | Rôle                                               |
| ---------------- | ---------------- | ----------------- | ------------------------- | ---------------------- | ------------------ | -------------------------------------------------- |
| **WAN (maison)** | —                | `192.168.1.0/24`  | `192.168.1.254` (Freebox) | Freebox `.2`–`.149`    | `vtnet0` (vmbr0)   | Box, appareils de la maison, WAN d'OPNsense        |
| **MGMT**         | — (non étiqueté) | `10.10.10.0/24`   | `10.10.10.1`              | `.100`–`.200`          | `vtnet1` (lan)     | Administration : Proxmox, OPNsense, PBS            |
| **SERVERS**      | 20               | `10.10.20.0/24`   | `10.10.20.1`              | `.100`–`.200`          | `vlan01` (opt1)    | Services : Pi-hole, Vaultwarden, PKI, supervision… |
| **ENTREPRISE**   | 30               | `10.10.30.0/24`   | `10.10.30.1`              | `.100`–`.200`          | `vlan02` (opt2)    | Active Directory, postes Windows                   |
| **ATTAQUE**      | 40               | `10.10.40.0/24`   | `10.10.40.1`              | `.100`–`.200`          | `vlan03` (opt3)    | Kali, machines vulnérables — **aucune sortie**     |
| *SOC (prévu)*    | *50*             | *`10.10.50.0/24`* | *`10.10.50.1`*            | *`.100`–`.200`*        | —                  | *Wazuh, journaux (phase 5)*                        |
| Tailscale        | —                | `100.x.y.z/10`   | —                         | attribué par Tailscale | —                  | VPN d'accès distant                                |

Réseau maison : la Freebox distribue `.2`–`.149` ; **`.150`–`.253` réservé aux IP fixes**.

## Machines (IP fixes)

| Nom | Adresse | VM/CT | Réseau | Rôle |
|---|---|---|---|---|
| `opnsense.home.arpa` | `10.10.10.1` (+ `.1` de chaque VLAN) | VM 100 | MGMT | Pare-feu, routeur, DHCP, Unbound |
| `pve.home.arpa` | `10.10.10.2` | hôte | MGMT | Proxmox VE (plus d'IP sur le réseau maison) |
| `pbs.home.arpa` | `10.10.10.3` | VM 101 | MGMT | Proxmox Backup Server |
| `pihole.home.arpa` | `10.10.20.10` | CT 110 | SERVERS | DNS filtrant (interface en HTTPS) |
| `pki.home.arpa` | `10.10.20.12` | CT 120 | SERVERS | CA interne step-ca (ACME), racine hors ligne |
| `zabbix.home.arpa` | `10.10.20.13` (réservation DHCP) | VM 103 | SERVERS | Supervision Zabbix 8.0 (HTTPS, surveillance des certificats) |
| `docker01.home.arpa` | `10.10.20.20` (réservation DHCP) | VM 102 | SERVERS | Docker : Homarr et Uptime Kuma derrière Caddy (`https://homarr.home.arpa`, `https://kuma.home.arpa`, alias DNS) |
| *test-vlan* | DHCP | CT 900 | selon le tag | Conteneur de test des VLAN |
| *WAN d'OPNsense* | DHCP Freebox | VM 100 | maison | Bail statique prévu (projet DNS des objets connectés) |

**Prochaine adresse prévue** : `vault.home.arpa` dans SERVERS (`10.10.20.11`, Vaultwarden).

> [!tip] Numéros de VM
> `100`–`199` : infrastructure · `900`+ : tests et machines jetables. Ordre de démarrage : OPNsense (1) → Pi-hole (2) → PBS (3).

## Tailscale

| Appareil | IP Tailscale | Rôle |
|---|---|---|
| `opnsense` | `100.x.y.z` | **Routeur de sous-réseau** : annonce `10.10.10.0/24` et `10.10.20.0/24`, clé sans expiration |
| `pve` | `100.x.y.z` | Ancien accès direct (à retirer) |
| `sophie` (PC portable) | `100.x.y.z` | Poste d'administration |
| `pixel-7-pro` | `100.x.y.z` | Téléphone |

**Split DNS** : les noms `*.home.arpa` sont demandés à `10.10.20.10` (Pi-hole) ; le reste garde le DNS habituel. ENTREPRISE et ATTAQUE ne sont **jamais** annoncés.

## DNS

| Client | Serveur DNS | Chaîne |
|---|---|---|
| MGMT, SERVERS, ENTREPRISE (DHCP option 6) | `10.10.20.10` (Pi-hole) | Pi-hole → Unbound `10.10.20.1` → Internet |
| Proxmox | `10.10.20.10`, secours `10.10.10.1` | idem |
| ATTAQUE | — | aucun accès |
| Appareils Tailscale | split DNS `home.arpa` → Pi-hole | |

Pi-hole : redirection conditionnelle `10.0.0.0/8` + `home.arpa` → `10.10.20.1` (recherches inverses).

## Flux autorisés (résumé)

| Source → Destination | MGMT | SERVERS | ENTREPRISE | ATTAQUE | Internet |
|---|---|---|---|---|---|
| **MGMT** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **SERVERS** | ❌ | ✅ (même VLAN) | ❌ | ❌ | ✅ |
| **ENTREPRISE** | ❌ | DNS Pi-hole uniquement | ✅ (même VLAN) | ❌ | ✅ |
| **ATTAQUE** | ❌ | ❌ | ❌ | ✅ (même VLAN) | ❌ |
| **Maison (WAN)** | ❌ | ❌ | ❌ | ❌ | — |

Tous les VLAN peuvent interroger le DNS d'OPNsense (port 53). Proxmox : 8006 et 22 acceptés **uniquement depuis `10.10.10.0/24`**. Exceptions : `docker01` (`10.10.20.20`) → `pve` tcp/8006 (API Homarr, règle flottante + pare-feu Proxmox), → `opnsense` tcp/443 (API Homarr), → `pbs` tcp/8007 (disponibilité) ; `zabbix` (`10.10.20.13`) → 10.10.10.1/.2/.3 sur 443/8006/8007 (certificats), voir [[Installer Homarr dans une VM Docker sur Proxmox]].

## Procédure : ajouter une machine

1. Choisir le réseau selon le rôle (service → SERVERS, admin → MGMT…).
2. Prendre la première adresse libre de `.2`–`.99` dans ce tableau et **l'inscrire ici d'abord**.
3. Créer l'enregistrement `nom.home.arpa` dans Unbound (avec PTR).
4. Ajouter les règles de pare-feu strictement nécessaires.
5. Exporter la config d'OPNsense.

## Voir aussi

- [[Créer les VLAN, le DHCP et les règles de filtrage sur OPNsense]]
- [[Résoudre les noms home.arpa du lab]]
- [[Accéder au lab à distance avec Tailscale sur OPNsense]]
- [[Restreindre l'accès à Proxmox au réseau MGMT]]
- [[Installer Pi-hole dans un LXC Proxmox]]
