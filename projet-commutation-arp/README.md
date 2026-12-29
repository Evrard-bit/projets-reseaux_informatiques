# TD 2 – Ethernet, commutation et ARP

**Objectif :** comprendre comment un commutateur apprend les adresses MAC, comment ARP relie adresses IP et MAC, et ce qui distingue un concentrateur d'un commutateur.

![Topologie dans Cisco Packet Tracer](capture.png)

## La topologie

- 1 routeur Cisco 2911 (R1) et 1 serveur
- 2 commutateurs Cisco 2960 (SW1, SW2)
- 1 concentrateur (hub)
- 6 PC : PC1 et PC2 sur SW1, PC3 et PC4 sur SW2, PC5 et PC6 sur le hub

## Adressage prévu

| Appareil | Adresse IP | Passerelle |
|---|---|---|
| R1 G0/0 | 192.168.1.1/24 | – |
| R1 G0/1 | 192.168.2.1/24 | – |
| Serveur | 192.168.2.10/24 | 192.168.2.1 |
| PC1 à PC6 | 192.168.1.11 à .16 | 192.168.1.1 |

## Notions travaillées

- Câbles droits et croisés
- Apprentissage de la table MAC
- Requêtes et réponses ARP
- Inondation et filtrage des trames
- Domaines de collision et de diffusion

## Commandes pour vérifier

| Commande | Ce qu'elle montre |
|---|---|
| `show mac address-table` (SW1, SW2) | les adresses apprises par port |
| `arp -a` (PC) | le cache ARP d'un PC |
| `show arp` (R1) | le cache ARP du routeur |
| `show interfaces FastEthernet0/24` (SW2) | le duplex et les collisions vers le hub |

## Ouvrir le projet

Télécharger [topologie.pkt](topologie.pkt), puis l'ouvrir avec Cisco Packet Tracer 9.0.

[← Retour à la liste des projets](../README.md)
