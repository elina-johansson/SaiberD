# Technical Report 001 – Firewall and Network Setup

**Date:** 2026-12-18
**Project:** SaiberD
**Scenario:** 001 – Voltix Commerce AB
**Status:** In progress

## 1. Objective

Prepare the virtual firewall infrastructure and isolated
network segments for the SaiberD cybersecurity lab.

## 2. Lenovo – Hyper-V

### Firewall: SBD-FW01

- OPNsense 26.7 downloaded and SHA-256 verified.
- Virtual machine created with two network adapters.
- Private virtual switches configured for Voltix and SOC.
- OPNsense installed using the UFS file system.
- Default root password changed.
- Virtual installation media removed.

Initial boot verification, interface configuration and
firewall rules are pending.

## 3. Orion – VMware Fusion

VMware Fusion was upgraded from 26H1u1 to 26H2
(build 25993742).

The installer was verified using SHA-256 before installation.

### Virtual Networks

| Network | Subnet | NAT | Host connection |
|---------|--------|-----|-----------------|
| vmnet2 | 10.77.30.0/24 | Disabled | Disabled |
| vmnet3 | 10.77.40.0/24 | Disabled | Disabled |

### Troubleshooting

A previously observed issue prevented reliable changes
to the virtual network configuration.

Following the VMware Fusion upgrade, the DHCP setting
for vmnet2 was successfully changed and remained
disabled after restarting VMware Fusion.

This confirms that the tested configuration change
is now persistent.

Network isolation has not yet been validated through
connectivity testing.

## 4. Architecture Decision

The Lenovo host uses an x86-64 processor, while Orion
uses an Apple M4 Pro ARM64 processor.

Due to architecture compatibility requirements, two
different firewall implementations are planned:

- Lenovo: OPNsense.
- Orion: Debian ARM64 with nftables.

This approach provides practical experience with both
dedicated firewall platforms and Linux-based firewalls.

## 5. Next Steps

- [ ] Verify first boot of SBD-FW01.
- [ ] Create a Hyper-V checkpoint.
- [ ] Configure OPNsense interfaces and IP addresses.
- [ ] Confirm DHCP configuration on vmnet3.
- [ ] Create a Debian ARM64 firewall VM on Orion.
- [ ] Configure nftables firewall rules.
- [ ] Validate network segmentation and isolation.
- [ ] Update the network topology diagram.

## 6. Security Principle

Security before autonomy.

Network isolation must be verified before threat
simulation or autonomous AI agents are introduced
into the lab.
