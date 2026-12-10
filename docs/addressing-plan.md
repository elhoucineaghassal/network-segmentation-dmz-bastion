
# Plan d'adressage IP – SocMar

## 1. Réseaux et sous-réseaux

| Zone | VLAN | Adresse réseau | Masque | Passerelle |
|---|---:|---|---|---|
| ADMIN | 10 | 192.168.10.0 | /24 | 192.168.10.1 |
| USERS | 20 | 192.168.20.0 | /24 | 192.168.20.1 |
| SERVERS | 30 | 192.168.30.0 | /24 | 192.168.30.1 |
| DMZ | — | 172.16.0.0 | /24 | 172.16.0.1 |
| Liaison R1–ISP | — | 203.0.113.0 | /30 | — |
| Réseau externe | — | 198.51.100.0 | /24 | 198.51.100.1 |

## 2. Adressage des équipements

| Équipement | Interface | Adresse IP | Passerelle |
|---|---|---|---|
| PC-ADMIN | Fa0 | 192.168.10.10/24 | 192.168.10.1 |
| PC-USER | Fa0 | 192.168.20.10/24 | 192.168.20.1 |
| SRV-INT | Fa0 | 192.168.30.10/24 | 192.168.30.1 |
| SRV-DMZ | Fa0 | 172.16.0.10/24 | 172.16.0.1 |
| BASTION | Gi0/0 | 172.16.0.20/24 | 172.16.0.1 |
| PC-EXT | Fa0 | 198.51.100.10/24 | 198.51.100.1 |

## 3. Interfaces du routeur R1

| Interface | Adresse IP | Fonction |
|---|---|---|
| Gi0/0.10 | 192.168.10.1/24 | Gateway VLAN 10 |
| Gi0/0.20 | 192.168.20.1/24 | Gateway VLAN 20 |
| Gi0/0.30 | 192.168.30.1/24 | Gateway VLAN 30 |
| Gi0/1 | 172.16.0.1/24 | Connexion DMZ |
| Gi0/2 | 203.0.113.2/30 | Connexion ISP |

## 4. Interfaces du routeur ISP

| Interface | Adresse IP | Fonction |
|---|---|---|
| Gi0/0 | 203.0.113.1/30 | Liaison vers R1 |
| Gi0/1 | 198.51.100.1/24 | Réseau externe |

## 5. Routage statique

### Sur R1

Route par défaut vers ISP :

`ip route 0.0.0.0 0.0.0.0 203.0.113.1`

### Sur ISP

Route vers la DMZ :

`ip route 172.16.0.0 255.255.255.0 203.0.113.2`

Route vers les réseaux internes :

`ip route 192.168.0.0 255.255.0.0 203.0.113.2`

## 6. Services réseau

| Service | Équipement | Protocole / Port |
|---|---|---|
| Intranet | SRV-INT | HTTP / TCP 80 |
| Site public | SRV-DMZ | HTTP / TCP 80 |
| Site sécurisé | SRV-DMZ | HTTPS / TCP 443 |
| Administration | BASTION | SSH / TCP 22 |
| Journalisation | SRV-INT | Syslog / UDP 514 |

## 7. Remarque

Les réseaux 203.0.113.0/30 et 198.51.100.0/24 sont utilisés pour la simulation du WAN dans le laboratoire.

Ce plan d'adressage décrit la configuration prévue pour la topologie Cisco Packet Tracer.
