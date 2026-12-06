# Group12_CommandEvidence

---

# ROUTERS

## R-HQ1

### show ip interface brief

```
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     unassigned      YES unset  up                    up
GigabitEthernet0/0.10  192.168.10.1    YES manual up                    up
GigabitEthernet0/0.20  192.168.20.1    YES manual up                    up
GigabitEthernet0/0.30  192.168.30.1    YES manual up                    up
GigabitEthernet0/0.50  192.168.50.1    YES manual up                    up
GigabitEthernet0/1     10.0.0.5        YES manual up                    up
GigabitEthernet0/2     unassigned      YES unset  administratively down down
Vlan1                  unassigned      YES unset  administratively down down
```

### show ip route

```
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is 10.0.0.6 to network 0.0.0.0

     10.0.0.0/8 is variably subnetted, 3 subnets, 2 masks
O       10.0.0.0/30 [110/2] via 10.0.0.6, 4294967274:4294967266:4294967279, GigabitEthernet0/1
C       10.0.0.4/30 is directly connected, GigabitEthernet0/1
L       10.0.0.5/32 is directly connected, GigabitEthernet0/1
     192.168.10.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.10.0/24 is directly connected, GigabitEthernet0/0.10
L       192.168.10.1/32 is directly connected, GigabitEthernet0/0.10
     192.168.20.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.20.0/24 is directly connected, GigabitEthernet0/0.20
L       192.168.20.1/32 is directly connected, GigabitEthernet0/0.20
     192.168.30.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.30.0/24 is directly connected, GigabitEthernet0/0.30
L       192.168.30.1/32 is directly connected, GigabitEthernet0/0.30
     192.168.50.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.50.0/24 is directly connected, GigabitEthernet0/0.50
L       192.168.50.1/32 is directly connected, GigabitEthernet0/0.50
O    192.168.60.0/24 [110/3] via 10.0.0.6, 4294967274:4294967266:4294967279, GigabitEthernet0/1
O    192.168.70.0/24 [110/3] via 10.0.0.6, 4294967274:4294967266:4294967279, GigabitEthernet0/1
O*E2 0.0.0.0/0 [110/1] via 10.0.0.6, 4294967274:4294967266:4294967279, GigabitEthernet0/1
```

### show ip ospf neighbor

```
Neighbor ID     Pri   State           Dead Time   Address         Interface
203.0.113.2       1   FULL/DR         00:00:39    10.0.0.6        GigabitEthernet0/1
```

### show ip protocols

```
Routing Protocol is "ospf 1"
  Outgoing update filter list for all interfaces is not set
  Incoming update filter list for all interfaces is not set
  Router ID 192.168.50.1
  Number of areas in this router is 1. 1 normal 0 stub 0 nssa
  Maximum path: 4
  Routing for Networks:
    192.168.0.0 0.0.63.255 area 0
    10.0.0.4 0.0.0.3 area 0
  Routing Information Sources:
    Gateway         Distance      Last Update
    192.168.50.1         110      00:00:32
    192.168.70.1         110      00:00:34
    203.0.113.2          110      00:00:32
  Distance: (default is 110)
```

### show ip dhcp binding

```
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
192.168.10.22    0030.F2D3.620B           --                     Automatic
192.168.10.21    000A.4171.6A7B           --                     Automatic
192.168.20.21    0040.0BE9.4AC2           --                     Automatic
192.168.20.22    0004.9A9A.40AB           --                     Automatic
192.168.30.22    0060.5C84.3135           --                     Automatic
192.168.30.21    00E0.A34D.3ECD           --                     Automatic
192.168.30.23    0001.6405.0011           --                     Automatic
```

### show access-lists

```
Extended IP access list ENGINEERING-IN
    10 deny tcp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 eq www
    20 permit ip any any (4 match(es))
```

### show running-config

```
[output]
```

---

## R-HQ2

### show ip interface brief

```
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     10.0.0.6        YES manual up                    up
GigabitEthernet0/1     10.0.0.1        YES manual up                    up
GigabitEthernet0/2     203.0.113.2     YES manual up                    up
Vlan1                  unassigned      YES unset  administratively down down
```

### show ip route

```
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is 203.0.113.1 to network 0.0.0.0

     10.0.0.0/8 is variably subnetted, 4 subnets, 2 masks
C       10.0.0.0/30 is directly connected, GigabitEthernet0/1
L       10.0.0.1/32 is directly connected, GigabitEthernet0/1
C       10.0.0.4/30 is directly connected, GigabitEthernet0/0
L       10.0.0.6/32 is directly connected, GigabitEthernet0/0
O    192.168.10.0/24 [110/2] via 10.0.0.5, 04:52:47, GigabitEthernet0/0
O    192.168.20.0/24 [110/2] via 10.0.0.5, 04:52:47, GigabitEthernet0/0
O    192.168.30.0/24 [110/2] via 10.0.0.5, 04:52:47, GigabitEthernet0/0
O    192.168.50.0/24 [110/2] via 10.0.0.5, 04:52:47, GigabitEthernet0/0
O    192.168.60.0/24 [110/2] via 10.0.0.2, 04:52:47, GigabitEthernet0/1
O    192.168.70.0/24 [110/2] via 10.0.0.2, 04:52:47, GigabitEthernet0/1
     203.0.113.0/24 is variably subnetted, 2 subnets, 2 masks
C       203.0.113.0/30 is directly connected, GigabitEthernet0/2
L       203.0.113.2/32 is directly connected, GigabitEthernet0/2
S*   0.0.0.0/0 [1/0] via 203.0.113.1
```

### show ip ospf neighbor

```
Neighbor ID     Pri   State           Dead Time   Address         Interface
192.168.70.1      1   FULL/BDR        00:00:30    10.0.0.2        GigabitEthernet0/1
192.168.50.1      1   FULL/BDR        00:00:30    10.0.0.5        GigabitEthernet0/0
```

### show ip protocols

```
Routing Protocol is "ospf 1"
  Outgoing update filter list for all interfaces is not set
  Incoming update filter list for all interfaces is not set
  Router ID 203.0.113.2
  It is an autonomous system boundary router
  Redistributing External Routes from,
  Number of areas in this router is 1. 1 normal 0 stub 0 nssa
  Maximum path: 4
  Routing for Networks:
    10.0.0.4 0.0.0.3 area 0
    10.0.0.0 0.0.0.3 area 0
  Routing Information Sources:
    Gateway         Distance      Last Update
    192.168.50.1         110      00:23:45
    192.168.70.1         110      00:23:45
    203.0.113.2          110      00:23:45
  Distance: (default is 110)
```

### show ip nat translations

```
[output]
```

### show ip nat statistics

```
Total translations: 0 (0 static, 0 dynamic, 0 extended)
Outside Interfaces: GigabitEthernet0/2
Inside Interfaces: GigabitEthernet0/0 , GigabitEthernet0/1
Hits: 0  Misses: 4
Expired translations: 0
Dynamic mappings:
```

### show access-lists

```
Total translations: 0 (0 static, 0 dynamic, 0 extended)
Outside Interfaces: GigabitEthernet0/2
Inside Interfaces: GigabitEthernet0/0 , GigabitEthernet0/1
Hits: 0  Misses: 4
Expired translations: 0
Dynamic mappings:
R-HQ2#show access-lists
Standard IP access list PAT-LANS
    10 permit 192.168.10.0 0.0.0.255
    20 permit 192.168.20.0 0.0.0.255
    30 permit 192.168.30.0 0.0.0.255
    40 permit 192.168.50.0 0.0.0.255
    50 permit 192.168.60.0 0.0.0.255
    60 permit 192.168.70.0 0.0.0.255
```

### show running-config

```
Building configuration...

Current configuration : 1243 bytes
!
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname R-HQ2
!
!
!
!
!
!
!
!
ip cef
no ipv6 cef
!
!
!
!
license udi pid CISCO2911/K9 sn FTX152465JL-
!
!
!
!
!
!
!
!
!
!
!
!
!
spanning-tree mode pvst
!
!
!
!
!
!
interface GigabitEthernet0/0
 ip address 10.0.0.6 255.255.255.252
 ip nat inside
 duplex auto
 speed auto
!
interface GigabitEthernet0/1
 ip address 10.0.0.1 255.255.255.252
 ip nat inside
 duplex auto
 speed auto
!
interface GigabitEthernet0/2
 ip address 203.0.113.2 255.255.255.252
 ip nat outside
 duplex auto
 speed auto
!
interface Vlan1
 no ip address
 shutdown
!
router ospf 1
 log-adjacency-changes
 network 10.0.0.4 0.0.0.3 area 0
 network 10.0.0.0 0.0.0.3 area 0
 default-information originate
!
ip nat inside source list PAT-LANS interface GigabitEthernet0/2 overload
ip classless
ip route 0.0.0.0 0.0.0.0 203.0.113.1
!
ip flow-export version 9
!
!
ip access-list standard PAT-LANS
 permit 192.168.10.0 0.0.0.255
 permit 192.168.20.0 0.0.0.255
 permit 192.168.30.0 0.0.0.255
 permit 192.168.50.0 0.0.0.255
 permit 192.168.60.0 0.0.0.255
 permit 192.168.70.0 0.0.0.255
!
!
!
!
!
line con 0
!
line aux 0
!
line vty 0 4
 login
!
!
!
end
```

---

## R-BR1

### show ip interface brief

```
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     unassigned      YES unset  up                    up
GigabitEthernet0/0.60  192.168.60.1    YES manual up                    up
GigabitEthernet0/0.70  192.168.70.1    YES manual up                    up
GigabitEthernet0/1     10.0.0.2        YES manual up                    up
GigabitEthernet0/2     unassigned      YES unset  administratively down down
Vlan1                  unassigned      YES unset  administratively down down
```

### show ip route

```
     10.0.0.0/8 is variably subnetted, 3 subnets, 2 masks
C       10.0.0.0/30 is directly connected, GigabitEthernet0/1
L       10.0.0.2/32 is directly connected, GigabitEthernet0/1
O       10.0.0.4/30 [110/2] via 10.0.0.1, 00:21:44, GigabitEthernet0/1
O    192.168.10.0/24 [110/3] via 10.0.0.1, 00:21:44, GigabitEthernet0/1
O    192.168.20.0/24 [110/3] via 10.0.0.1, 00:21:44, GigabitEthernet0/1
O    192.168.30.0/24 [110/3] via 10.0.0.1, 00:21:44, GigabitEthernet0/1
O    192.168.50.0/24 [110/3] via 10.0.0.1, 00:21:44, GigabitEthernet0/1
     192.168.60.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.60.0/24 is directly connected, GigabitEthernet0/0.60
L       192.168.60.1/32 is directly connected, GigabitEthernet0/0.60
     192.168.70.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.70.0/24 is directly connected, GigabitEthernet0/0.70
L       192.168.70.1/32 is directly connected, GigabitEthernet0/0.70
```

### show ip ospf neighbor

```
Neighbor ID     Pri   State           Dead Time   Address         Interface
203.0.113.2       1   FULL/DR         00:00:32    10.0.0.1        GigabitEthernet0/1
```

### show ip protocols

```
Routing Protocol is "ospf 1"
  Outgoing update filter list for all interfaces is not set
  Incoming update filter list for all interfaces is not set
  Router ID 192.168.70.1
  Number of areas in this router is 1. 1 normal 0 stub 0 nssa
  Maximum path: 4
  Routing for Networks:
    192.168.0.0 0.0.127.255 area 0
    10.0.0.0 0.0.0.3 area 0
  Routing Information Sources:
    Gateway         Distance      Last Update
    192.168.50.1         110      00:24:40
    192.168.70.1         110      00:22:26
    203.0.113.2          110      00:22:26
  Distance: (default is 110)
```

### show ip dhcp binding

```
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
192.168.60.21    0090.0C13.63D1           --                     Automatic
192.168.60.22    0030.F2E6.B788           --                     Automatic
192.168.70.21    00D0.BC41.758E           --                     Automatic
192.168.70.22    0001.96D3.1CE1           --                     Automatic
```

### show access-lists

```
Extended IP access list BRANCH-STUDENTS-IN
    10 deny ip 192.168.70.0 0.0.0.255 192.168.10.0 0.0.0.255
    20 permit tcp 192.168.70.0 0.0.0.255 host 192.168.50.10 eq www
    30 permit udp 192.168.70.0 0.0.0.255 host 192.168.50.10 eq domain
    40 permit tcp 192.168.70.0 0.0.0.255 host 192.168.50.10 eq domain
    50 permit ip any any (4 match(es))
```

### show running-config

```
[output]
```

---

## R-ISP

### show ip interface brief

```

Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     203.0.113.1     YES manual up                    up
GigabitEthernet0/1     198.51.100.1    YES manual up                    up
GigabitEthernet0/2     unassigned      YES unset  administratively down down
Vlan1                  unassigned      YES unset  administratively down down
```

### show ip route

```

     198.51.100.0/24 is variably subnetted, 2 subnets, 2 masks
C       198.51.100.0/24 is directly connected, GigabitEthernet0/1
L       198.51.100.1/32 is directly connected, GigabitEthernet0/1
     203.0.113.0/24 is variably subnetted, 2 subnets, 2 masks
C       203.0.113.0/30 is directly connected, GigabitEthernet0/0
L       203.0.113.1/32 is directly connected, GigabitEthernet0/0
```

### show running-config

```
[output]
```

---

# SWITCHES

## SW-HQ1

### show vlan brief

```
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/6, Fa0/7, Fa0/8, Fa0/9
                                                Fa0/10, Fa0/11, Fa0/12, Fa0/13
                                                Fa0/14, Fa0/15, Fa0/16, Fa0/17
                                                Fa0/18, Fa0/19, Fa0/20, Fa0/21
                                                Fa0/22, Fa0/23, Fa0/24
10   ADMIN                            active    Fa0/1, Fa0/2, Fa0/5
20   ENGINEERING                      active    Fa0/3
30   IT                               active    Fa0/4
50   SERVERS                          active
1002 fddi-default                     active
1003 token-ring-default               active
1004 fddinet-default                  active
1005 trnet-default                    active
```

### show interfaces trunk

```
Port        Mode         Encapsulation  Status        Native vlan
Gig0/1      on           802.1q         trunking      1
Gig0/2      on           802.1q         trunking      1

Port        Vlans allowed on trunk
Gig0/1      1-1005
Gig0/2      1-1005

Port        Vlans allowed and active in management domain
Gig0/1      1,10,20,30,50
Gig0/2      1,10,20,30,50

Port        Vlans in spanning tree forwarding state and not pruned
Gig0/1      1,10,20,30,50
Gig0/2      1,10,20,30,50
```

### show mac address-table

```
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0000.0c2b.5719    DYNAMIC     Gig0/2
   1    0090.2b80.6001    DYNAMIC     Gig0/1
  10    0090.2b80.6001    DYNAMIC     Gig0/1
  20    0090.2b80.6001    DYNAMIC     Gig0/1
  30    0090.2b80.6001    DYNAMIC     Gig0/1
  50    0090.2b80.6001    DYNAMIC     Gig0/1
```

### show running-config

```
[output]
```

---

## SW-HQ2

### show vlan brief

```
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/5, Fa0/6, Fa0/7, Fa0/8
                                                Fa0/9, Fa0/10, Fa0/11, Fa0/12
                                                Fa0/13, Fa0/14, Fa0/15, Fa0/16
                                                Fa0/17, Fa0/18, Fa0/19, Fa0/20
                                                Fa0/21, Fa0/22, Fa0/23, Fa0/24
                                                Gig0/2
10   ADMIN                            active
20   ENGINEERING                      active    Fa0/1
30   IT                               active    Fa0/2, Fa0/3
50   SERVERS                          active    Fa0/4
1002 fddi-default                     active
1003 token-ring-default               active
1004 fddinet-default                  active
1005 trnet-default                    active
```

### show interfaces trunk

```
Port        Mode         Encapsulation  Status        Native vlan
Gig0/1      on           802.1q         trunking      1

Port        Vlans allowed on trunk
Gig0/1      1-1005

Port        Vlans allowed and active in management domain
Gig0/1      1,10,20,30,50

Port        Vlans in spanning tree forwarding state and not pruned
Gig0/1      1,10,20,30,50

```

### show mac address-table

```
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0002.4ab3.d61a    DYNAMIC     Gig0/1
  10    0002.4ab3.d61a    DYNAMIC     Gig0/1
  10    0090.2b80.6001    DYNAMIC     Gig0/1
  20    0002.4ab3.d61a    DYNAMIC     Gig0/1
  20    0090.2b80.6001    DYNAMIC     Gig0/1
  30    0002.4ab3.d61a    DYNAMIC     Gig0/1
  30    0090.2b80.6001    DYNAMIC     Gig0/1
  50    0002.4ab3.d61a    DYNAMIC     Gig0/1
  50    0090.2b80.6001    DYNAMIC     Gig0/1
```

### show running-config

```
[output]
```

---

## SW-BR1

### show vlan brief

```
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/3, Fa0/4, Fa0/5, Fa0/6
                                                Fa0/7, Fa0/8, Fa0/9, Fa0/10
                                                Fa0/11, Fa0/12, Fa0/13, Fa0/14
                                                Fa0/15, Fa0/16, Fa0/17, Fa0/18
                                                Fa0/19, Fa0/20, Fa0/21, Fa0/22
                                                Fa0/23, Fa0/24
60   BRANCH-STAFF                     active    Fa0/1, Fa0/2
70   BRANCH-STUDENTS                  active
1002 fddi-default                     active
1003 token-ring-default               active
1004 fddinet-default                  active
1005 trnet-default                    active
```

### show interfaces trunk

```

Port        Mode         Encapsulation  Status        Native vlan
Gig0/1      on           802.1q         trunking      1
Gig0/2      on           802.1q         trunking      1

Port        Vlans allowed on trunk
Gig0/1      1-1005
Gig0/2      1-1005

Port        Vlans allowed and active in management domain
Gig0/1      1,60,70
Gig0/2      1,60,70

Port        Vlans in spanning tree forwarding state and not pruned
Gig0/1      1,60,70
Gig0/2      1,60,70

```

### show mac address-table

```
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0001.c725.6719    DYNAMIC     Gig0/2
   1    000b.be0c.a301    DYNAMIC     Gig0/1
  60    000b.be0c.a301    DYNAMIC     Gig0/1
  70    000b.be0c.a301    DYNAMIC     Gig0/1
```

### show running-config

```
[output]
```

---

## SW-BR2

### show vlan brief

```
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/3, Fa0/4, Fa0/5, Fa0/6
                                                Fa0/7, Fa0/8, Fa0/9, Fa0/10
                                                Fa0/11, Fa0/12, Fa0/13, Fa0/14
                                                Fa0/15, Fa0/16, Fa0/17, Fa0/18
                                                Fa0/19, Fa0/20, Fa0/21, Fa0/22
                                                Fa0/23, Fa0/24, Gig0/2
60   BRANCH-STAFF                     active
70   BRANCH-STUDENTS                  active    Fa0/1, Fa0/2
1002 fddi-default                     active
1003 token-ring-default               active
1004 fddinet-default                  active
1005 trnet-default                    active
```

### show interfaces trunk

```
Port        Mode         Encapsulation  Status        Native vlan
Gig0/1      on           802.1q         trunking      1

Port        Vlans allowed on trunk
Gig0/1      1-1005

Port        Vlans allowed and active in management domain
Gig0/1      1,60,70

Port        Vlans in spanning tree forwarding state and not pruned
Gig0/1      1,60,70

```

### show mac address-table

```
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0050.0f37.261a    DYNAMIC     Gig0/1
  60    000b.be0c.a301    DYNAMIC     Gig0/1
  60    0050.0f37.261a    DYNAMIC     Gig0/1
  70    000b.be0c.a301    DYNAMIC     Gig0/1
  70    0050.0f37.261a    DYNAMIC     Gig0/1
```

### show running-config

```
[output]
```

---
