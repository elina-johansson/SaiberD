
# SaiberD – IP Address Plan

**Version:** 0.2  
**Status:** Work in progress  
**Project:** SaiberD Cybersecurity Lab

---

## Overview

This document describes the IP addressing plan for the SaiberD cybersecurity lab.

The lab is designed to simulate a fictional company environment, security monitoring, threat activity and AI security testing.

The network is divided into separate segments to support isolation, controlled communication and security analysis.

The topology is documented in Cisco Packet Tracer. The actual lab environments are being developed using Hyper-V and VMware Fusion.

---

## Subnet Plan

| Network | Subnet | Subnet Mask | Purpose |
|---|---|---|---|
| Voltix Lab | 10.77.10.0/24 | 255.255.255.0 | Customer servers and test clients |
| SaiberD SOC | 10.77.20.0/24 | 255.255.255.0 | Security monitoring and analysis |
| ROGUE-01 | 10.77.30.0/24 | 255.255.255.0 | Isolated threat simulation |
| AI-LAB | 10.77.40.0/24 | 255.255.255.0 | AI agents and security testing |

All four networks use private IPv4 addresses.

Each subnet supports 254 usable host addresses.

---

## IP Address Ranges

| Network | Usable Host Range | Broadcast Address |
|---|---|---|
| Voltix Lab | 10.77.10.1 – 10.77.10.254 | 10.77.10.255 |
| SaiberD SOC | 10.77.20.1 – 10.77.20.254 | 10.77.20.255 |
| ROGUE-01 | 10.77.30.1 – 10.77.30.254 | 10.77.30.255 |
| AI-LAB | 10.77.40.1 – 10.77.40.254 | 10.77.40.255 |

The first address in each subnet is the network address and the last address is the broadcast address.

These addresses cannot be assigned to individual hosts.

---

## Device Addressing

The following table documents known addresses and planned assignments.

| Device | Network | IP Address | Status |
|---|---|---|---|
| VOL-DC01 | Voltix Lab | 10.77.10.10 | Configured in Packet Tracer |
| VOL-FS01 | Voltix Lab | 10.77.10.20 | Configured in Packet Tracer |
| VOL-CLIENT01 | Voltix Lab | To be assigned | Planned / verification pending |
| SOC01 | SaiberD SOC | To be assigned | Planned / verification pending |
| ROGUE-01 | ROGUE-01 | To be assigned | Planned / verification pending |
| AI-01 | AI-LAB | To be assigned | Planned |

The addresses listed as configured in Packet Tracer have not yet been independently verified in the corresponding virtual machines.

---

## Addressing Strategy

The following approach is planned:

- Use static IP addresses for infrastructure servers.
- Document all assigned IP addresses.
- Reserve addresses for firewall interfaces.
- Determine whether test clients require DHCP.
- Avoid duplicate IP addresses.
- Keep the four lab networks logically separated.

Additional addresses will be documented as the environment develops.

---

## Firewall and Gateway Planning

Two firewall components are represented in the network topology:

- **SBD-FW01:** OPNsense 26.7 – Lenovo / Hyper-V (Installed, configuration pending).
- **SBD-FW02:** Debian ARM64 / nftables – MacBook / VMware Fusion (Planned).

Router icons are used as placeholders in Cisco Packet Tracer.

The firewall configuration and gateway addresses have not yet been finalized.

| Network | Default Gateway | Status |
|---|---|---|
| Voltix Lab | To be determined | Planned |
| SaiberD SOC | To be determined | Planned |
| ROGUE-01 | To be determined | Planned |
| AI-LAB | To be determined | Planned |

Gateway addresses will only be assigned when the firewall interfaces and routing design have been confirmed.

---

## Network Isolation and Security

Network separation is an important part of the SaiberD lab design.

The planned security principles include:

1. Keep the lab environments separated from the home and production networks.
2. Allow communication between lab segments only when required for a documented test.
3. Use firewall rules to control traffic between network segments.
4. Prevent unintended internet access from simulated attacker systems.
5. Use synthetic data and fictional identities.
6. Monitor relevant traffic and security events.
7. Document configuration changes and test results.

Separate IP subnets do not automatically guarantee network isolation.

Isolation must also be verified through virtual switch configuration, routing controls and firewall policies.

---

## Physical Network Connection

The lab uses two physical computers:

**Lenovo**
- Hyper-V
- Voltix Lab
- SaiberD SOC

**MacBook**
- VMware Fusion
- ROGUE-01
- AI-LAB

A direct Ethernet connection between the two computers is planned.

The physical connection, interface addressing and permitted traffic flows must be documented and tested before cross-host communication is enabled.

---

## Implementation and Verification

Before a network segment is considered operational, the following checks should be completed:

- [ ] Verify the virtual network configuration.
- [ ] Confirm the assigned IP addresses.
- [ ] Check subnet masks.
- [ ] Confirm gateway settings where applicable.
- [ ] Test connectivity within the intended segment.
- [ ] Verify that unauthorized cross-segment traffic is blocked.
- [ ] Verify that isolated systems cannot reach unintended external networks.
- [ ] Document the results.

---

## Current Status

OPNsense 26.7 has been installed on the Lenovo host.

VMware Fusion has been upgraded to 26H2 on the MacBook.

The virtual networks vmnet2 and vmnet3 have been configured with NAT and host connectivity disabled.

The Debian ARM64 firewall implementation is planned.

IP assignments, routing, firewall rules and network isolation remain pending verification.
---

## Related Documentation

- [Network Design](README.md)
- [Network Topology](network-topology_v2.png)
- [Packet Tracer File](SaiberD_Network_01.pkt)
- [Technical Report 001](../reports/2026-12-18-firewall-and-network-setup.md)

---

**Note:** SaiberD is a personal educational cybersecurity project. All scenarios, organizations and test data are fictional.
