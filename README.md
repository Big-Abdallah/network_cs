# network_cs
 
Cisco Packet Tracer labs for the **Computer Networking** course (Third Year, Information Technology Department, Faculty of Computers and Information, Mansoura University). The repo contains the step-by-step section labs, three standalone practice tasks, and the final practical project (Project C).
 
## Requirements
 
- [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) (open the `.pkt` files with it)
 
## Repository structure
 
```
network_cs/
├── sections/
│   ├── 1_peer_to_peer.pkt
│   ├── 2_hup_connection.pkt
│   ├── 3_switch_connection.pkt
│   ├── 4_client_server&DHCP.pkt
│   └── 5_router_connection.pkt
├── project/
│   ├── Network_team_Practical_Abdallah.pdf
│   └── project_fixed.pkt
├── Vlsm_task.pkt
├── server_task.pkt
└── Static-Routes-failover.pkt
```
 
## Section labs (`sections/`)
 
Progressive labs, from the simplest topology to routed networks:
 
| File | Topic |
|------|-------|
| `1_peer_to_peer.pkt` | Peer-to-peer connection between two PCs |
| `2_hup_connection.pkt` | Hub-based network |
| `3_switch_connection.pkt` | Switch-based network |
| `4_client_server&DHCP.pkt` | Client/server setup with DHCP |
| `5_router_connection.pkt` | Connecting networks through routers |
 
## Practice tasks (root)
 
| File | Topic |
|------|-------|
| `Vlsm_task.pkt` | VLSM subnetting task |
| `server_task.pkt` | Server configuration task |
| `Static-Routes-failover.pkt` | Static routing with failover |
 
## Final project: Project C (`project/`)
 
- `Network_team_Practical_Abdallah.pdf` — project brief and subnetting/addressing solution
- `project_fixed.pkt` — the Packet Tracer implementation
 
### Description
 
Four routers (Router0 – Router3) connected in a chain over serial links, with Router0 connected to the ISP router. Each router serves one LAN, and the server sits on the Router3 LAN.
 
**Requirements:** subnetting of `192.168.5.0`, OSPF, a default route toward the ISP, DHCP on each router, and FTP, Email, HTTP and DNS services on the server.
 
### Topology
 
```
ISP ── R0 ── R1 ── R2 ── R3
       │     │     │     │
      LAN0  LAN1  LAN2  LAN3 (Server)
```
 
### Subnetting (VLSM)
 
LANs use `/29` (6 hosts) and WAN serial links use `/30` (2 hosts).
 
| Subnet | Network ID | Subnet Mask | Wildcard | Usable Hosts | Broadcast |
|--------|-----------|-------------|----------|--------------|-----------|
| LAN0 (Router0) | 192.168.5.0 /29 | 255.255.255.248 | 0.0.0.7 | .1 – .6 | .7 |
| LAN1 (Router1) | 192.168.5.8 /29 | 255.255.255.248 | 0.0.0.7 | .9 – .14 | .15 |
| LAN2 (Router2) | 192.168.5.16 /29 | 255.255.255.248 | 0.0.0.7 | .17 – .22 | .23 |
| LAN3 (Router3) | 192.168.5.24 /29 | 255.255.255.248 | 0.0.0.7 | .25 – .30 | .31 |
| ISP – R0 | 192.168.5.32 /30 | 255.255.255.252 | 0.0.0.3 | .33 – .34 | .35 |
| R0 – R1 | 192.168.5.36 /30 | 255.255.255.252 | 0.0.0.3 | .37 – .38 | .39 |
| R1 – R2 | 192.168.5.40 /30 | 255.255.255.252 | 0.0.0.3 | .41 – .42 | .43 |
| R2 – R3 | 192.168.5.44 /30 | 255.255.255.252 | 0.0.0.3 | .45 – .46 | .47 |
 
### IP addressing
 
| Device | Interface | IP Address | Connected To |
|--------|-----------|-----------|--------------|
| Router0 | Fa0/0 | 192.168.5.1 /29 | LAN0 switch (gateway) |
| Router0 | Se2/0 | 192.168.5.34 /30 | ISP (Se2/0) |
| Router0 | Se3/0 | 192.168.5.37 /30 | Router1 (Se2/0) |
| ISP | Se2/0 | 192.168.5.33 /30 | Router0 (Se2/0) |
| Router1 | Fa0/0 | 192.168.5.9 /29 | LAN1 switch (gateway) |
| Router1 | Se2/0 | 192.168.5.38 /30 | Router0 (Se3/0) |
| Router1 | Se3/0 | 192.168.5.41 /30 | Router2 (Se2/0) |
| Router2 | Fa0/0 | 192.168.5.17 /29 | LAN2 switch (gateway) |
| Router2 | Se2/0 | 192.168.5.42 /30 | Router1 (Se3/0) |
| Router2 | Se3/0 | 192.168.5.45 /30 | Router3 (Se2/0) |
| Router3 | Fa0/0 | 192.168.5.25 /29 | LAN3 switch (gateway) |
| Router3 | Se2/0 | 192.168.5.46 /30 | Router2 (Se3/0) |
| Server-PT | Fa0 | 192.168.5.26 /29 | Switch3 (static IP) |
 
## How to use
 
1. Clone the repo: `git clone https://github.com/Big-Abdallah/network_cs.git`
2. Open any `.pkt` file with Cisco Packet Tracer.
3. Start with `sections/` in order, then the practice tasks, then `project/`.
 
## Author
 
Abdallah — Mansoura University, Faculty of Computers and Information, IT Department.
 
