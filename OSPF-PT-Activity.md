# Lab Overview

For this lab, we configured OSPF for a small enterprise with 4 routers.

# Lab Procedure

| Network Name                | Network Address | Subnet Mask     | Default Gateway | Router Acting as Gateway |
|-----------------------------|-----------------|-----------------|-----------------|--------------------------|
| Border to Data Center       | 10.23.1.0       | 255.255.255.248 | 10.23.1.1       | Border                   |
| East-Router2 to Data Center | 10.23.1.20      | 255.255.255.252 | 10.23.1.21      | East-Router              |
| Data Center to West Router4 | 10.23.1.32      | 255.255.255.252 | 10.23.1.33      | Data Center-Router       |
| East                        | 10.23.20.0      | 255.255.255.0   | 10.23.20.1      | East-Router              |
| West                        | 10.23.40.0      | 255.255.255.0   | 10.23.40.1      | West-Router              |

### Edge Configuration

**West-PC**:
- IP 10.23.40.100/24
- Default GW 10.23.40.1

**East-PC**:
- IP 10.23.20.100/24
- Default GW 10.23.20.1

### Router Configuration

First I turned on the required interfaces on the routers to make the connections green/orange:

<img width="568" height="275" alt="image" src="https://github.com/user-attachments/assets/a9421279-cc54-413d-a789-83bc1a9b8f03" />

Next, I set the following router configurations for each of the routers:

**West-Router4**:

    gig0/0: 10.23.1.34/30 (DataCenter-Router3)
    gig0/1: 10.23.40.1/24 (West-Switch)

**East-Router2**:

    gig0/0: 10.23.1.22/30 (DataCenter-Router3)
    gig0/1: 10.23.20.1/24 (East-Switch)

**DataCenter-Router3**:

    gig0/0: 10.23.1.21/30 (East-Router2)
    gig0/1: 10.23.1.33/30 (West-Router4)
    gig0/2: 10.23.1.2/30 (Border-Router1)

**Border-Router1**:

    gig0/9: 10.23.1.1/30 (DataCenter-Router3)

### OSPF
On every router, `router ospf 1` to create the OSPF instance. Next, on every router, advertising area 0 to all connected networks:

**West-Router4**:

    network 10.23.1.32 0.0.0.3 area 0
    network 10.23.40.0 0.0.0.255 area 0

**East-Router2**:

    network 10.23.1.20 0.0.0.3 area 0
    network 10.23.20.0 0.0.0.255 area 0

**DataCenter-Router3**:

    network 10.23.1.20 0.0.0.3 area 0
    network 10.23.1.32 0.0.0.3 area 0
    network 10.23.1.0 0.0.0.3 area 0

**Border-Router1**:

    network 10.23.1.0 0.0.0.3 area 0

East PC can now ping West PC!

<img width="487" height="77" alt="image" src="https://github.com/user-attachments/assets/03b25b1e-8520-4ba6-8008-ee4ecd4a3735" />

Outputs of `sh ip route` on the Data Center router, showing all of the networks in the table with East and West being acquired through OSPF:

<img width="531" height="265" alt="image" src="https://github.com/user-attachments/assets/4b8df73d-ba2f-47c8-a9a0-02f32fcf436b" />

### OSPF Authentication
For my authentication method, I am going to use Type 1, or cleartext password. On each router, I did the following:

**West-Router4**:

    interface gig0/0
    ip ospf message-digest-key 1 md5 passwordOne
    ip ospf authentication message-digest

**East-Router2**:

    interface gig0/0
    ip ospf message-digest-key 1 md5 passwordTwo
    ip ospf authentication message-digest

**DataCenter-Router3**:

    interface gig0/0
    ip ospf message-digest-key 1 md5 passwordTwo
    ip ospf authentication message-digest
    interface gig0/1
    ip ospf message-digest-key 1 md5 passwordOne
    ip ospf authentication message-digest
    interface gig0/2
    ip ospf message-digest-key 1 md5 passwordThree
    ip ospf authentication message-digest

**Border-Router1**:

    interface gig0/0
    ip ospf message-digest-key 1 md5 passwordThree
    ip ospf authentication message-digest

All configured!!

### **This concludes my work for this lab!**