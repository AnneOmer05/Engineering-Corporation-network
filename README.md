# Engineering Corporation – Enterprise Network

An enterprise network simulation for **Engineering Corporation**, connecting its Headquarters (HQ) and Branch through a structured and secure network infrastructure using **Cisco Packet Tracer**.

The project demonstrates enterprise networking concepts, including network segmentation, dynamic routing, IP address management, network services, and access control.

<img src="assets/topology.svg" alt="Engineering Corporation network topology" width="100%">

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

### 1. Headquarters (HQ)

- Structured departmental network segmentation using VLANs.
- Inter-VLAN communication through routing.
- Centralized network services and connectivity.
- Controlled access between network segments.

### 2. Branch Office

- Separate network infrastructure for branch users.
- VLAN-based network segmentation.
- Dynamic routing connectivity with Headquarters.
- Access to shared network resources.

### 3. Inter-Site Communication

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

## Learning Outcomes

- Understanding enterprise network design and architecture.
- Applying VLAN segmentation and inter-VLAN routing.
- Configuring dynamic routing using OSPF.
- Implementing DHCP, DNS, and NAT/PAT services.
- Applying ACLs for network security and traffic management.
- Troubleshooting multi-site network connectivity.
