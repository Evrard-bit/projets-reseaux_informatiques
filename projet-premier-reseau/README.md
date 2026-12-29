# TD 1 – Premier réseau et encapsulation

**Objectif :** construire deux réseaux locaux reliés par un routeur, les configurer, les tester avec `ping` et observer l'encapsulation des données.

![Topologie dans Cisco Packet Tracer](capture.png)

## La topologie

- 1 routeur Cisco 2911 (R1)
- 2 commutateurs Cisco 2960 (SW1, SW2)
- 5 PC : PC1 à PC3 sur SW1, PC4 et PC5 sur SW2

## Adressage prévu

| Appareil | Adresse IP | Passerelle |
|---|---|---|
| R1 G0/0 | 192.168.10.1/24 | – |
| R1 G0/1 | 192.168.20.1/24 | – |
| PC1 à PC3 | 192.168.10.11 à .13 | 192.168.10.1 |
| PC4 et PC5 | 192.168.20.11 et .12 | 192.168.20.1 |

## Notions travaillées

- Choix des câbles et des ports
- Configuration d'un routeur en ligne de commande
- Rôle de la passerelle
- Encapsulation en mode Simulation (ARP, ICMP)

## Commandes pour vérifier

| Commande | Ce qu'elle montre |
|---|---|
| `show ip interface brief` (R1) | l'état des interfaces |
| `ping 192.168.20.11` (PC1) | la communication entre les deux réseaux |
| `arp -a` (PC1) | les adresses MAC connues |
| `show mac address-table` (SW1) | les adresses apprises par port |

## Ouvrir le projet

Télécharger [topologie.pkt](topologie.pkt), puis l'ouvrir avec Cisco Packet Tracer 9.0.

[← Retour à la liste des projets](../README.md)
