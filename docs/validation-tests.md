
# Tests de validation – SocMar

## 1. Objectif

Cette phase permet de vérifier le fonctionnement du routage, l'accessibilité des services et l'application des règles de filtrage ACL.

Les résultats ci-dessous représentent les résultats attendus selon la politique de sécurité du TP. Ils doivent être confirmés dans Cisco Packet Tracer.

## 2. Tests du réseau interne

| Source | Destination | Test | Résultat attendu |
|---|---|---|---|
| PC-ADMIN | PC-USER | Ping | Success |
| PC-ADMIN | SRV-INT | Ping | Success |
| PC-USER | SRV-INT | Ping | Fail |
| PC-USER | SRV-INT | HTTP | Success |
| PC-USER | PC-ADMIN | Ping | Fail |
| PC-USER | SRV-DMZ | HTTP | Success |
| PC-USER | PC-EXT | Ping | Success |

## 3. Tests depuis le réseau externe

| Source | Destination | Test | Résultat attendu |
|---|---|---|---|
| PC-EXT | SRV-DMZ | HTTP | Success |
| PC-EXT | SRV-DMZ | Ping | Success |
| PC-EXT | SRV-INT | Ping | Fail |
| PC-EXT | PC-ADMIN | Ping | Fail |
| PC-EXT | BASTION | Ping | Fail |
| PC-EXT | BASTION | SSH | Success |
| PC-EXT | R1 | SSH direct | Fail |

## 4. Tests d'administration et DMZ

| Source | Destination | Test | Résultat attendu |
|---|---|---|---|
| BASTION | R1 | SSH | Success |
| PC-ADMIN | R1 | SSH | Fail |
| SRV-DMZ | SRV-INT | Ping | Fail |
| SRV-DMZ | PC-EXT | Ping | Success |

## 5. Commandes de vérification

### Connectivité

```bash
ping 192.168.30.10
ping 172.16.0.10
ping 198.51.100.10
```

### Routage

```bash
show ip route
show ip interface brief
```

### ACL

```bash
show access-lists
show ip interface gigabitEthernet 0/0.20
show ip interface gigabitEthernet 0/0.30
show ip interface gigabitEthernet 0/1
show ip interface gigabitEthernet 0/2
```

### SSH

```bash
show ip ssh
show login
```

## 6. Analyse des résultats

Un test réussi confirme que le flux autorisé est fonctionnel.

Un test bloqué confirme le comportement attendu de la règle de filtrage, à condition que la connectivité de base et le routage soient correctement configurés.

Les résultats réels et les captures d'écran seront ajoutés après validation de la topologie dans Cisco Packet Tracer.

## 7. Remarque

Le premier Ping peut parfois échouer à cause de la résolution ARP. Il est recommandé de répéter le test avant de conclure à un problème de connectivité.

Les résultats doivent être vérifiés sur la configuration réellement appliquée, et non uniquement sur les fichiers de documentation.
