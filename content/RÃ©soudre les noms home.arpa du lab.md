---
type: procédure
domaine: Réseau
os: OPNsense 26.7 / Pi-hole v6 / Proxmox VE 9.3 / Tailscale
tags: [homelab, dns, unbound, pi-hole, tailscale, split-dns, home.arpa]
source: discussion Claude
statut: validée
créé: 2026-12-11
---

# Résoudre les noms home.arpa du lab

> [!info] Objectif
> Accéder aux machines du lab par leur nom (`pve.home.arpa`, `opnsense.home.arpa`, `pihole.home.arpa`) depuis le lab, la maison et l'extérieur (Tailscale), sans faire dépendre la navigation quotidienne du serveur.

## Contexte du lab

| Nom | Adresse | Rôle |
|---|---|---|
| `opnsense.home.arpa` | `10.10.10.1` | Pare-feu (MGMT) |
| `pve.home.arpa` | `10.10.10.2` | Proxmox (MGMT) |
| `pihole.home.arpa` | `10.10.20.10` | Pi-hole (SERVERS) |
| `pbs.home.arpa` | `10.10.10.3` | Proxmox Backup Server (MGMT) |

Chaîne de résolution :
- **Clients du lab** → Pi-hole → Unbound (OPNsense, enregistrements locaux)
- **PC / Pixel via Tailscale** → split DNS : seuls les noms `*.home.arpa` vont à Pi-hole, le reste reste sur le DNS habituel

> [!note] Pourquoi home.arpa
> Domaine réservé aux réseaux privés (RFC 8375), sans conflit possible avec Internet. À éviter : `.local` (réservé à mDNS) et les domaines inventés.

## Prérequis

- [[Installer Pi-hole dans un LXC Proxmox]]
- [[Accéder au lab à distance avec Tailscale sur OPNsense]] (route `10.10.10.0/24` et `10.10.20.0/24`)

## Étapes

### 1. Créer les noms dans Unbound (OPNsense)
**Services → Unbound DNS → Substitutions → +** (bouton à droite sous le tableau, dézoomer si besoin) :

| Hôte | Domaine | Type | Adresse IP | Add PTR record |
|---|---|---|---|---|
| `opnsense` | `home.arpa` | A | `10.10.10.1` | ✅ |
| `pve` | `home.arpa` | A | `10.10.10.2` | ✅ |
| `pihole` | `home.arpa` | A | `10.10.20.10` | ✅ |
| `pbs` | `home.arpa` | A | `10.10.10.3` | ✅ |

**Appliquer**. *Add PTR record* crée aussi la recherche inverse (IP → nom).

### 2. Redirection conditionnelle dans Pi-hole
Sans elle, Pi-hole ne transmet pas les recherches inverses des adresses privées.

Interface web → **Settings → DNS** (mode Expert) → **Conditional forwarding** : Enabled ✅, `10.0.0.0/8`, `10.10.20.1`, `home.arpa` → **+** → **Save & Apply**.

Équivalent en ligne de commande (depuis le shell de `pve`) :

```bash
pct enter 110
pihole-FTL --config dns.revServers '["true,10.0.0.0/8,10.10.20.1,home.arpa"]'
/usr/local/bin/pihole reloaddns
exit
```

### 3. Split DNS dans Tailscale
login.tailscale.com → **DNS → Nameservers → Add nameserver → Custom** :
- Nameserver : `10.10.20.10`
- **Restrict to domain (Split DNS)** : ✅ → `home.arpa`
- **Save**

> [!warning]
> Laisser **Override DNS servers** désactivé : sinon tout le DNS des appareils dépendrait du serveur.

Client Windows : icône Tailscale → Preferences → **Use Tailscale DNS settings** coché.

### 4. Autoriser MGMT dans le pare-feu Proxmox
Les connexions vers `pve.home.arpa` arrivent par OPNsense, depuis `10.10.10.0/24`.

**Datacenter → Firewall → Add** :

| Direction | Action | Source | Protocole | Dest. port | Commentaire |
|---|---|---|---|---|---|
| in | ACCEPT | `10.10.10.0/24` | tcp | `8006` | Web GUI depuis MGMT |
| in | ACCEPT | `10.10.10.0/24` | tcp | `22` | SSH depuis MGMT |

## Vérification

Dans Pi-hole (`pct enter 110`) :

```bash
dig @127.0.0.1 pve.home.arpa +short      # 10.10.10.2
dig @127.0.0.1 -x 10.10.10.1 +short      # OPNsense.home.arpa.
```

Depuis le PC (Tailscale connecté) :

```powershell
ping opnsense.home.arpa
Resolve-DnsName pve.home.arpa
```

Navigateur : **https://opnsense.home.arpa** et **https://pve.home.arpa:8006**.

## Captures de validation

> [!success] Preuves que la procédure a fonctionné

![[dns-01-substitutions.png]]
*Substitutions Unbound : opnsense, pve, pihole et pbs en `home.arpa`.*

![[dns-02-transfert-conditionnel.png]]
*Pi-hole transmet les requêtes `home.arpa` à Unbound : nom et résolution inverse fonctionnent.*

![[dns-03-split-dns.png]]
*DNS partagé Tailscale : seules les requêtes `home.arpa` sont envoyées à Pi-hole.*

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| Unbound répond, Pi-hole renvoie NXDOMAIN | Redirection conditionnelle absente | `pihole-FTL --config dns.revServers` doit afficher la règle |
| `nslookup` Windows échoue, `ping` réussit | `nslookup` ignore le split DNS de Tailscale | Tester avec `ping` ou `Resolve-DnsName` |
| `pct exec 110 -- pihole` : command not found | PATH minimal de `pct exec` | Chemin complet `/usr/local/bin/pihole` ou `pct enter 110` |
| `pve.home.arpa:8006` ne répond pas | Pare-feu Proxmox | Règle ACCEPT depuis `10.10.10.0/24` |
| Règle SSH sans effet | Port mis en *Source port* | Le 22 va dans **Dest. port** |

## Définitions

- **Unbound** : résolveur DNS d'OPNsense.
- **Substitution (host override)** : enregistrement DNS local créé manuellement.
- **Enregistrement A** : nom → adresse IPv4.
- **PTR / recherche inverse** : adresse IP → nom.
- **NXDOMAIN** : réponse DNS « ce nom n'existe pas ».
- **Redirection conditionnelle** : envoyer certaines requêtes (un domaine, une plage d'IP) à un serveur précis.
- **Split DNS** : n'utiliser un serveur DNS que pour certains domaines.
- **Port source / port de destination** : port d'où part la connexion (aléatoire) / port du service visé.

## Voir aussi

- [[Installer Pi-hole dans un LXC Proxmox]]
- [[Accéder au lab à distance avec Tailscale sur OPNsense]]
- [[Activer le pare-feu Proxmox sans perdre l'accès]]
