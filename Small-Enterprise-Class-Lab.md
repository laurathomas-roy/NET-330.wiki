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

## Build
I then took my table over to Packet Tracer, where I designed the network! I created a Border/Distribution layer, Core layer, and Edge layer configured as such:

<img width="912" height="388" alt="image" src="https://github.com/user-attachments/assets/b7ecc43f-0be2-490a-821d-b37053717c64" />

### Configure Hospital Router
Now, to configure. First, the Hospital Router:

- enable routing (ip routing)
- add VLANs to router (via VLAN database)

<img width="141" height="122" alt="image" src="https://github.com/user-attachments/assets/37b530cd-21d7-44f1-abd2-ec9dd98575c5" />

- add IP addresses to VLAN interfaces

<img width="421" height="290" alt="image" src="https://github.com/user-attachments/assets/997b0824-3b3b-4d92-ac8e-8e039a91e213" />

> remember to use the `no shutdown` command on VLAN 1, as it is default down on the router!

- configure trunk ports to connect to core switches

<img width="452" height="262" alt="image" src="https://github.com/user-attachments/assets/725c70b9-a2a7-4b07-bb83-b374e056c0be" />

> copy run start to save config!

### Configure North/South-Core Switch 

On VLAN Database, I added the VLANs (110-130) and configured the first and second port to be a trunk port. 

### Configure North/South Wing Edge Switch 

I first added VLANs 110-130 to the VLAN Database. I then assigned ports to each VLAN: 6 clinic, 6 office, and 4 visitor:

<img width="471" height="81" alt="image" src="https://github.com/user-attachments/assets/b25c1cd2-9567-49c4-b662-f2c504d2b704" />

Lastly, I configured the trunk port to connect to the core switch (VLANs 110-130).

### Configure Data-Center-Core switch
The Date-Center-Core switch only uses VLAN 1, so config is minimal. 

- Connect Data-Center-Core to router (trunk not required)

### Configure DHCP Server
I first assigned my DHCP server to the proper address, `10.23.7.2`, with a default gateway of `10.23.7.1`.

Next, I created DHCP pools for the client VLANs. I navigated to Services > DHCP > turned service "ON". I created four pools: 1, 110, 120, and 130.

<img width="764" height="182" alt="image" src="https://github.com/user-attachments/assets/5d807853-b9ac-4995-b528-621b0454b650" />

I then connected the server to the Date-Center-Core switch!

Lastly, on Hospital Router, I added the following helper configurations:

<img width="316" height="120" alt="image" src="https://github.com/user-attachments/assets/71c1eeb4-07e3-43c2-9b9c-7f4b16bccf75" />

> At this point in the lab, I started over so VLANs are different! Sorry!

I now get correct DHCP assignments!

<img width="561" height="477" alt="image" src="https://github.com/user-attachments/assets/44cb197b-15ba-4ab1-a12a-9e9c51fc2ff3" />

Below shows two PCs on different subnets pinging one another:

<img width="1123" height="825" alt="image" src="https://github.com/user-attachments/assets/18b76c81-3dae-40e5-87bd-714fedab6c85" />


### Configure clients in South Wing Core/Edge
Now that I have DHCP working, I can configure the clients in South Wing Core/Edge. I added VLANs and configured the interface range for VLAN assignments. I can now ping between North and South!

<img width="719" height="346" alt="image" src="https://github.com/user-attachments/assets/04ad1270-c207-4e20-aeb8-fc259b0c8ea4" />

### Configure DNS
Lastly, DNS! I assigned the DNS server an IP address of `10.23.7.3`. I then enabled DNS services and created two A records for my servers:

<img width="657" height="253" alt="image" src="https://github.com/user-attachments/assets/53ae1769-4e79-4ced-9b69-9cdb259b0471" />

I lastly updated the DHCP server to assign DNS server to clients:

<img width="757" height="206" alt="image" src="https://github.com/user-attachments/assets/f584d911-4641-42e7-b578-df013c72f8bd" />

I verified that clients can now resolve server IPs:

`ipconfig /release`<br>
`ipconfig /renew`

<img width="493" height="430" alt="image" src="https://github.com/user-attachments/assets/2836d06f-410d-4b24-9c82-fbec46d6a1d1" />

YAY!!!

# Notes/Troubleshooting
* I had to start this lab over because things got too confusing and I was doing it while sick. After coming back to it and taking a look at my notes, I had a much easier time completing it!

### **This concludes my work for this lab!**
