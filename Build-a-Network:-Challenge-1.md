# Lab Overview

For this lab, we configured a network in Packet Tracer, preparing for the second challenge which incorporates BGP.

# Lab Procedure
## Configure Interfaces
Starting in Montreal, I configured the MTL-Router and Montreal Laptop so they can ping one another. I set their IPs to the ones labeled.

## Configure BTV MLS VLANs
I moved to the MLS and configured VLANs. The VLANs 5 (user) and 6 (dc) already exist, so I configured them to the correct ports as such:

    ip routing
    interface vlan 1
    no shutdown
    interface vlan 5
    ip address 172.16.5.1 255.255.255.0
    interface vlan 6
    ip address 172.16.6.1 255.255.255.0
    interface vlan 10
    ip address 172.16.10.2 255.255.255.0
    interface fa0/2
    switchport access vlan 5
    interface fa0/6
    switchport access vlan 6
    interface fa0/1
    switchport access vlan 10
    
## Configure OSPF Routing
I first set the serial interface on MTL-Router to `172.16.0.2/30` and turned it on. On the router:

    interface FastEthernet 0/0
    ip address 172.16.20.1 255.255.255.0
    router ospf 1
    network 172.16.20.0 0.0.0.255 area 0
    network 172.16.0.0 0.0.0.3 area 0

On the BTV MLS (I also swapped the fa0/1 to VLAN 10):

    router ospf 1
    network 172.16.5.0 0.0.0.255 area 0
    network 172.16.6.0 0.0.0.255 area 0
    network 172.16.10.0 0.0.0.255 area 0

On the BTV Router (I also assigned the serial interface to `172.16.0.1/30` and turned it on):

    interface FastEthernet 0/0
    ip address 172.16.10.1 255.255.255.0
    router ospf 1
    network 172.16.0.0 0.0.0.3 area 0
    network 172.16.10.0 0.0.0.255 area 0

## Ping/Command Checks

BTV-Router:

<img width="528" height="228" alt="image" src="https://github.com/user-attachments/assets/bde42a1b-e550-42f0-9d8d-78e8db3cb775" />

User Laptop to Montreal Laptop:

<img width="777" height="238" alt="image" src="https://github.com/user-attachments/assets/a226481b-dff2-4f69-b1be-889c52933595" />


### **This concludes my work for this lab!**