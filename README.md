<h1 align="center">Engineering Corporation<br>Enterprise Network</h1>

<p align="center">
  An enterprise network simulation for <b>Engineering Corporation</b>, connecting its Headquarters (HQ) and Branch<br>
  through a structured and secure network infrastructure using <b>Cisco Packet Tracer</b>.
</p>

<p align="center">
  The project demonstrates enterprise networking concepts, including network segmentation,<br>
  dynamic routing, IP address management, network services, and access control.
</p>

<p align="center">
  <img src="assets/topology.svg" alt="Engineering Corporation network topology" width="100%">
</p>

## Project Overview

Designed and configured a multi-site enterprise network consisting of a Headquarters and a Branch, enabling reliable communication between different departments and locations while maintaining network security and efficient resource management.

## Key Features

- **VLAN Segmentation:** Divided the network into logical broadcast domains to improve security and manageability.
- **OSPF Routing:** Configured dynamic routing to enable communication between HQ and Branch networks.
- **Inter-VLAN Routing:** Enabled communication between different VLANs.
- **DHCP:** Automated IP address assignment for end devices.
- **DNS:** Configured domain name resolution across the network.
- **NAT/PAT:** Enabled private-to-public network address translation and shared internet access.
- **Access Control Lists (ACLs):** Implemented traffic filtering and access restrictions to enhance network security.
- **Multi-Site Connectivity:** Established communication between Headquarters and Branch networks.

## Technologies & Protocols

| Category            | Technologies               |
| ------------------- | -------------------------- |
| Simulation          | Cisco Packet Tracer        |
| Routing             | OSPF                       |
| Switching           | VLANs, Inter-VLAN Routing  |
| Network Services    | DHCP, DNS                  |
| Address Translation | NAT/PAT                    |
| Security            | Standard and Extended ACLs |
| Networking          | TCP/IP, IPv4               |

## Network Architecture

The network consists of two main sites:

### Headquarters (HQ)

- Structured departmental network segmentation using VLANs.
- Inter-VLAN communication through routing.
- Centralized network services and connectivity.
- Controlled access between network segments.

### Branch Office

- Separate network infrastructure for branch users.
- VLAN-based network segmentation.
- Dynamic routing connectivity with Headquarters.
- Access to shared network resources.

### Inter-Site Communication

- OSPF dynamically exchanges routing information between the two sites.
- NAT/PAT handles network address translation.
- ACLs enforce communication policies and restrict unauthorized traffic.

## Testing & Verification

The network configuration is tested through:

- VLAN assignment and inter-VLAN connectivity.
- DHCP address allocation.
- DNS name resolution.
- OSPF neighbor establishment and routing table verification.
- End-to-end connectivity between HQ and Branch.
- NAT/PAT translation verification.
- ACL traffic filtering and access restriction tests.

An interactive explorer that animates every connectivity test is included in [`docs/index.html`](docs/index.html).

## Project Files

```text
Engineering-Corporation-network/
│
├── engineering_corp.pkt
├── group12_documentation.pdf
├── README.md
├── assets/
│   └── topology.svg
└── docs/
    └── index.html
```

## Getting Started

1. Install **Cisco Packet Tracer**.
2. Clone the repository.
3. Open the `.pkt` project file using Cisco Packet Tracer.
4. Explore the network topology and device configurations.
5. Use simulation mode and network commands to verify connectivity and routing.

## The Network Team 🌐

The four people who kept every packet on the right route.

<table align="center">
  <tr>
    <td align="center"><a href="https://github.com/Ali-Tharwat8"><img src="https://github.com/Ali-Tharwat8.png?size=240" width="180" alt="Ali Tharwat"></a></td>
    <td align="center"><a href="https://github.com/AhmedEssam005"><img src="https://github.com/AhmedEssam005.png?size=240" width="180" alt="Ahmed Essam"></a></td>
    <td align="center"><a href="https://github.com/alaatarek319"><img src="https://github.com/alaatarek319.png?size=240" width="180" alt="Alaa Tarek"></a></td>
    <td align="center"><a href="https://github.com/AnneOmer05"><img src="https://github.com/AnneOmer05.png?size=240" width="180" alt="Anne Omer"></a></td>
  </tr>
  <tr>
    <td align="center"><b>Ali Tharwat</b></td>
    <td align="center"><b>Ahmed Essam</b></td>
    <td align="center"><b>Alaa Tarek</b></td>
    <td align="center"><b>Anne Omer</b></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/Ali-Tharwat8">@Ali-Tharwat8</a></td>
    <td align="center"><a href="https://github.com/AhmedEssam005">@AhmedEssam005</a></td>
    <td align="center"><a href="https://github.com/alaatarek319">@alaatarek319</a></td>
    <td align="center"><a href="https://github.com/AnneOmer05">@AnneOmer05</a></td>
  </tr>
</table>
