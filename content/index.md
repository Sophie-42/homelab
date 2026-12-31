---
title: Homelab — infrastructure sécurisée
---

Ce site présente le **homelab** que je construis pendant ma reconversion vers le titre professionnel **Administratrice d'infrastructures sécurisées** (RNCP 37680).

> [!profil] Sophie Salès — Administratrice d'infrastructures sécurisées
> En fin de formation (RNCP 37680, niveau 6) · **disponible pour un CDI dès février 2027** · Arles, Nîmes, Marseille, Montpellier, Toulouse
>
> [[CV|📄 Voir mon CV]] [💼 LinkedIn](https://www.linkedin.com/in/sales-sophie/)

Chaque fiche décrit une manipulation réellement faite sur le lab : les commandes, les captures, et surtout **le pourquoi** de chaque choix.

> [!info] Le lab en bref
> - **Serveur** : HP EliteDesk 705 G5 (Ryzen 5, 32 Go) sous **Proxmox VE**
> - **Pare-feu** : OPNsense en VM, réseau découpé en **VLAN** (administration, serveurs, entreprise, attaque)
> - **Aucun port ouvert sur Internet** : l'accès à distance passe uniquement par **Tailscale**
> - **PKI interne** : une autorité de certification (step-ca) délivre et renouvelle les certificats HTTPS par **ACME**
> - **Sauvegardes** chiffrées avec Proxmox Backup Server, restauration testée
> - **Supervision** : Zabbix, Uptime Kuma et un tableau de bord Homarr

## Mes principes

1. **Refuser par défaut** : entre les VLAN, tout est bloqué sauf ce qui est utile, au port près.
2. **MFA partout** sur les interfaces d'administration.
3. **Rien d'exposé sur Internet.**
4. **Une sauvegarde non testée n'est pas une sauvegarde.**
5. **Une fiche par service**, avec le pourquoi de chaque action.

## Avancement

| Phase | Contenu | État |
|---|---|---|
| 1 | Proxmox VE sécurisé (MFA, mises à jour, pare-feu, SSH par clé) | ✅ |
| 2 | Réseau : OPNsense, VLAN, Pi-hole, Tailscale | ✅ |
| 3 | Sauvegardes : Proxmox Backup Server, chiffrement, tests de restauration (dont la PKI) | ✅ |
| 4 | PKI interne (step-ca, ACME) · Vaultwarden | ✅ PKI · ⏳ Vaultwarden |
| 5 | Supervision : Zabbix, Uptime Kuma, Homarr · Wazuh | ✅ · ⏳ Wazuh |
| 6 et + | Active Directory, lab d'attaque, services, automatisation | ⏳ |
| À venir | IA en local, hébergée dans le lab (sans cloud) — le « cerveau » du SOC assisté | ⏳ |
| À venir | Sécurité active : WAF (Coraza + OWASP CRS), mini-SOC, machine d'attaque pilotée par IA | ⏳ |
| À venir | SOC assisté par IA : analyse et parades proposées, validation humaine (Wazuh + IA locale + SOAR) | ⏳ |
| À venir | Poste de travail Linux futuriste (Fedora + Hyprland) | ⏳ |

## Les fiches

### Réseau et adressage
- [[Plan d'adressage du lab]]
- [[Résoudre les noms home.arpa du lab]]
- [[Installer OPNsense en VM sur Proxmox]]
- [[Créer les VLAN, le DHCP et les règles de filtrage sur OPNsense]]
- [[Accéder au lab à distance avec Tailscale sur OPNsense]]
- [[Installer Pi-hole dans un LXC Proxmox]]

### Proxmox et sécurisation
- [[Durcir le BIOS du serveur HP EliteDesk]]
- [[Installer Proxmox VE sur le serveur homelab]]
- [[Configurer les dépôts gratuits et mettre à jour Proxmox]]
- [[Créer un compte administrateur Proxmox non root]]
- [[Activer la double authentification TOTP sur Proxmox]]
- [[Sécuriser l'accès SSH à Proxmox par clé]]
- [[Activer le pare-feu Proxmox sans perdre l'accès]]
- [[Restreindre l'accès à Proxmox au réseau MGMT]]
- [[Accéder à Proxmox à distance avec Tailscale]]
- [[Changer de box Internet sur le serveur Proxmox]]
- [[Activer la double authentification TOTP sur OPNsense]]
- [[Démarrer OPNsense automatiquement après une coupure de courant]]
- [[Réinitialiser le mot de passe root d'OPNsense en mode mono-utilisateur]]

### Sauvegardes
- [[Installer Proxmox Backup Server et automatiser les sauvegardes]]

### PKI et certificats
- [[Créer une PKI interne avec step-ca]]
- [[Tester l'expiration, le renouvellement et la révocation d'un certificat ACME]]
- [[Tester la restauration de la PKI depuis Proxmox Backup Server]]

### Supervision et tableau de bord
- [[Installer Zabbix 8.0 dans une VM Debian]]
- [[Installer Uptime Kuma derrière Caddy sur docker01]]
- [[Installer Homarr dans une VM Docker sur Proxmox]]

> [!note] Confidentialité
> Les adresses du VPN, les identifiants de comptes et les secrets sont masqués. Les adresses en `10.10.x.x` sont privées et ne sont pas joignables depuis Internet.
