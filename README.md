# Network Segmentation, DMZ & Bastion Host

**Projet de sécurité réseau – Master Cybersécurité des Réseaux et des Systèmes d'Information (CRSI)**

Implementation of a segmented enterprise network using Cisco Packet Tracer.

## 1. Présentation du projet

Ce projet consiste à sécuriser le réseau d'une entreprise fictive appelée **SocMar** en mettant en œuvre une architecture réseau segmentée.

L'objectif est de limiter les communications entre les différentes zones du réseau, protéger les serveurs internes et sécuriser l'administration des équipements.

## 2. Objectifs

- Segmenter le réseau à l'aide de VLAN.
- Configurer le routage inter-VLAN avec Router-on-a-Stick.
- Mettre en place une DMZ pour les services publics.
- Contrôler les flux réseau avec des ACL étendues.
- Sécuriser l'administration à distance avec SSH et un Bastion Host.
- Centraliser les journaux avec Syslog.
- Vérifier les règles de sécurité à travers des tests de connectivité.

## 3. Architecture réseau

L'architecture comprend les équipements suivants :

| Équipement | Fonction |
|---|---|
| R1 – Cisco 2911 | Routage inter-VLAN et filtrage ACL |
| SW1 – Cisco 2960 | Commutation du réseau interne |
| SW2 – Cisco 2960 | Commutation de la DMZ |
| ISP – Cisco 2911 | Simulation du réseau Internet |
| PC-ADMIN | Poste d'administration |
| PC-USER | Poste utilisateur |
| SRV-INT | Serveur interne et Syslog |
| SRV-DMZ | Serveur Web public |
| BASTION | Point d'accès sécurisé pour l'administration |
| PC-EXT | Poste externe simulant Internet |

## 4. Plan d'adressage IP

| Zone | Réseau | Passerelle |
|---|---|---|
| VLAN 10 – ADMIN | 192.168.10.0/24 | 192.168.10.1 |
| VLAN 20 – USERS | 192.168.20.0/24 | 192.168.20.1 |
| VLAN 30 – SERVERS | 192.168.30.0/24 | 192.168.30.1 |
| DMZ | 172.16.0.0/24 | 172.16.0.1 |
| Liaison R1–ISP | 203.0.113.0/30 | — |
| Réseau externe simulé | 198.51.100.0/24 | 198.51.100.1 |

### Adresses des machines

| Machine | Adresse IP |
|---|---|
| PC-ADMIN | 192.168.10.10 |
| PC-USER | 192.168.20.10 |
| SRV-INT | 192.168.30.10 |
| SRV-DMZ | 172.16.0.10 |
| BASTION | 172.16.0.20 |
| PC-EXT | 198.51.100.10 |

## 5. Technologies et configurations

### VLAN et segmentation

Trois VLAN sont configurés sur SW1 :

- VLAN 10 : ADMIN
- VLAN 20 : UTILISATEURS
- VLAN 30 : SERVEURS

Un lien trunk 802.1Q transporte les VLAN entre SW1 et R1.

### Routage inter-VLAN

La technique Router-on-a-Stick est utilisée sur R1 avec trois sous-interfaces :

- Gi0/0.10
- Gi0/0.20
- Gi0/0.30

### DMZ

La DMZ héberge deux équipements :

- SRV-DMZ : serveur Web accessible depuis le réseau externe.
- BASTION : point d'accès SSH pour l'administration.

### ACL – Contrôle des flux

Quatre ACL étendues sont prévues :

- `VLAN20_IN` : contrôle des communications des utilisateurs.
- `VLAN30_IN` : restriction des communications initiées par les serveurs.
- `DMZ_IN` : isolation de la DMZ par rapport au réseau interne, avec exception Syslog.
- `INTERNET_IN` : filtrage des accès provenant du réseau externe.

### Bastion Host et SSH

Le Bastion constitue un point d'accès intermédiaire pour l'administration du routeur R1.

Chemin d'administration :

`PC-EXT → SSH → BASTION → SSH → R1`

La configuration inclut SSH version 2, authentification locale et restriction des accès VTY.

### Syslog

Le serveur interne SRV-INT centralise les journaux des équipements réseau afin de faciliter la supervision et l'analyse des événements.

## 6. Politique de sécurité

| Source | Destination | Politique |
|---|---|---|
| ADMIN | Réseau interne | Accès autorisé |
| USERS | SRV-INT | HTTP uniquement |
| USERS | ADMIN | Accès initié interdit |
| USERS | DMZ / Internet | Accès autorisé |
| SERVERS | Autres réseaux | Initiation de connexions restreinte |
| Internet | SRV-DMZ | HTTP / HTTPS autorisés |
| Internet | BASTION | SSH autorisé |
| Internet | LAN | Accès initié interdit |
| DMZ | LAN | Accès initié interdit, exception Syslog définie |

## 7. Vérification et tests

Les tests de validation portent notamment sur :

- La connectivité entre les VLAN.
- L'accès HTTP au serveur interne.
- L'accès HTTP/HTTPS au serveur public.
- Le blocage des communications non autorisées.
- L'accès SSH au Bastion.
- L'administration de R1 via le Bastion.
- La réception des journaux Syslog.

Les résultats détaillés seront documentés dans le dossier `screenshots/`.

## 8. Outils utilisés

- Cisco Packet Tracer
- Cisco IOS CLI
- VLAN / IEEE 802.1Q
- Extended ACL
- SSH
- Syslog
- TCP/IP

## 9. Conclusion

Ce projet illustre l'importance de la segmentation réseau, du filtrage des communications et de la sécurisation de l'administration.

La combinaison des VLAN, de la DMZ, des ACL, du Bastion Host et de Syslog permet de mettre en place une architecture plus contrôlée et mieux segmentée.

---

**Projet réalisé dans le cadre du Master CRSI – Network Security.**
