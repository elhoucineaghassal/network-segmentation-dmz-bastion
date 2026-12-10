

# Architecture réseau – SocMar

## 1. Vue générale

Le réseau de l'entreprise SocMar est organisé autour d'un routeur principal R1 qui assure le routage inter-VLAN et le filtrage des communications.

L'architecture est composée de trois zones principales :

- LAN : réseau interne de l'entreprise.
- DMZ : zone hébergeant les services accessibles depuis l'extérieur.
- WAN : réseau externe simulé par un routeur ISP.

## 2. Zone LAN

Le réseau interne est connecté au switch SW1.

Il est segmenté en trois VLAN :

| VLAN | Nom | Réseau |
|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 |
| 20 | USERS | 192.168.20.0/24 |
| 30 | SERVERS | 192.168.30.0/24 |

Le lien entre SW1 et R1 fonctionne en mode trunk 802.1Q.

Le routage inter-VLAN est assuré par les sous-interfaces de R1 selon la technique Router-on-a-Stick.

## 3. Zone DMZ

La DMZ utilise le réseau 172.16.0.0/24.

Elle contient :

- SRV-DMZ : serveur Web public accessible en HTTP et HTTPS.
- BASTION : point d'accès intermédiaire pour l'administration sécurisée.

La DMZ est connectée à l'interface GigabitEthernet 0/1 de R1.

## 4. Zone WAN

Le réseau WAN est simulé à l'aide du routeur ISP.

| Équipement | Interface | Adresse IP |
|---|---|---|
| R1 | Gi0/2 | 203.0.113.2/30 |
| ISP | Gi0/0 | 203.0.113.1/30 |
| ISP | Gi0/1 | 198.51.100.1/24 |
| PC-EXT | Fa0 | 198.51.100.10/24 |

PC-EXT représente un utilisateur externe.

## 5. Rôle du routeur R1

R1 assure :

- Le routage inter-VLAN.
- La connexion entre LAN, DMZ et WAN.
- L'application des ACL étendues.
- Le contrôle des flux entrants sur ses interfaces.

## 6. Flux d'administration

L'administration distante suit le chemin suivant :

PC-EXT → ISP → R1 → DMZ → BASTION → R1

Le Bastion sert de point de passage pour accéder à l'équipement réseau via SSH.

## 7. Objectif de sécurité

L'architecture vise à :

- Isoler les utilisateurs, l'administration et les serveurs.
- Limiter les communications entre les différentes zones.
- Protéger le réseau interne contre les accès externes non autorisés.
- Sécuriser l'administration à distance.
- Centraliser les journaux avec Syslog.

## 8. Limites de la simulation

Le réseau Internet est simulé dans Cisco Packet Tracer. Le projet utilise des routes statiques et ne met pas en œuvre de NAT/PAT.

Les résultats de sécurité doivent être confirmés par les tests de connectivité dans Packet Tracer.
