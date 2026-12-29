# TD 3 – VLAN, trunks, Spanning Tree et EtherChannel

**Objectif :** séparer un réseau en VLAN sur trois commutateurs reliés en triangle, gérer la boucle avec Spanning Tree et regrouper deux liens.

![Topologie dans Cisco Packet Tracer](capture.png)

## La topologie

- 3 commutateurs Cisco 2960 (SW1, SW2, SW3) reliés en triangle
- un double lien entre SW2 et SW3
- 6 PC : un étudiant (E) et un enseignant (P) par commutateur

## Adressage prévu

| VLAN | Nom | Ports | Réseau |
|---|---|---|---|
| 10 | ETUDIANTS | Fa0/1 à 10 | 192.168.10.0/24 |
| 20 | ENSEIGNANTS | Fa0/11 à 20 | 192.168.20.0/24 |
| 99 | GESTION (natif) | interfaces VLAN | 192.168.99.0/24 |

## Notions travaillées

- Ports d'accès et trunks 802.1Q
- Isolation entre VLAN
- Choix du pont racine avec Spanning Tree
- PortFast et BPDU Guard
- EtherChannel LACP

## Commandes pour vérifier

| Commande | Ce qu'elle montre |
|---|---|
| `show vlan brief` | les VLAN et leurs ports |
| `show interfaces trunk` | les trunks et les VLAN autorisés |
| `show spanning-tree vlan 10` | le pont racine et les ports bloqués |
| `show etherchannel summary` | l'état du lien agrégé |

## Ouvrir le projet

Télécharger [topologie.pkt](topologie.pkt), puis l'ouvrir avec Cisco Packet Tracer 9.0.

[← Retour à la liste des projets](../README.md)
