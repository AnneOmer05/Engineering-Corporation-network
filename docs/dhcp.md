# DHCP (Dynamic Host Configuration Protocol)

## What is DHCP?
**DHCP** automatically assigns IP configuration (IPv4 address, subnet mask, default gateway, and DNS server) to client devices when they join the network, eliminating manual IP entry and preventing address conflicts.

In Cisco IOS, routers can act as DHCP servers for their directly connected subnets (or subinterfaces in Router-on-a-Stick). Addresses reserved for static devices (gateways, servers, switches) are excluded using `ip dhcp excluded-address`.

---

## Project Configuration Steps

### 1. Configure DHCP on `R-HQ1` (HQ Client VLANs: 10, 20, 30)
Reserve `.1 – .20` in each HQ client subnet and create the required pools with `dns-server 192.168.50.10`:

```ios
R-HQ1(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.20
R-HQ1(config)# ip dhcp excluded-address 192.168.20.1 192.168.20.20
R-HQ1(config)# ip dhcp excluded-address 192.168.30.1 192.168.30.20

R-HQ1(config)# ip dhcp pool HQ-ADMIN
R-HQ1(dhcp-config)# network 192.168.10.0 255.255.255.0
R-HQ1(dhcp-config)# default-router 192.168.10.1
R-HQ1(dhcp-config)# dns-server 192.168.50.10
R-HQ1(dhcp-config)# exit

R-HQ1(config)# ip dhcp pool HQ-ENGINEERING
R-HQ1(dhcp-config)# network 192.168.20.0 255.255.255.0
R-HQ1(dhcp-config)# default-router 192.168.20.1
R-HQ1(dhcp-config)# dns-server 192.168.50.10
R-HQ1(dhcp-config)# exit

R-HQ1(config)# ip dhcp pool HQ-IT
R-HQ1(dhcp-config)# network 192.168.30.0 255.255.255.0
R-HQ1(dhcp-config)# default-router 192.168.30.1
R-HQ1(dhcp-config)# dns-server 192.168.50.10
R-HQ1(dhcp-config)# end
R-HQ1# write memory
```

### 2. Configure DHCP on `R-BR1` (Branch Client VLANs: 60, 70)
Reserve `.1 – .20` in each Branch client subnet and create the required pools:

```ios
R-BR1(config)# ip dhcp excluded-address 192.168.60.1 192.168.60.20
R-BR1(config)# ip dhcp excluded-address 192.168.70.1 192.168.70.20

R-BR1(config)# ip dhcp pool BRANCH-STAFF
R-BR1(dhcp-config)# network 192.168.60.0 255.255.255.0
R-BR1(dhcp-config)# default-router 192.168.60.1
R-BR1(dhcp-config)# dns-server 192.168.50.10
R-BR1(dhcp-config)# exit

R-BR1(config)# ip dhcp pool BRANCH-STUDENTS
R-BR1(dhcp-config)# network 192.168.70.0 255.255.255.0
R-BR1(dhcp-config)# default-router 192.168.70.1
R-BR1(dhcp-config)# dns-server 192.168.50.10
R-BR1(dhcp-config)# end
R-BR1# write memory
```

*(Note: VLAN 50 `SERVERS` has no DHCP pool because `DNS-WEB` uses static IP `192.168.50.10`.)*

### 3. Enable DHCP on All 11 Client PCs
Set **IP Configuration → DHCP** on `HQ-PC1`..`HQ-PC7` and `BR-PC1`..`BR-PC4`.

---

## Verification

| Device | Command | Verified Result |
| :--- | :--- | :--- |
| `R-HQ1` | `show ip dhcp binding` | 7 bindings (`192.168.10.21–22`, `20.21–22`, `30.21–23`) |
| `R-HQ1` | `show ip dhcp pool` | `HQ-ADMIN`, `HQ-ENGINEERING`, `HQ-IT` active |
| `R-BR1` | `show ip dhcp binding` | 4 bindings (`192.168.60.21–22`, `70.21–22`) |
| `R-BR1` | `show ip dhcp pool` | `BRANCH-STAFF`, `BRANCH-STUDENTS` active |
| Client PC | `ipconfig /all` | IPv4 `.21+`, Mask `255.255.255.0`, GW `.1`, DNS `192.168.50.10` |
