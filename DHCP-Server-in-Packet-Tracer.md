# Lab Overview

For this lab, we redesigned our network from week two to have a DHCP server!

# Lab Prep
Prior to this lab, I completed a mini-assignment consisting of adding a server directly to the East-Core-Switch on the mgmt VLAN (1).

First, I placed a generic server (from End Devices) next to East-Core-Switch. I gave the server an IP address of `10.20.10.2/24` and set the gateway to `10.23.10.1`. I then configured the East-Core-Switch FastEthernet0/3 to be an access port on VLAN 1:

`interface FastEthernet0/3`<br>
`switchport access vlan 1`

I then assigned an IP address from my mgmt VLAN subnet to East-Core-Switch:

`interface vlan 1`<br>
`ip address 10.23.10.1 255.255.255.0`<br>
`no shutdown`

> DO THIS FOR ALL VLANS PLEASE!!!!!!!!!

Lastly, I connected the server to the East-Core-Switch using a Copper Straight-Through. I can now ping between my server, the router, and other IPs on the network!

<img width="617" height="431" alt="image" src="https://github.com/user-attachments/assets/900db79b-6912-4a04-9556-925b166b8638" />

# Lab Procedure
Now, the real lab starts. I started by opening my Subnet Table that I made for last week's lab. With this open, I began to configure the DHCP server.

## Configuring the DHCP Server
First, I renamed the generic server I enabled in the Lab Prep to DHCP-01. Then, I navigated to DHCP-01 -> Services -> DHCP, and I changed the start address of serverPool to 100 in the last octet:

<img width="674" height="259" alt="image" src="https://github.com/user-attachments/assets/e7efda12-cc9e-4195-b83d-809fcbc8a75e" />

> serverPool is the Default Pool and can't be removed! We will be using this pool for VLAN 1 management.

After this, I created a Pool for each of my FacStaff, Student, Lab1, and Lab2 VLANs. Make sure:

    The default gateway is the router address for that VLAN
    Double-check the subnet mask for the VLAN!
    Try to get max users as close as in subnet table

<img width="754" height="204" alt="image" src="https://github.com/user-attachments/assets/1c74b486-3492-4bd3-9fec-605738d7c619" />

## Testing DHCP Server
Turning on the service, I tested the DHCP server by directly connecting a workstation to the East-Core-Switch on the FA0/4 interface. Looking at the IP configuration after a few seconds, I can see that an IP address was leased by my DHCP server on the mgmt VLAN!

<img width="761" height="120" alt="image" src="https://github.com/user-attachments/assets/b087e388-7340-42e4-8f33-666cdd3b2bb7" />

## Configure DHCP Relay
The East-Core-Switch is the router for my VLANs. **DHCP requests are broadcasts and cannot access a router without help.** To get DHCP broadcasts from my user VLANs (100,110,130,140), I need to tell the router to forward them to the DHCP server. I can do this via the `ip helper-address` vlan interface configuration. 

From the East-Core-Switch:

`enable`<br>
`interface vlan 100*` *(changes based on VLAN worked on)<br>
`ip helper-address 10.23.10.2` (DHCP IP)

## Configure Clients to use DHCP
Going into the configuration of my Admin, Student, and Lab workstations, I changed all of the gateways from static to DHCP.

After a terrible 40 minutes of troubleshooting, all of my devices got DHCP addresses and were able to ping each other!

<img width="748" height="202" alt="image" src="https://github.com/user-attachments/assets/407655d7-bc8c-4453-bed1-d81f500b7b46" />

<img width="745" height="656" alt="image" src="https://github.com/user-attachments/assets/2003a663-072e-497e-a2bb-eb6e3d0b9c9b" />

# Troubleshooting
* During the Lab Prep, I accidentally did not set the IP addresses for all of the VLANs on the East-Core-Switch, just the mgmt VLAN. After I figured out these were not configured properly, it was an easy fix and DHCP worked properly.

### **This concludes my work for this lab!**