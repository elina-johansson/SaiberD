# SaiberD – OPNsense and Windows 11 Setup

**20 December 2026 · Hyper-V lab · Voltix Commerce AB (fictional customer)**

The lab spans two hosts, Lenovo (Hyper-V) and MacBook (VMware Fusion). Both virtual machines used in this test ran on Lenovo. The connection to MacBook is planned for a later stage.

I installed Windows 11 Pro on `VOL-CLIENT01` and used it to administer `SBD-FW01` over HTTPS. The client reached the firewall on the Voltix LAN. Testing traffic across the firewall will require a second endpoint on the SOC network.

![OPNsense dashboard showing the firewall name and both active interfaces](images/dashboard.webp)

*The dashboard shows both interfaces up and no upstream gateway. This is the intended state for this isolated lab.*

## Network configuration

| Machine | Interface | Hyper-V switch | IPv4 address |
|---|---|---|---|
| VOL-CLIENT01 | Ethernet | vSW-VOLTIX | 10.77.10.100/24 |
| SBD-FW01 | LAN (hn0) | vSW-VOLTIX | 10.77.10.1/24 |
| SBD-FW01 | SAIBERD_SOC (hn1, WAN role) | vSW-SOC | 10.77.20.1/24 |

## 1. Bring the Windows client online

I verified the installation ISO against Microsoft's published SHA-256 checksum and installed Windows 11 Pro in a Generation 2 VM with Secure Boot and a virtual TPM. I chose Pro for the planned Active Directory domain join.

After renaming the computer, I ran `ipconfig /all`. DHCP was enabled, but the client had assigned itself `169.254.160.54` (APIPA). With no DHCP lease available, I assigned the temporary address above and set the client gateway to `10.77.10.1`. I left DNS blank because the test used an IP address.

## 2. Verify management access

```powershell
ping 10.77.10.1
```

All four requests received replies within 1 ms. Both endpoints share a subnet, so this test exercised the local link only.

![PowerShell showing four replies from 10.77.10.1 and zero packet loss](images/ping.webp)

Edge flagged the self-signed certificate at `https://10.77.10.1`. Before signing in, I compared the certificate's SHA-256 fingerprint in Edge with the value displayed directly in the firewall's Hyper-V console. They matched. This verified the certificate for that session without adding it to the Windows trust store.

## 3. Configure the SOC interface manually

The setup wizard required a gateway for a static WAN address. In this lab the WAN interface connects directly to the private SOC network. The firewall already has an interface on each subnet and needs no upstream router to reach either one.

![Initial wizard rejecting the empty gateway field for the SOC interface](images/wizard.webp)

*The wizard screen shows the validation error before manual configuration.*

I left the wizard and used **Interfaces → WAN** to label the interface `SAIBERD_SOC`, keeping its static address and IPv4 gateway rules disabled. The SOC uses private addresses, so the interface policy must accommodate legitimate RFC 1918 sources. Explicit firewall rules will govern access between the two networks.

## 4. Choose internal names

I set the firewall name to `SBD-FW01.saiberd.internal`. The planned customer namespace is `voltix.internal`. Separate names distinguish the provider from the customer. I chose `.internal` to avoid conflicts with multicast DNS, which uses `.local` under [RFC 6762, section 3](https://www.rfc-editor.org/rfc/rfc6762#section-3).

## Next checks

- Confirm the saved time zone and DNS settings, then check clock synchronization before correlating logs.
- Review LAN and SOC rules, outbound NAT and management access before adding the SOC host.
- Test an allowed log flow and a blocked connection from separate subnets. Record the matching firewall log entries.

[OPNsense interface settings](https://docs.opnsense.org/manual/interfaces.html) · [OPNsense setup wizard](https://docs.opnsense.org/manual/wizard.html)
