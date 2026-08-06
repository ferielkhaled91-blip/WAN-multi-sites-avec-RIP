# Réseau WAN multi-sites avec routage RIP

Simulation Cisco Packet Tracer d'un réseau WAN reliant 3 sites (routeurs) via le
protocole de routage dynamique **RIP**, avec accès à Internet et hébergement
d'un serveur web public.

## Topologie

![Topologie du réseau](topology.png)

- **Router1 – Router2 – Router3** : interconnectés en triangle, routage RIP
- Chaque site possède son propre switch + PC
- **Cloud0** simule Internet, relié à Router1
- **Web Serveur** hébergé côté Internet (accessible depuis les 3 sites)

## Plan d'adressage

| Device | Interface / IP |
|---|---|
| PC1 | 192.168.1.10 /24 |
| PC2 | 192.168.3.10 /24 |
| PC3 | 192.168.5.10 /24 |
| Router1 | 192.168.1.1, 209.165.200.1 /30, 192.168.2.1 |
| Router2 | 192.168.2.2, 192.168.3.1, 192.168.4.1 |
| Router3 | 192.168.4.2, 192.168.5.1 |
| Web Serveur | 64.100.0.10 /24 |

## Ce que démontre ce projet

- Configuration du protocole de routage **RIP** sur 3 routeurs
- Connectivité de bout en bout entre 3 réseaux locaux distants
- Accès Internet simulé + hébergement d'un service web
- Adressage IP structuré par site (192.168.x.0/24)

## Fichiers

- `projet-14-wan-rip.pkt` — fichier Packet Tracer original (ouvrir avec Cisco Packet Tracer)
- `topology.png` — schéma de la topologie
