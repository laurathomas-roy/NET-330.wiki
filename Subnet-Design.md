# Lab Overview

For this lab, we designed a network for a school and built it in Packet tracer.

# Lab Procedure
For this, lab my assigned network is **10.23.0.0/16**. I made my table in Google Sheets:

<img width="968" height="157" alt="image" src="https://github.com/user-attachments/assets/5db0bfc3-a3ef-42ef-9345-ce347ac6084a" />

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

Now that IPs and netmasks/gateways are configured, I can move onto connecting the devices using Copper.

<img width="1239" height="291" alt="{D04D584F-9F22-47A7-BCA5-62ADAA1397CE}" src="https://github.com/user-attachments/assets/d2290de8-590c-48bf-87dd-6414ae82ef6f" />

As shown below, I am able to ping devices on the same vlan and same switch. However, I can't ping between switches yet, since they're not connected!

<img width="300" height="85" alt="{F2899410-62F4-4E61-A47F-D6C9D17EF54E}" src="https://github.com/user-attachments/assets/6b431b24-05ca-4eb5-8526-9115ec6fa17b" />

## Configure Trunking
On the core switches, I configured trunk ports: 

        Add vlans 100, 110, 130, and 140 to the vlan database on Core Switches
        Configure FastEthernet 0/1 and 0/2 as trunk ports for the appropriate vlans

<img width="663" height="118" alt="{E95F93F2-0A0C-49A8-81F7-A4CB082EDCE6}" src="https://github.com/user-attachments/assets/f886bd80-e294-418a-9d76-c4affee2a50b" />

On the edge switches, I configure the trunk ports:

<img width="666" height="136" alt="{779E3F57-FBFB-4512-B994-2A7F93D1DB8D}" src="https://github.com/user-attachments/assets/8e794d8c-49de-495c-ab53-a107fd0eca42" />

After trunking is configured, I used to cross-over cables to connect between the edge switches and core switch trunk ports. Now, I can ping between two systems on the same vlan on different edge switches!

<img width="1243" height="535" alt="{CE41F544-1B7A-4C5D-8754-30D1161E80F5}" src="https://github.com/user-attachments/assets/95fbd7d0-b568-4ff0-b0bb-ae6c11e28d97" />

## Enable Routing
The core switches are multi-layer and can route. We will use the EAST-core switch as the router! First, I enabled routing on the east-core switch using the following commands:

        (config)ip routing (turns on routing on multilayer switches)
        (config)interface vlan 100 (brings you into vlan interface config mode)
        (config-if)ip address VLAN-LAST-USABLE-IP NETMASK (set the ip address for vlan 100 on a routing switch)

<img width="547" height="254" alt="image" src="https://github.com/user-attachments/assets/89f09908-ede1-4114-9507-242e824e32e7" />

    VLAN 100: 10.23.11.10/24
        interface vlan 100
        ip address 10.23.11.1 255.255.255.0
    VLAN 110: 10.23.8.0/23
        interface vlan 110
        ip address 10.23.9.1 255.255.254.0
    VLAN 130: 10.23.12.0/26
        interface vlan 130
        ip address 10.23.12.1 255.255.255.192
    VLAN 140: 10.23.12.65/26
        interface vlan 140
        ip address 10.23.12.65 255.255.255.192

## Configure East-West Trunk
Lastly, I need to set GigabitEthernet0/1 on both core switches as trunk ports with the vlans selected and connect them with a copper cross-over. After this, I am able to ping between all of the devices!!

# Troubleshooting
* I accidentally did my subnetting incorrectly and went fewest hosts to most hosts. I had to redo all of my configurations and subnetting properly, this took a decent chunk of time. Don't do this again!!!!
* For the East Core Switch configuration, I accidentally used the wrong IP addresses (not gateway) and was stuck for a really long time. I asked some classmates and they were able to help me troubleshoot.

### **This concludes my work for this lab!**