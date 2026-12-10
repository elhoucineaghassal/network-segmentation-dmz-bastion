
# Politique de sécurité réseau – SocMar

## 1. Objectif

Cette politique définit les règles de communication entre les différentes zones du réseau SocMar.

L'objectif est de limiter les accès non autorisés et d'appliquer le principe du moindre privilège.

## 2. Règles d'accès

| Source | Destination | Service / Protocole | Décision |
|---|---|---|---|
| ADMIN | Réseau interne | Selon la politique du TP | Autorisé |
| USERS | SRV-INT | HTTP – TCP/80 | Autorisé |
| USERS | ADMIN | Autres communications | Refusé |
| USERS | SERVERS | Autres communications | Refusé |
| USERS | DMZ | IP | Autorisé |
| USERS | Internet | IP | Autorisé |
| SERVERS | Autres réseaux | TCP established / ICMP echo-reply | Autorisé selon ACL |
| SERVERS | Autres réseaux | Autres connexions initiées | Refusé |
| Internet | SRV-DMZ | HTTP – TCP/80 | Autorisé |
| Internet | SRV-DMZ | HTTPS – TCP/443 | Autorisé |
| Internet | SRV-DMZ | ICMP Echo Request | Autorisé |
| Internet | BASTION | SSH – TCP/22 | Autorisé |
| Internet | LAN | Connexions non sollicitées | Refusé |
| DMZ | LAN | Connexions non sollicitées | Refusé |
| BASTION | SRV-INT | Syslog – UDP/514 | Autorisé |

## 3. Politique par zone

### VLAN 10 – ADMIN

Le réseau d'administration est réservé aux opérations administratives.

Les communications depuis cette zone sont autorisées selon les règles définies dans le TP.

### VLAN 20 – USERS

Les utilisateurs peuvent :

- Accéder à l'Intranet via HTTP.
- Accéder aux services de la DMZ.
- Accéder au réseau externe.

Les accès vers ADMIN et les autres services internes sont restreints.

### VLAN 30 – SERVERS

Les serveurs ne doivent pas initier librement des connexions vers les autres réseaux.

L'ACL autorise certains paquets TCP avec les flags ACK/RST ainsi que les ICMP Echo Replies.

### DMZ

La DMZ héberge les services accessibles depuis l'extérieur.

Les communications initiées vers le LAN sont bloquées, avec une exception pour l'envoi des journaux Syslog depuis le Bastion vers SRV-INT.

### Internet

Les accès externes sont limités aux services publics :

- HTTP vers SRV-DMZ.
- HTTPS vers SRV-DMZ.
- SSH vers BASTION.
- ICMP Echo vers SRV-DMZ.

Les autres communications entrantes sont refusées par l'ACL.

## 4. Administration sécurisée

L'administration de R1 doit passer par le Bastion Host.

Chemin prévu :

PC-EXT → BASTION → R1

Les connexions administratives utilisent SSH version 2.

L'accès aux lignes VTY de R1 est limité à l'adresse IP du Bastion : 172.16.0.20.

## 5. Journalisation

Les journaux du Bastion sont envoyés vers le serveur Syslog interne :

- Serveur : SRV-INT
- Adresse IP : 192.168.30.10
- Protocole : UDP
- Port : 514

Cette centralisation facilite la supervision et l'analyse des événements.

## 6. Limites techniques

- Les ACL classiques ne réalisent pas une inspection Stateful complète.
- Le mot-clé `established` vérifie les flags TCP ACK ou RST.
- La configuration dépend des fonctionnalités prises en charge par l'IOS simulé dans Packet Tracer.
- Les règles doivent être validées par des tests réels dans la topologie.
