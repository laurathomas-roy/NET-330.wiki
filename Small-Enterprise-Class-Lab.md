# Lab Overview

For this lab, we designed a built a small enterprise network in Packet Tracer for a community healthcare facility.

# Pre-Lab
First, I opened Packet Tracer and navigated to Options -> Preferences -> Miscellaneous. From here, I set my Auto File Backup Interval to one minute. I saved my workspace as NET-330-Lab-5-1-Laura!

# Lab Procedure
## Design
I first designed my network on 10.23.0.0/8 (used my birthday for the second octet). I used the following subnets:


    Default Subnet (VLAN 1) used for networking services such as DHCP and DNS (150 IP's)
    "Clinic" VLAN used for Dr.'s and Nurses (300 IP's)
    "Visitor" VLAN used by patients and guests (300 IP's)
    "Office" VLAN used for administrative staff (300 IP's)
    "Counseling" VLAN used by mental health practice (150 IPs)


<img width="1268" height="131" alt="image" src="https://github.com/user-attachments/assets/041da674-0ab1-4db5-a9e0-c85dbf378b99" />

I then took my table over to Packet Tracer, where I designed the network! I created a Border/Distribution layer with a 3560 MLS, a Core layer with three 2960 switches, and an Edge Layer with seven 2960 switches. 

## Build
Now, to configure. First, the Hospital Router:

- enable routing (ip routing)
- add VLANs to router
- add IP addresses to VLAN interfaces

# Notes/Troubleshooting
* 

### **This concludes my work for this lab!**
