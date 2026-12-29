# TD 6 – Routage inter-VLAN, DHCP et relais

**Objectif :** faire communiquer des VLAN de deux façons (routeur avec sous-interfaces sur le site A, commutateur multicouche sur le site B) et distribuer les adresses avec DHCP.

![Topologie dans Cisco Packet Tracer](capture.png)

## La topologie

Deux sites indépendants :

- **Site A :** routeur 2911 (R1), commutateur 2960 (SW-A), 3 PC
- **Site B :** commutateur multicouche 3560 (MLS-B), commutateur 2960 (SW-B), serveur DHCP, 3 PC

## Adressage prévu

| VLAN | Nom | Site A | Site B |
|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | 192.168.110.0/24 |
| 20 | ETUDIANTS | 192.168.20.0/24 | 192.168.120.0/24 |
| 30 | INVITES | 192.168.30.0/24 | 192.168.130.0/24 |
| 50 | SERVEURS | – | 192.168.150.0/24 |
| 99 | NATIF-GESTION | 192.168.99.0/24 | 192.168.199.0/24 |

## Notions travaillées

- Router-on-a-stick (sous-interfaces dot1Q)
- Routage par interfaces VLAN sur un commutateur multicouche
- Serveur DHCP et échange DORA
- Relais DHCP avec `ip helper-address`

## Commandes pour vérifier

| Commande | Ce qu'elle montre |
|---|---|
| `show ip interface brief` (R1) | les sous-interfaces |
| `show ip dhcp binding` (R1) | les adresses distribuées |
| `show ip route` (MLS-B) | les réseaux routés |
| `ipconfig /all` (PC) | l'adresse reçue et le serveur DHCP |

## Ouvrir le projet

Télécharger [topologie.pkt](topologie.pkt), puis l'ouvrir avec Cisco Packet Tracer 9.0.

[← Retour à la liste des projets](../README.md)
