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

Lastly, I connected the server to the East-Core-Switch using a Copper Straight-Through. I can now ping between my server, the router, and other IPs on the network!

<img width="617" height="431" alt="image" src="https://github.com/user-attachments/assets/900db79b-6912-4a04-9556-925b166b8638" />

# Lab Procedure
Now, the real lab starts.

https://docs.google.com/spreadsheets/d/1-TqSMIfWOZY33IyR2bAB4saLk4CHe3AB6L5irgkQ2WQ/edit?gid=957005703#gid=957005703

# Troubleshooting
* 

### **This concludes my work for this lab!**