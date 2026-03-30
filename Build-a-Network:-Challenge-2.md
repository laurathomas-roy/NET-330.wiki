# Lab Overview

For this lab, we continued configuring our Foster 202 Network, while now introducing Border Gateway Protocol, or BGP, into the enterprise.

<img width="1413" height="722" alt="image" src="https://github.com/user-attachments/assets/689d6ef6-98a2-4815-9c49-6b5056d27f71" />

# Lab Procedure
I configured the routers as such:

BTV Router:

    enable
    conf t
    interface fa0/1
    ip address 192.168.2.2 255.255.255.0
    ip route 0.0.0.0 0.0.0.0 192.168.2.1
    no shutdown

    router bgp 3033
    neighbor 192.168.2.1 remote-as 1010
    redistribute ospf 1
    network 192.168.2.0 mask 255.255.255.252

Vermont ISP:

    enable
    conf t
    interface fa0/0
    ip address 192.168.1.1 255.255.255.252
    no shutdown
    interface fa0/1
    ip address 192.168.2.1 255.255.255.252
    no shutdown

    router bgp 1010
    neighbor 192.168.2.2 remote-as 3033
    neighbor 192.168.1.2 remote-as 2054
    network 192.168.1.0 mask 255.255.255.252

Pacific ISP:

    enable
    conf t
    interface fa0/0
    ip address 192.168.1.2 255.255.255.252
    no shutdown
    interface fa0/1
    ip address 192.168.3.1 255.255.255.252
    no shutdown
    interface Serial 0/1/0
    ip address 192.168.4.1 255.255.255.252
    no shutdown

    router bgp 2054
    neighbor 192.168.1.1 remote-as 1010
    neighbor 192.168.3.2 remote-as 34908
    neighbor 192.168.4.2 remote-as 5132
    network 192.168.3.0 mask 255.255.255.252
    network 192.168.4.0 mask 255.255.255.252

Partner Router:

    enable
    conf t
    interface fa0/0
    ip address 192.168.3.2 255.255.255.252
    no shutdown
    interface fa0/1
    ip address 10.15.6.1 255.255.255.0
    no shutdown
    
    router bgp 34908
    neighbor 192.168.3.1 remote-as 2054
    network 10.15.6.0 mask 255.255.255.0

Customer Router:

    enable
    conf t
    interface fa0/0
    ip address 10.200.24.1 255.255.255.0
    no shutdown
    interface Serial 0/1/0
    ip address 192.168.4.2 255.255.255.252
    no shutdown

    router bgp 5132
    neighbor 192.168.4.1 remote-as 2054
    network 10.200.24.0 mask 255.255.255.0

The Customer PC is now able to ping the Data-Center Station!

<img width="1434" height="511" alt="image" src="https://github.com/user-attachments/assets/26812644-f72a-46b9-82e6-48c693571864" />

Below show the `sh ip route` results for the different routers:

BTV-Router:

<img width="668" height="452" alt="image" src="https://github.com/user-attachments/assets/0c21863b-fc8b-4517-844e-afdce9bff9bb" />

Vermont ISP:

<img width="675" height="465" alt="image" src="https://github.com/user-attachments/assets/4f635692-3838-4be6-b117-329db80b129c" />

Pacific ISP:

<img width="667" height="431" alt="image" src="https://github.com/user-attachments/assets/6dbe98b4-ad8d-4ea6-b258-2f5fe3350eea" />

### **This concludes my work for this lab!**