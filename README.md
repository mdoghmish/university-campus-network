# University Campus Network Design

CSAI 252, Introduction to Computer Networks, Fall 2026
Zewail City of Science and Technology

A simplified university campus network designed in Cisco Packet Tracer.

![Topology](topology.png)

## Architecture

- 4 faculties: Engineering, Computer Science, Business, Science
- Each faculty: 2 floors, 2 labs per floor, 2 PCs per lab
- Scientific Computation Center: 3 servers on one switch
- 32 PCs, 29 switches, 3 routers, 1 server simulating the Internet

| Router | Role |
|---|---|
| Router 0 | Main router, Computation Center gateway |
| Router 1 | Engineering and Computer Science |
| Router 2 | Business and Science |

## IP Addressing (from 172.16.0.0/16)

| Network | Purpose | Gateway | VLAN |
|---|---|---|---|
| 172.16.4.0/29 | Engineering, Lab 1 | 172.16.4.1 | 10 |
| 172.16.4.8/29 | Engineering, Lab 2 | 172.16.4.9 | 20 |
| 172.16.3.0/29 | Computer Science, Lab 1 | 172.16.3.1 | 10 |
| 172.16.3.8/29 | Computer Science, Lab 2 | 172.16.3.9 | 20 |
| 172.16.2.0/29 | Business, Lab 1 | 172.16.2.1 | 10 |
| 172.16.2.8/29 | Business, Lab 2 | 172.16.2.9 | 20 |
| 172.16.1.0/29 | Science, Lab 1 | 172.16.1.1 | 10 |
| 172.16.1.8/29 | Science, Lab 2 | 172.16.1.9 | 20 |
| 172.16.5.0/29 | Computation Center | | |
| 172.16.255.0/30 | Router 0 (.1) to Router 1 (.2) | | |
| 172.16.255.4/30 | Router 0 (.5) to Router 2 (.6) | | |

| 203.0.113.0/30 | Router 0 (.1) to Internet server (.2) | | |

## VLANs and Routing

- VLAN 10 for Lab 1 and VLAN 20 for Lab 2 in every faculty
- Trunk links carry VLANs 10 and 20
- Inter-VLAN routing with 802.1Q router subinterfaces
- OSPF process 1, single area (area 0)
- Internet access through a default route on Router 0, advertised by OSPF

## How to Run

Open the `.pkt` file in Cisco Packet Tracer.

## Team

- Mahmoud Wael
- Wael Doghmish
- Ahmed Ramy
- Mostafa Atef
- Faisal
- mohamed
- jana
  

Supervisor: Prof. Heba Abdelatty
