
# SaiberD – Network Design

**Version:** 0.2  
**Status:** Work in progress

---

## Overview

This folder contains the network design for my SaiberD cybersecurity lab.

The network topology was created using Cisco Packet Tracer and represents the planned lab environment across two physical computers.


### Network Topology

![SaiberD Network Topology](network-topology_v2.png)

The diagram shows the implemented and planned network architecture across the Lenovo Hyper-V and MacBook VMware Fusion environments.


---

## Lenovo – Hyper-V

### Voltix Lab

**Network:** `10.77.10.0/24`

- VOL-DC01 – Domain Controller
- VOL-FS01 – File Server
- VOL-CLIENT01 – Windows Client

### SaiberD SOC

**Network:** `10.77.20.0/24`

- SOC01 – Security monitoring environment

---

## MacBook – VMware Fusion

### ROGUE-01

**Network:** `10.77.30.0/24`

- ROGUE-01 – Simulated attacker environment

### AI-LAB

**Network:** `10.77.40.0/24`

- AI-01 – Planned AI security environment

---

## Network Security

The design separates the company environment, security monitoring, simulated attacker and AI lab into different network segments.

Two firewall components, SBD-FW01 and SBD-FW02, are included in the planned architecture.

A direct Ethernet connection between the Lenovo and MacBook is also planned.


### Firewall Representation

The router icons in the Packet Tracer diagram represent planned firewall components (SBD-FW01 and SBD-FW02).

They are used to illustrate the network architecture and do not represent fully configured or operational firewalls.


---

## Current Status

The network design is still under development.

Some components have not yet been implemented or tested.

The Packet Tracer file is a logical diagram and does not represent a fully functioning simulation of the virtual environments.

The documentation will be updated as the lab develops.

---

**Note:** All systems and scenarios are intended for educational purposes using fictional environments and synthetic data.
