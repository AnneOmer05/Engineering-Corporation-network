# DNS & HTTP Web Services

## What is DNS?
**DNS (Domain Name System)** translates human-readable domain names (such as `www.cmps301.local`) into IPv4 addresses (such as `192.168.50.10`) so users can access services by name instead of memorizing IP addresses.

In this network, **`DNS-WEB`** (`192.168.50.10`) acts as the internal DNS server for all DHCP clients and also hosts the internal web portal over **HTTP**.

---

## Project Configuration Steps

### 1. Configure `DNS-WEB` (Internal DNS + Web Server)
- **IP Configuration (Static):**
  - IPv4 Address: `192.168.50.10`
  - Subnet Mask: `255.255.255.0`
  - Default Gateway: `192.168.50.1`
  - DNS Server: `192.168.50.10`
- **Services → DNS (On):**
  - `www.cmps301.local` → `192.168.50.10` (A Record)
  - `dns.cmps301.local` → `192.168.50.10` (A Record)
  - `www.admin.local` → `192.168.10.10` (A Record)
- **Services → HTTP (On):**
  - Edited `index.html` to include `CMPS301 Engineering Corporation` and `Internal Network Web Portal`.

### 2. Configure `ADMIN-WEB` (Admin Web Server)
- **IP Configuration (Static):**
  - IPv4 Address: `192.168.10.10`
  - Subnet Mask: `255.255.255.0`
  - Default Gateway: `192.168.10.1`
  - DNS Server: `192.168.50.10`
- **Services → HTTP (On):**
  - Edited `index.html` to display `ADMIN-WEB Portal`.

### 3. Configure `INTERNET-SERVER` (External Web Server)
- **IP Configuration (Static):**
  - IPv4 Address: `198.51.100.10`
  - Subnet Mask: `255.255.255.0`
  - Default Gateway: `198.51.100.1`
- **Services → HTTP (On):**
  - Edited `index.html` to display `CMPS301 External Internet Server`.

---

## Verification

Tested from an internal PC (**Desktop → Command Prompt**):

```text
C:\>nslookup www.cmps301.local
Server: [192.168.50.10]
Address: 192.168.50.10
Name: www.cmps301.local
Address: 192.168.50.10

C:\>nslookup dns.cmps301.local
Server: [192.168.50.10]
Address: 192.168.50.10
Name: dns.cmps301.local
Address: 192.168.50.10

C:\>nslookup www.admin.local
Server: [192.168.50.10]
Address: 192.168.50.10
Name: www.admin.local
Address: 192.168.10.10
```

- **HTTP Browser Tests:** `http://www.cmps301.local` and `http://www.admin.local` load their respective pages.
