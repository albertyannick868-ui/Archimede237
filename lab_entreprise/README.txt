# Lab 1 — Architecture Réseau Multi-VLAN & Routage OSPF (Cisco Packet Tracer)

Projet de laboratoire réseau simulant une infrastructure d'entreprise composée d'un siège social segmenté en VLANs avec routage inter-VLAN (SVI sur commutateur multicouche) et d'une agence distante interconnectée via **OSPF**.

## 🎯 Objectifs techniques

* Segmenter le réseau local du siège en plusieurs VLANs avec liaisons **Trunk (802.1Q)** et ports d'accès.
* Mettre en œuvre le routage inter-VLAN via des interfaces virtuelles (**SVI**) et le routage IP sur commutateur de niveau 3.
* Déployer **OSPF** pour assurer l'échange de routes entre le commutateur de distribution, le routeur cœur et le routeur d'agence.
* Valider la connectivité bout en bout et documenter les configurations ainsi que les preuves de test.

## 🗺️ Architecture & Plan d'adressage IP

| Zone / Lien | Sous-réseau | Masque | Passerelle / IP clés | Rôle |
| :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** | `192.168.10.0/24` | `255.255.255.0` | `192.168.10.1` (SVI) | Segmentation VLAN 10 |
| **VLAN 20** | `192.168.20.0/24` | `255.255.255.0` | `192.168.20.1` (SVI) | Segmentation VLAN 20 |
| **VLAN 30** | `192.168.30.0/24` | `255.255.255.0` | `192.168.30.1` (SVI) | Segmentation VLAN 30 |
| **Lien Distribution <-> Cœur** | `10.0.10.0/30` | `255.255.255.252` | `10.0.10.2` (SW) / `10.0.10.1` (R1) | Liaison routée / transit |
| **Lien WAN Inter-sites** | `10.0.20.0/30` (ou `10.0.12.0/30`) | `255.255.255.252` | Routeurs Siège & Agence | Interconnexion OSPF |
| **LAN Agence** | `172.16.1.0/24` | `255.255.255.0` | `172.16.1.1` | Réseau local agence distante |

## 📁 Structure du dépôt

```text
lab-reseau-entreprise-ospf/
├── README.md
├── configs/
│   ├── R1-Core.txt
│   ├── R2-Agence1.txt
│   ├── SW1-Distribution.txt
│   └── SW2-Access.txt
├── topology/
│   ├── architecture.png
│   └── lab_entreprise.pkt
└── validation/
    ├── ping-tests.png
    └── ospf-neighbors.png