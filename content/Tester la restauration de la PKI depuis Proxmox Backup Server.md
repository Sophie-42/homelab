---
type: procédure
domaine: PKI, sauvegarde
os: Proxmox VE 9.3, Proxmox Backup Server, Debian (CT 120)
tags: [procédure, homelab, pki, step-ca, pbs, restauration, pra]
source: discussion avec Claude (23/12/2026), test réalisé sur le lab
statut: validée
créé: 2026-12-23
---

# Tester la restauration de la PKI depuis Proxmox Backup Server

> [!info] Objectif
> Prouver que la PKI (step-ca, CT 120) peut être **reconstruite à partir de sa sauvegarde** : restaurer la sauvegarde de la nuit dans un clone isolé, vérifier que la CA redémarre seule et qu'il s'agit bien de **la même autorité**, puis supprimer le clone. « Une sauvegarde non testée n'est pas une sauvegarde. »

## Contexte du lab

| Élément | Valeur |
|---|---|
| PKI | step-ca dans le conteneur `pki` (CT 120), `10.10.20.12`, répertoire `/etc/step-ca` |
| Sauvegarde | Proxmox Backup Server (VM 101), tâche nocturne à 02:00, **chiffrée**, tous les invités sauf 101 et 900 |
| Rétention | 7 quotidiennes + 4 hebdomadaires |
| Clone de test | CT **920** `pki-test`, **sans carte réseau**, supprimé après le test |
| Empreinte de la racine | `F9:D8:0A:8A:…:AA:94:EB` (Homelab Sophie CA Root CA) |

## Ce qui protège la PKI (vue d'ensemble)

| Élément | Où il est sauvegardé | Pourquoi |
|---|---|---|
| Clé privée **racine** | **Hors ligne**, coffre KeePassXC sur 2 clés USB (une à la maison, une hors site) | Elle ne sert qu'à recréer une intermédiaire : elle ne doit jamais être sur le serveur, donc ni dans PBS |
| Clé **intermédiaire** + `password.txt` | Dans le CT 120 → sauvegarde PBS chiffrée | Nécessaires pour que la CA signe et redémarre seule |
| `config/ca.json`, certificats, `db/` (certificats émis) | Dans le CT 120 → sauvegarde PBS chiffrée | Configuration et historique de la CA |
| Clé de chiffrement PBS | Sur pve + copie dans le coffre | Sans elle, les sauvegardes chiffrées sont illisibles |

> [!warning] Point clé
> Une sauvegarde chiffrée dont on a perdu la clé ne vaut rien. La clé de chiffrement PBS doit être dans le coffre **en dehors** du serveur : si pve disparaît, c'est elle (avec la clé racine) qui permet de tout reconstruire.

## Prérequis
- [[Créer une PKI interne avec step-ca]] (CT 120 opérationnel)
- [[Installer Proxmox Backup Server et automatiser les sauvegardes]] (tâche nocturne active)

## Étapes

### 1. Repérer la sauvegarde et le stockage
🔧 pve :
```bash
pvesm list pbs --content backup | grep ct/120
pvesm status
```
- La première commande liste les sauvegardes du CT 120 dans PBS : **7 sauvegardes nocturnes** (du 17 au 23/12), la rétention fonctionne.
- La seconde liste les stockages : le clone sera créé sur `local-lvm`.

### 2. Restaurer dans un clone isolé
🔧 pve :
```bash
pct restore 920 pbs:backup/ct/120/2026-12-23T01:00:33Z --storage local-lvm --unique 1
pct set 920 --delete net0 --onboot 0 --hostname pki-test
pct config 920
```

| Option | Pourquoi |
|---|---|
| `920` | Nouveau numéro : on ne touche jamais à l'original pendant un test |
| `--unique 1` | Nouvelle adresse MAC, pour ne pas copier celle de la vraie PKI |
| `--delete net0` | **Retire la carte réseau** : le clone ne peut pas répondre à la place de la vraie PKI en `10.10.20.12` |
| `--onboot 0` | Le clone ne démarrera pas tout seul au prochain redémarrage de pve |
| `--hostname pki-test` | Le distingue de l'original dans les journaux |

PBS déchiffre automatiquement avec la clé enregistrée sur pve (`Using encryption key…`, empreinte de clé affichée).

![[pki-restau-01-restauration.png]]
*790 Mo déchiffrés et restaurés en 6,2 s ; la configuration ne contient plus de `net0`.*

### 3. Démarrer et vérifier
🔧 pve :
```bash
pct start 920; sleep 5
pct exec 920 -- systemctl is-active step-ca
pct exec 920 -- journalctl -u step-ca -n 5 --no-pager
pct exec 920 -- ls /etc/step-ca/secrets
pct exec 920 -- step certificate fingerprint /etc/step-ca/certs/root_ca.crt
```

| Vérification | Attendu | Ce que ça prouve |
|---|---|---|
| `systemctl is-active` | `active` | step-ca redémarre **sans intervention** |
| Journal | `Serving HTTPS on :443` | La clé intermédiaire a été **déverrouillée** par `password.txt` : la CA peut signer |
| `ls secrets` | `intermediate_ca_key` seulement | La clé racine **n'est pas** dans la sauvegarde (voulu) |
| Empreinte | `f9d80a8a…aa94eb` | C'est bien **la même autorité** : tous les appareils qui font confiance à la racine continueront de faire confiance |

![[pki-restau-02-verifications.png]]
*step-ca actif, HTTPS servi, seule la clé intermédiaire présente, empreinte identique à la racine du lab.*

### 4. Supprimer le clone
🔧 pve :
```bash
pct stop 920
pct destroy 920 --purge
pct list
pct exec 120 -- systemctl is-active step-ca
```
- `--purge` retire aussi le clone des configurations (tâche de sauvegarde…).
- La dernière ligne confirme que la **vraie PKI** n'a pas été touchée.

![[pki-restau-03-suppression.png]]
*Disque du clone supprimé, CT 120 toujours `running`, step-ca `active`.*

## Résultat et enseignements

| Indicateur | Valeur mesurée |
|---|---|
| Durée de restauration (données) | **6,2 s** pour 790 Mo |
| Durée totale du test | quelques minutes |
| Perte de données maximale (RPO) | jusqu'à **24 h** (sauvegarde quotidienne à 02:00) |

- **RPO** : la sauvegarde restaurée date de 02:00. Ce que la CA a enregistré ensuite (renouvellement, nouvelle clé de Pi-hole, révocation du test du 23/12) **n'est pas** dans le clone. En cas de vraie restauration, les certificats déjà installés restent valides (ils sont stockés sur chaque serveur) ; seul l'historique récent de la base est perdu.
- **En contexte professionnel**, on ferait ce test à intervalle régulier (par exemple chaque trimestre), on le consignerait dans le PRA, et on garderait une copie hors site des sauvegardes (règle 3-2-1).

## RPO, RTO et PRA : les trois notions en un tableau

| | **RPO** | **RTO** | **PRA** |
|---|---|---|---|
| Nom complet | *Recovery Point Objective* (objectif de point de reprise) | *Recovery Time Objective* (objectif de temps de reprise) | Plan de reprise d'activité |
| La question | **Combien de données** puis-je perdre ? | **Combien de temps** le service peut-il rester arrêté ? | **Comment** redémarrer après un sinistre ? |
| Nature | Une durée, regardée **vers le passé** (depuis la dernière sauvegarde) | Une durée, regardée **vers l'avenir** (jusqu'au retour du service) | Un **document** : procédures, rôles, ordre de redémarrage, contacts |
| Ce qui le fixe | La **fréquence** des sauvegardes | La **rapidité** de la restauration et de la remise en route | Les besoins de l'organisation (services critiques d'abord) |
| Dans mon lab (PKI) | **24 h** : sauvegarde chaque nuit à 02:00 | Mesuré : **6,2 s** pour restaurer les données, quelques minutes en tout (restauration + démarrage + vérifications) | Les fiches du wiki : cette fiche + le scénario « pve perdu » ci-dessous |
| Pour l'améliorer | Sauvegarder plus souvent (toutes les 6 h → RPO de 6 h) | Procédure écrite et testée, stockage rapide, restauration déjà répétée | Le tester régulièrement et le tenir à jour |
| Comment on le prouve | Les dates des sauvegardes dans PBS | Un **test de restauration chronométré** (celui de cette fiche) | Un exercice de reprise réalisé et consigné |

> [!tip] Pour s'en souvenir
> **RPO = Point** dans le passé (les données perdues). **RTO = Temps** d'arrêt (l'attente). Le **PRA** est le mode d'emploi qui permet de tenir ces deux objectifs.

## Scénario « pve perdu » (pour mémoire)
1. Réinstaller Proxmox VE, puis PBS ou rattacher le disque de sauvegarde.
2. Réimporter la **clé de chiffrement PBS** depuis le coffre.
3. Restaurer le CT 120 comme à l'étape 2, **avec** sa carte réseau.
4. Si le CT 120 est irrécupérable : recréer une intermédiaire à partir de la **clé racine** du coffre.

## Dépannage

| Symptôme | Cause probable | Solution |
|---|---|---|
| `restore failed: … encryption key` | Clé de chiffrement PBS absente de pve | La réimporter depuis la pièce jointe KeePassXC (Datacenter → Storage → `pbs` → Edit → onglet **Encryption**) |
| step-ca `failed` dans le clone | `password.txt` absent ou mauvais droits | Vérifier `ls -l /etc/step-ca/password.txt` (`step:step`, `600`) |
| Conflit d'adresse IP pendant le test | Clone démarré avec sa carte réseau | Toujours `--delete net0` avant `pct start` |
| L'interface montre encore le CT 920 | Affichage pas rafraîchi | Recharger la page de Proxmox |

## Définitions
- **Restauration** : reconstruction d'un système à partir d'une sauvegarde.
- **Clone isolé** : copie restaurée sans accès réseau, pour tester sans risque pour la production.
- **RPO** (*Recovery Point Objective*, « objectif de point de reprise ») : la **perte de données maximale acceptable**, exprimée en temps. C'est l'écart entre le moment de la dernière sauvegarde et le moment de la panne.
  - *Exemple* : la sauvegarde tourne chaque nuit à 02:00. Si la PKI tombe à 21:00, on restaure la sauvegarde de 02:00 : on perd 19 h d'activité. Au pire (panne juste avant 02:00), on perd presque 24 h : le **RPO est donc de 24 h**.
  - *Pour le réduire* : sauvegarder plus souvent (toutes les 6 h → RPO de 6 h). Le prix : plus de stockage et de charge.
  - *À ne pas confondre avec le RTO* : le RPO répond à « **combien de données** je peux perdre ? », le RTO à « **combien de temps** le service peut rester arrêté ? ».
- **RTO** (*Recovery Time Objective*) : durée maximale acceptable pour remettre un service en route.
- **PRA** (plan de reprise d'activité) : procédure écrite pour redémarrer les services après un sinistre.
- **Empreinte (fingerprint)** : condensé unique d'un certificat ; deux empreintes identiques = même certificat.
- **`--purge`** : option de `pct destroy` qui retire aussi le conteneur des tâches et configurations qui le citaient.

## Voir aussi
- [[Créer une PKI interne avec step-ca]]
- [[Installer Proxmox Backup Server et automatiser les sauvegardes]]
- [[Tester l'expiration, le renouvellement et la révocation d'un certificat ACME]]
