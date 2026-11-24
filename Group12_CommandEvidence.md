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
     10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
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
```

### show ip ospf neighbor

```
[output]
```

### show ip protocols

```
[output]
```

### show ip dhcp binding

```
[output]
```

### show access-lists

```
[output]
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

     10.0.0.0/8 is variably subnetted, 4 subnets, 2 masks
C       10.0.0.0/30 is directly connected, GigabitEthernet0/1
L       10.0.0.1/32 is directly connected, GigabitEthernet0/1
C       10.0.0.4/30 is directly connected, GigabitEthernet0/0
L       10.0.0.6/32 is directly connected, GigabitEthernet0/0
     203.0.113.0/24 is variably subnetted, 2 subnets, 2 masks
C       203.0.113.0/30 is directly connected, GigabitEthernet0/2
L       203.0.113.2/32 is directly connected, GigabitEthernet0/2
```

### show ip ospf neighbor

```
[output]
```

### show ip protocols

```
[output]
```

### show ip nat translations

```
[output]
```

### show ip nat statistics

```
[output]
```

### show access-lists

```
[output]
```

### show running-config

```
[output]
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

     10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       10.0.0.0/30 is directly connected, GigabitEthernet0/1
L       10.0.0.2/32 is directly connected, GigabitEthernet0/1
     192.168.60.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.60.0/24 is directly connected, GigabitEthernet0/0.60
L       192.168.60.1/32 is directly connected, GigabitEthernet0/0.60
     192.168.70.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.70.0/24 is directly connected, GigabitEthernet0/0.70
L       192.168.70.1/32 is directly connected, GigabitEthernet0/0.70

```

### show ip ospf neighbor

```
[output]
```

### show ip protocols

```
[output]
```

### show ip dhcp binding

```
[output]
```

### show access-lists

```
[output]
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
[output]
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
[output]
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
[output]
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
[output]
```

### show running-config

```
[output]
```

---