# Small Business Network

This project is a small company network made in Cisco Packet Tracer.
It has 4 VLANs, inter-VLAN routing, DHCP, DNS and basic security.

## Topology

![Topology](screenshots/01-topology.png)

The network has 1 router, 2 switches, 6 PCs and 1 server.
The PCs are in two departments: Admin and Sellers.
The server gives DNS and web (HTTP) services.

## Addressing Plan

| VLAN | Name       | Network          | Gateway      |
|------|------------|------------------|--------------|
| 10   | Admin      | 192.168.10.0/24  | 192.168.10.1 |
| 20   | Sellers    | 192.168.20.0/24  | 192.168.20.1 |
| 30   | Server     | 192.168.30.0/24  | 192.168.30.1 |
| 99   | Management | 192.168.99.0/24  | 192.168.99.1 |

| Device | Interface | IP Address    |
|--------|-----------|---------------|
| R1     | G0/1.10   | 192.168.10.1  |
| R1     | G0/1.20   | 192.168.20.1  |
| R1     | G0/1.30   | 192.168.30.1  |
| R1     | G0/1.99   | 192.168.99.1  |
| S1     | VLAN 99   | 192.168.99.2  |
| S2     | VLAN 99   | 192.168.99.3  |
| Server | Fa0       | 192.168.30.2  |
| PCs    | Fa0       | DHCP (from .11) |

VLAN 99 is the native VLAN on all trunks.


## Configuration Steps

1. **Basic setup**: hostname, passwords, banner and password encryption on all devices.
2. **VLANs**: create VLAN 10, 20, 30 and 99 on S1 and S2.
3. **Access ports**: put each PC and the server in the correct VLAN.
4. **Trunks**: S1–S2 (Fa0/5) and S1–R1 (G0/1), with native VLAN 99.
5. **Inter-VLAN routing**: router-on-a-stick with sub-interfaces on R1.
6. **DHCP**: R1 gives IP addresses to Admin and Sellers PCs.
7. **DNS and HTTP**: the server translates `intranet.pme.local` to 192.168.30.2 and hosts a web page.
8. **Management**: S1 and S2 have an IP in VLAN 99 for remote access (Telnet).

All configurations are in the [configs](configs/) folder.

> Note: Telnet is used for simplicity. It will be replaced by SSH in a future project.
> Passwords are hidden (`<REDACTED>`) for security.

## Tests and Verification

**1. DHCP** – A PC gets an IP address automatically.

![DHCP](screenshots/02-dhcp-pc-admin.png)

**2. Inter-VLAN ping** – Admin PC to Sellers PC.
TTL = 127: the packet goes through the router.

![Inter-VLAN](screenshots/03-ping-intervlan.png)

**3. Trunk ping** – Two Sellers PCs on different switches.
TTL = 128: same VLAN, no router.

![Trunk](screenshots/04-ping-trunk.png)

**4. DNS** – Ping with a name: `intranet.pme.local` → 192.168.30.2

![DNS](screenshots/05-ping-dns.png)

**5. Web page** – The intranet page opens in the PC browser.

![Web](screenshots/06-web-intranet.png)

**6. Show commands**

![VLAN brief](screenshots/07-s1-show-vlan-brief.png)
![Trunk](screenshots/08-s1-show-interfaces-trunk.png)
![IP interface brief](screenshots/09-r1-show-ip-interface-brief.png)
![DHCP binding](screenshots/10-r1-show-ip-dhcp-binding.png)

**7. Management** – Ping from a PC to S1 (192.168.99.2) and S2 (192.168.99.3).
The first replies can time out because of ARP. This is normal.

![Management](screenshots/11-ping-management.png)

**8. Remote access (Telnet)** – From PC-seller_2 to S1 (192.168.99.2).
The banner is shown and passwords are required.

![Telnet](screenshots/12-telnet-management.png)

## Skills Demonstrated

- VLAN creation and access ports
- 802.1Q trunking and native VLAN
- Inter-VLAN routing (router-on-a-stick)
- DHCP server on a Cisco router
- DNS and HTTP services
- Switch management IP (SVI) and default gateway
- Basic device security (passwords, encryption, banner)
- Network testing and troubleshooting (ping, show commands, TTL, ARP, native VLAN mismatch)

## Future Improvements

- Replace Telnet with SSH
- Port security on access ports
- Shut down unused ports and move them to an unused VLAN
- Use a dedicated native VLAN (for example VLAN 999)
- Access Control Lists (ACLs) between VLANs
- Allow remote access only from the Admin VLAN (ACL on VTY lines)

## Projects

1. [Small Business Network](https://github.com/Urbain-Temezeu/small-business-network)

## Author

**[Urbain Temezeu]**
Cisco Certified Network Technician | Preparing CCNA
[LinkedIn](https://linkedin.com/in/urbain-tegoumtsop-6a8352375)