# Group 12 — Final Documentation Completion Tasks

**Target LaTeX File:** `document/Group12_EnterpriseNetwork_Documentation_Reviewed.tex`  
**Final Output:** `Group12_Documentation.pdf`

> **How to use this file:**
>
> 1. Follow Parts **2 → 5** in order inside Cisco Packet Tracer (`Part1.pkt` / `Group12_EnterpriseNetwork.pkt`).
> 2. Paste command outputs directly into the `[PASTE OUTPUT HERE]` blocks and save the 5 GUI screenshots into `document/screenshots/`.
> 3. Once filled, tell me to sync `document/TASKS.md` into `Group12_EnterpriseNetwork_Documentation_Reviewed.tex` and compile the final PDF.

---

## Part 1 — Automatic Fixes (No Action Needed From You)

These will be applied automatically to `Group12_EnterpriseNetwork_Documentation_Reviewed.tex` when we update the `.tex` file:

- [ ] **Section 2 (Line 348):** Fix cable wording to match `01_topology.png` (Copper Straight-Through for switch-to-host/router links, Copper Cross-Over for router-to-router, switch-to-switch, and `R-ISP`–`INTERNET-SERVER`).
- [ ] **Section 5 (`02_vlan_trunk`):** Replace screenshot placeholder with CLI `lstlisting` blocks from `Group12_CommandEvidence.md` (`show vlan brief` and `show interfaces trunk`).
- [ ] **Section 7.3 (Line 546):** Remove `\tbd` on `R-HQ1` default route (`O*E2 0.0.0.0/0 [110/1] via 10.0.0.6` is already confirmed in `Group12_CommandEvidence.md`).
- [ ] **Section 7 (`03_ospf_routing`):** Replace screenshot placeholder with CLI `lstlisting` blocks (`show ip ospf neighbor` and `show ip route` from `R-HQ1`, `R-HQ2`, and the updated `R-BR1` output from Part 5).
- [ ] **Section 8.2 (Lines 573–574):** Fix swapped MAC addresses so `192.168.10.21` = `000A.4171.6A7B` and `192.168.10.22` = `0030.F2D3.620B` (matching `Group12_CommandEvidence.md`).

---

## Part 2 — Missing Team Information (Fill Below)

- [ ] Fill in the missing Student IDs for Section 1:

|  #  | Student Name          | Student ID |
| :-: | :-------------------- | :--------- |
|  1  | Ali Tharwat Ali Ahmed | `91240474` |
|  2  | Anne Omer Ali         | `91241299` |
|  3  | Ahmed Essam           | `91240101` |
|  4  | Alaa Tarek            | `91240162` |

---

## Part 3 — GUI Screenshots to Capture (5 Screenshots Only)

Save all screenshots in `document/screenshots/` with these exact filenames.  
_(Already done: `01_topology.png`)_

| Done | Filename                  | Device                 | Where to Go / Action                                                             | What Must Be Visible                                                                       |
| :--: | :------------------------ | :--------------------- | :------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------- |
| [x]  | `01_topology.png`         | Workspace              | Logical Topology view                                                            | Full 22-device network _(already captured)_                                                |
| [ ]  | `05_dns_verification.png` | `DNS-WEB`              | **Services → DNS**                                                               | DNS **On** + all 3 A-records (`www.cmps301.local`, `dns.cmps301.local`, `www.admin.local`) |
| [ ]  | `06_http_internal.png`    | `HQ-PC1` (or `BR-PC3`) | **Desktop → Web Browser** → `http://www.cmps301.local`                           | Page displaying `CMPS301 Engineering Corporation` / `Internal Network Web Portal`          |
| [ ]  | `07_http_admin.png`       | `HQ-PC1` (or `HQ-PC4`) | **Desktop → Web Browser** → `http://www.admin.local`                             | Page displaying `ADMIN-WEB Portal`                                                         |
| [ ]  | `08_http_internet.png`    | `BR-PC3` (or `HQ-PC1`) | **Desktop → Web Browser** → `http://198.51.100.10`                               | Page displaying `CMPS301 External Internet Server`                                         |
| [ ]  | `11_acl_engineering.png`  | `HQ-PC3`               | **Desktop → Web Browser** → `http://www.admin.local` (or `http://192.168.10.10`) | Browser showing `Request Timeout` (blocked by `ENGINEERING-IN`)                            |

### HTTP Verification Status (for Section 10)

After capturing `06`, `07`, and `08`, mark each server's status:

- `DNS-WEB` (`http://www.cmps301.local`): `PASS`
- `ADMIN-WEB` (`http://www.admin.local`): `PASS`
- `INTERNET-SERVER` (`http://198.51.100.10`): `PASS`

---

## Part 4 — Connectivity Matrix Tests (Run in Order & Fill `Actual`)

> **Tip:** If the very first ping times out because of ARP, run the ping a second time. Running these tests **before Part 5** ensures your ACL hit counters and NAT translations are populated!

| Done |  #  | Source Device                | Exact Command / Action (Desktop → Command Prompt or Web Browser)         | Expected | Actual |
| :--: | :-: | :--------------------------- | :----------------------------------------------------------------------- | :------: | :----: |
| [ ]  |  1  | `HQ-PC1` (`ADMIN`)           | `ping 192.168.20.21`                                                     | **PASS** | `PASS` |
| [ ]  |  2  | `HQ-PC1` (`ADMIN`)           | `ping 192.168.30.23`                                                     | **PASS** | `PASS` |
| [ ]  |  3  | `HQ-PC1` (`ADMIN`)           | `ping 192.168.50.10` & open `http://www.cmps301.local`                   | **PASS** | `PASS` |
| [ ]  |  4  | `HQ-PC3` (`ENGINEERING`)     | `ping 192.168.10.21` (and `ping 192.168.10.10`)                          | **PASS** | `PASS` |
| [ ]  |  5  | `HQ-PC3` (`ENGINEERING`)     | `ping 192.168.30.23`                                                     | **PASS** | `PASS` |
| [ ]  |  6  | `HQ-PC3` (`ENGINEERING`)     | `ping 192.168.50.10` & open `http://www.cmps301.local`                   | **PASS** | `PASS` |
| [ ]  |  7  | `HQ-PC4` (`IT`)              | `ping 192.168.10.21` & open `http://www.admin.local`                     | **PASS** | `PASS` |
| [ ]  |  8  | `HQ-PC4` (`IT`)              | `ping 192.168.20.21`                                                     | **PASS** | `PASS` |
| [ ]  |  9  | `HQ-PC4` (`IT`)              | `ping 192.168.50.10` & open `http://www.cmps301.local`                   | **PASS** | `PASS` |
| [ ]  | 10  | `BR-PC1` (`BRANCH-STAFF`)    | `ping 192.168.10.21`                                                     | **PASS** | `PASS` |
| [ ]  | 11  | `BR-PC1` (`BRANCH-STAFF`)    | `ping 192.168.50.10` & open `http://www.cmps301.local`                   | **PASS** | `PASS` |
| [ ]  | 12  | `BR-PC3` (`BRANCH-STUDENTS`) | `ping 192.168.10.21` (and `ping 192.168.10.10`)                          | **FAIL** | `FAIL` |
| [ ]  | 13  | `BR-PC3` (`BRANCH-STUDENTS`) | `ping 192.168.50.10` & open `http://www.cmps301.local`                   | **PASS** | `PASS` |
| [ ]  | 14  | `BR-PC3` (`BRANCH-STUDENTS`) | `nslookup www.cmps301.local`                                             | **PASS** | `PASS` |
| [ ]  | 15  | `BR-PC3` (`BRANCH-STUDENTS`) | Open `http://198.51.100.10` in Web Browser                               | **PASS** | `PASS` |
| [ ]  | 16  | `HQ-PC3` (`ENGINEERING`)     | Open `http://www.admin.local` (or `http://192.168.10.10`) in Web Browser | **FAIL** | `FAIL` |

### Representative Command-Prompt Outputs (Replaces `12_acl_branch_students.png` & `13_connectivity_matrix.png`)

- [ ] **On `HQ-PC3` (`ENGINEERING`):** Run `ping 192.168.10.10` (proves ICMP to Admin passes while HTTP in `11_acl_engineering.png` fails)

```text
Pinging 192.168.10.10 with 32 bytes of data:

Reply from 192.168.10.10: bytes=32 time<1ms TTL=127
Reply from 192.168.10.10: bytes=32 time=1ms TTL=127
Reply from 192.168.10.10: bytes=32 time=1ms TTL=127
Reply from 192.168.10.10: bytes=32 time<1ms TTL=127

Ping statistics for 192.168.10.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 1ms, Average = 0ms
```

- [ ] **On `BR-PC3` (`BRANCH-STUDENTS`):** Run `ping 192.168.10.10`, `nslookup www.cmps301.local`, and `ping 192.168.50.10`

```text
ping 192.168.10.10:
Pinging 192.168.10.10 with 32 bytes of data:

Reply from 192.168.70.1: Destination host unreachable.
Reply from 192.168.70.1: Destination host unreachable.
Reply from 192.168.70.1: Destination host unreachable.
Reply from 192.168.70.1: Destination host unreachable.

Ping statistics for 192.168.10.10:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),

nslookup www.cmps301.local:
Server: [192.168.50.10]
Address:  192.168.50.10

Non-authoritative answer:
Name:   www.cmps301.local
Address:   192.168.50.10

ping 192.168.50.10:
Pinging 192.168.50.10 with 32 bytes of data:

Reply from 192.168.50.10: bytes=32 time=11ms TTL=125
Reply from 192.168.50.10: bytes=32 time<1ms TTL=125
Reply from 192.168.50.10: bytes=32 time=10ms TTL=125
Reply from 192.168.50.10: bytes=32 time<1ms TTL=125

Ping statistics for 192.168.50.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 11ms, Average = 5ms
```

- [ ] **On `BR-PC1` (`BRANCH-STAFF`):** Run `ping 192.168.10.21` (proves HQ ↔ Branch OSPF connectivity)

```text
Pinging 192.168.10.21 with 32 bytes of data:

Reply from 192.168.10.21: bytes=32 time<1ms TTL=125
Reply from 192.168.10.21: bytes=32 time<1ms TTL=125
Reply from 192.168.10.21: bytes=32 time<1ms TTL=125
Reply from 192.168.10.21: bytes=32 time=1ms TTL=125

Ping statistics for 192.168.10.21:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 1ms, Average = 0ms
```

---

## Part 5 — CLI Outputs to Collect (Replaces Screenshots `03`, `04`, `09`, `10`, `14`)

> **Important:** Run **5.3, 5.4, and 5.5 immediately after** completing Parts 3 & 4 so that NAT translations are active and ACL match counters are non-zero.

### 5.1 Branch Default Route Verification (Updates Section 7.3 & `03_ospf_routing`)

- [ ] **Device:** `R-BR1` (Privileged EXEC mode `#`)
- **Command:** `show ip route`
- **Verify:** Output includes `O*E2 0.0.0.0/0 [110/1] via 10.0.0.1`

```text
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is 10.0.0.1 to network 0.0.0.0

     10.0.0.0/8 is variably subnetted, 3 subnets, 2 masks
C       10.0.0.0/30 is directly connected, GigabitEthernet0/1
L       10.0.0.2/32 is directly connected, GigabitEthernet0/1
O       10.0.0.4/30 [110/2] via 10.0.0.1, 00:31:51, GigabitEthernet0/1
O    192.168.10.0/24 [110/3] via 10.0.0.1, 00:31:51, GigabitEthernet0/1
O    192.168.20.0/24 [110/3] via 10.0.0.1, 00:31:51, GigabitEthernet0/1
O    192.168.30.0/24 [110/3] via 10.0.0.1, 00:31:51, GigabitEthernet0/1
O    192.168.50.0/24 [110/3] via 10.0.0.1, 00:31:51, GigabitEthernet0/1
     192.168.60.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.60.0/24 is directly connected, GigabitEthernet0/0.60
L       192.168.60.1/32 is directly connected, GigabitEthernet0/0.60
     192.168.70.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.70.0/24 is directly connected, GigabitEthernet0/0.70
L       192.168.70.1/32 is directly connected, GigabitEthernet0/0.70
O*E2 0.0.0.0/0 [110/1] via 10.0.0.1, 00:31:51, GigabitEthernet0/1
```

### 5.2 Client DHCP Output (Replaces `04_dhcp_client.png`)

- [ ] **Device:** `HQ-PC1` (Desktop → Command Prompt)
- **Command:** `ipconfig /all`

```text
FastEthernet0 Connection:(default port)

   Connection-specific DNS Suffix..:
   Physical Address................: 0030.F2D3.620B
   Link-local IPv6 Address.........: FE80::230:F2FF:FED3:620B
   IPv6 Address....................: ::
   IPv4 Address....................: 192.168.10.21
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: ::
                                     192.168.10.1
   DHCP Servers....................: 192.168.10.1
   DHCPv6 IAID.....................:
   DHCPv6 Client DUID..............: 00-01-00-01-51-53-B0-7A-00-30-F2-D3-62-0B
   DNS Servers.....................: ::
                                     192.168.50.10

Bluetooth Connection:

   Connection-specific DNS Suffix..:
   Physical Address................: 0010.1138.6D18
   Link-local IPv6 Address.........: ::
   IPv6 Address....................: ::
   IPv4 Address....................: 0.0.0.0
   Subnet Mask.....................: 0.0.0.0
   Default Gateway.................: ::
                                     0.0.0.0
   DHCP Servers....................: 0.0.0.0
   DHCPv6 IAID.....................:
   DHCPv6 Client DUID..............: 00-01-00-01-51-53-B0-7A-00-30-F2-D3-62-0B
   DNS Servers.....................: ::
                                     192.168.50.10
```

- [ ] **Device:** `BR-PC1` (Desktop → Command Prompt)
- **Command:** `ipconfig /all`

```text
FastEthernet0 Connection:(default port)

   Connection-specific DNS Suffix..:
   Physical Address................: 0090.0C13.63D1
   Link-local IPv6 Address.........: FE80::290:CFF:FE13:63D1
   IPv6 Address....................: ::
   IPv4 Address....................: 192.168.60.22
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: ::
                                     192.168.60.1
   DHCP Servers....................: 192.168.60.1
   DHCPv6 IAID.....................:
   DHCPv6 Client DUID..............: 00-01-00-01-8D-87-E3-58-00-90-0C-13-63-D1
   DNS Servers.....................: ::
                                     192.168.50.10

Bluetooth Connection:

   Connection-specific DNS Suffix..:
   Physical Address................: 0050.0F53.1CAC
   Link-local IPv6 Address.........: ::
   IPv6 Address....................: ::
   IPv4 Address....................: 0.0.0.0
   Subnet Mask.....................: 0.0.0.0
   Default Gateway.................: ::
                                     0.0.0.0
   DHCP Servers....................: 0.0.0.0
   DHCPv6 IAID.....................:
   DHCPv6 Client DUID..............: 00-01-00-01-8D-87-E3-58-00-90-0C-13-63-D1
   DNS Servers.....................: ::
                                     192.168.50.10
```

### 5.3 Active NAT/PAT Verification (Replaces `09_nat_pat.png`)

_(First open `http://198.51.100.10` from `BR-PC3` or `HQ-PC1`, then immediately run both commands on `R-HQ2`!)_

- [ ] **Device:** `R-HQ2` (Privileged EXEC mode `#`)
- **Commands:** `show ip nat translations` and `show ip nat statistics`

```text
Pro  Inside global     Inside local       Outside local      Outside global
tcp 203.0.113.2:1025   192.168.70.21:1025 198.51.100.10:80   198.51.100.10:80
tcp 203.0.113.2:1027   192.168.70.21:1027 198.51.100.10:80   198.51.100.10:80
```

```text
Pro  Inside global     Inside local       Outside local      Outside global
tcp 203.0.113.2:1025   192.168.70.21:1025 198.51.100.10:80   198.51.100.10:80
tcp 203.0.113.2:1027   192.168.70.21:1027 198.51.100.10:80   198.51.100.10:80

R-HQ2#show ip nat statistics
Total translations: 2 (0 static, 2 dynamic, 2 extended)
Outside Interfaces: GigabitEthernet0/2
Inside Interfaces: GigabitEthernet0/0 , GigabitEthernet0/1
Hits: 16  Misses: 2
Expired translations: 0
Dynamic mappings:
```

### 5.4 ACL Match Counters Verification (Replaces `10_acl_hits.png`)

_(Run after completing Tests #4, #12, #13, #14, and #16 in Part 4 so both `deny` and `permit` rules show match counts!)_

- [ ] **Device:** `R-HQ1` (Privileged EXEC mode `#`)
- **Command:** `show access-lists`

```text
Extended IP access list ENGINEERING-IN
    10 deny tcp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 eq www (24 match(es))
    20 permit ip any any (29 match(es))
```

- [ ] **Device:** `R-BR1` (Privileged EXEC mode `#`)
- **Command:** `show access-lists`

```text
Extended IP access list BRANCH-STUDENTS-IN
    10 deny ip 192.168.70.0 0.0.0.255 192.168.10.0 0.0.0.255 (8 match(es))
    20 permit tcp 192.168.70.0 0.0.0.255 host 192.168.50.10 eq www (10 match(es))
    30 permit udp 192.168.70.0 0.0.0.255 host 192.168.50.10 eq domain (3 match(es))
    40 permit tcp 192.168.70.0 0.0.0.255 host 192.168.50.10 eq domain
    50 permit ip any any (24 match(es))
```

### 5.5 Troubleshooting Verification (Replaces `14_troubleshooting.png`)

- [ ] **Device:** `R-HQ2` (Privileged EXEC mode `#`)
- **Command:** `show ip route` _(confirms `Gateway of last resort is 203.0.113.1` and `S_ 0.0.0.0/0 [1/0] via 203.0.113.1`)*
*(Already available in `Group12_CommandEvidence.md` — only paste below if you also want to include a "before fix" snippet or additional troubleshooting case.)\*

```text
[OPTIONAL — PASTE BEFORE/AFTER OUTPUT OR LEAVE AS IS TO USE R-HQ2 show ip route FROM CommandEvidence]
```

---

## Part 6 — Final Handoff & PDF Build

- [ ] Confirm all `[FILL ID HERE]`, `[PASS/FAIL]`, and `[PASTE OUTPUT HERE]` sections above are completed.
- [ ] Confirm `document/screenshots/` contains:
  - `01_topology.png`
  - `05_dns_verification.png`
  - `06_http_internal.png`
  - `07_http_admin.png`
  - `08_http_internet.png`
  - `11_acl_engineering.png`
- [ ] Notify me to update `document/Group12_EnterpriseNetwork_Documentation_Reviewed.tex` with all results, replace CLI `\shotbox` entries with `lstlisting` blocks, verify zero `\tbd` tags remain, and compile `Group12_Documentation.pdf` (`xelatex`).
