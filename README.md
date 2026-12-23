# VirtualNet — SAE 2.03

Laboratoire réseau virtuel [Kathará](https://www.kathara.org/) qui simule le réseau d'une entreprise découpé en quatre zones (serveurs, démo, personnel, clients) reliées par un routeur central.

## Prérequis

- [Kathará](https://github.com/KatharaFramework/Kathara) installé
- Docker (utilisé par Kathará comme moteur de virtualisation)

## Démarrage

```bash
# Lancer le laboratoire depuis la racine du projet
kathara lstart

# Ouvrir un terminal sur une machine
kathara connect pca

# Arrêter et nettoyer le laboratoire
kathara lclean
```

## Topologie

```
                              ┌────────┐
                              │   r    │  routeur central
                              └┬──┬──┬─┘
                 lien_rs       │  │  │       lien_rc
          ┌────────────────────┘  │  └────────────────────┐
          │                lien_rp│                       │
     ┌────┴───┐              ┌────┴───┐              ┌────┴───┐
     │  r_s   │              │  r_p   │              │  r_c   │
     └─┬────┬─┘              └────┬───┘              └────┬───┘
serveurs│    │lien_rd    personnel│                clients│
        │  ┌─┴──────┐             │                       │
   s_web   │  r_d   │         pca, pcb               pcc, pcd
           └───┬────┘                                (DHCP)
           demo│
     s_f, s_demo, s_admin
```

## Plan d'adressage

### Liens inter-routeurs

| Domaine   | Réseau        | Extrémités                      |
|-----------|---------------|---------------------------------|
| `lien_rs` | 10.0.2.0/30   | r `10.0.2.1` — r_s `10.0.2.2`   |
| `lien_rp` | 10.0.2.4/30   | r `10.0.2.5` — r_p `10.0.2.6`   |
| `lien_rc` | 10.0.2.8/30   | r `10.0.2.9` — r_c `10.0.2.10`  |
| `lien_rd` | 10.0.2.12/30  | r_s `10.0.2.13` — r_d `10.0.2.14` |

### Réseaux locaux

| Zone        | Domaine     | Réseau            | Passerelle         | Machines                                                       |
|-------------|-------------|-------------------|--------------------|----------------------------------------------------------------|
| Serveurs    | `serveurs`  | 10.0.0.0/24       | r_s `10.0.0.254`   | s_web `10.0.0.1`                                               |
| Démo        | `demo`      | 10.0.1.0/29       | r_d `10.0.1.4`     | s_f `10.0.1.1`, s_demo `10.0.1.2`, s_admin `10.0.1.3`          |
| Personnel   | `personnel` | 172.15.96.0/23    | r_p `172.15.97.254`| pca `172.15.96.1`, pcb `172.15.96.2`                           |
| Clients     | `clients`   | 172.15.100.0/22   | r_c `172.15.103.254`| pcc, pcd — adresses attribuées par DHCP                       |

## Structure du dépôt

| Fichier            | Rôle                                                          |
|--------------------|---------------------------------------------------------------|
| `lab.conf`         | Déclaration des machines et de leurs domaines de collision    |
| `*.startup`        | Script exécuté au démarrage de chaque machine (adressage IP)  |
| `shared/`          | Dossier partagé, monté sur `/shared` dans toutes les machines |

### Fichiers de `shared/`

- **`dhcpd.conf`** — configuration ISC DHCP pour la zone Clients : plage `172.15.100.1` – `172.15.101.194`, passerelle `172.15.103.254`, DNS `8.8.8.8`, bail de 600 s (max 7200 s).
- **`dnsmasq-dhcp.conf`** — même configuration pour `dnsmasq`, utilisée quand `isc-dhcp-server` est absent (c'est le cas de l'image `kathara/base`).
- **`index.html`** — page d'accueil du serveur web `s_web` (10.0.0.1), destinée à être consultée depuis la zone Clients avec `lynx`.
- **`sshd_config`** — configuration OpenSSH : port 22, authentification par mot de passe, connexion root interdite, SFTP activé, seul l'utilisateur `transfert` est autorisé.

## Services

| Machine | Service              | Détails                                                                 |
|---------|----------------------|-------------------------------------------------------------------------|
| `r_c`   | DHCP (zone Clients)  | `dhcpd` si installé, sinon `dnsmasq` ; écoute sur `eth1`                |
| `s_web` | HTTP (Apache)        | sert `shared/index.html` sur `http://10.0.0.1`                          |
| `s_f`   | SSH / SFTP (OpenSSH) | `10.0.1.1:22`, utilisateur `transfert`, mot de passe `transfert`        |

## Routage

Routage statique :

- `r` connaît toutes les zones : Serveurs, Démo et `lien_rd` via `r_s` ; Personnel via `r_p` ; Clients via `r_c`.
- `r_s` atteint la zone Démo via `r_d` et envoie le reste vers `r`.
- `r_p`, `r_c` et `r_d` ont une route par défaut vers le routeur en amont.
- Chaque poste et serveur a une route par défaut vers la passerelle de sa zone. Pour `pcc` et `pcd`, elle est fournie par DHCP.

## Tests rapides

```bash
# Depuis pca : joindre le serveur web et la zone Démo
ping 10.0.0.1
ping 10.0.1.3

# Depuis pcc : vérifier l'adresse reçue par DHCP
ip addr show eth0

# Depuis pcc : consulter le serveur web
curl http://10.0.0.1      # ou : links http://10.0.0.1 (lynx n'est pas dans kathara/base)

# Depuis n'importe quel poste : transfert de fichiers
sftp transfert@10.0.1.1
```

> Le mot de passe `transfert` est prévu pour le TP. Changez-le dans `s_f.startup` si besoin.
