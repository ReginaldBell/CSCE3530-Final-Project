# CSCE 3530 — Final Project
## Enterprise LAN Simulation with Routing, NAT, DHCP, DNS, and Web Services

**Student:** Demarcus Bell | **ID:** 11631342  
**Course:** CSCE 3530 — Introduction to Computer Networks  
**University:** University of North Texas  
**Tool:** Cisco Packet Tracer 9.0

---

## Project Overview

This project simulates a small enterprise network built in Cisco Packet Tracer. The network demonstrates core networking protocols including DHCP, DNS, HTTP/HTTPS, NAT/PAT, ICMP, TCP, UDP, and ARP operating together in a layered architecture.

---

## Network Topology

| Device | Model | Role |
|--------|-------|------|
| Router0 | Cisco 2911 | Core router — DHCP, NAT/PAT, default gateway |
| Switch0 | Cisco 2960-24TT | Layer 2 switch |
| Server0 | Server-PT | HTTP, HTTPS, DNS services |
| PC0 | PC-PT | LAN client (DHCP) |
| PC1 | PC-PT | LAN client (DHCP) |
| PC2 | PC-PT | WAN host (static) |

**LAN Segment:** 192.168.10.0/24  
**WAN Segment:** 203.0.113.0/24 (RFC 5737 documentation block)

---

## Protocols Demonstrated

- **DHCP** — Router0 assigns IP addresses to PC0 and PC1 automatically
- **DNS** — Server0 resolves server.local to 192.168.10.10
- **HTTP/HTTPS** — Server0 hosts web pages on ports 80 and 443
- **NAT/PAT** — LAN hosts share the public IP 203.0.113.1 via overload
- **ICMP** — Ping and traceroute tested across LAN and WAN
- **ARP** — MAC resolution observable in simulation mode
- **TCP/UDP** — HTTP uses TCP; DNS uses UDP

---

## Repository Contents

| File | Description |
|------|-------------|
| network_project.pkt | Cisco Packet Tracer simulation file |
| Bell_Demarcus_FinalProject_Report.pdf | Full project report with configurations and test results |
| nat_topology.drawio.png | Network topology diagram |
