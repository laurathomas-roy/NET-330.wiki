# Lab Overview

For this lab, we designed a network for a school and built it in Packet tracer.

# Lab Procedure
For this, lab my assigned network is **10.23.0.0/16**. I made my table in Google Sheets:

<img width="1083" height="172" alt="{F13D6C0B-C1AB-40F4-BD2A-B898CE452496}" src="https://github.com/user-attachments/assets/576f1f10-9bce-48ba-9f46-02cd123f2735" />

After this, I moved onto configuring the network in Packet Tracer. Here's what the starting file looked like:

<img width="1355" height="577" alt="{B737E69D-075B-4456-B3CE-1A68B49CCF21}" src="https://github.com/user-attachments/assets/c3ea1567-8c0b-4b3a-87d9-87c57467ebdb" />

## Edge Configuration

Firstly, I configured the the edge switches, adding the vlans to the vlan database:

    100 and 110 to all
    130 (Lab1) in East-02 switch only
    140 (Lab2) in West-02 switch only

Then, I assigned the vlans accordingly:

    All edge switches assigned VLAN 100 (FacStaff) on ports 4-12 
    All edge switches assigned VLAN 110 (Student) on ports 13-20
    East-Edge-02 assigned VLAN 130 (Lab1) on ports 21-24
    West-Edge-02 assigned VLAN 140 (Lab2) on ports 21-24

> instead of doing it all manually, i can use the below commands to configure multiple ports at a time and define the vlan for all ports in the range!

`(config)interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)`<br>
`(config-if-range)switchport access vlan x (defines the vlan for all ports in the range)`

<img width="399" height="124" alt="image" src="https://github.com/user-attachments/assets/ed43d16e-8c13-4a86-bccc-be58c03890f0" />

## Configure End User Devices

Now, I need to assign the vlans on the end user devices:

        Assign FacStaff PC's IP's from VLAN 100 (make sure netmask and gateway are correct)
        Assign Student PC's IP's from VLAN 110
        Assign Lab PC's appropriate IP's

> i might be assigning default gateways wrong, not sure

Now that IPs and netmasks/gateways are configured, I can move onto connecting the devices using Copper.

<img width="1239" height="291" alt="{D04D584F-9F22-47A7-BCA5-62ADAA1397CE}" src="https://github.com/user-attachments/assets/d2290de8-590c-48bf-87dd-6414ae82ef6f" />

As shown below, I am able to ping 




# Troubleshooting
* 

### **This concludes my work for this lab!**