For this lab, we are replicating the environment created in week one. We used the following equipment:

    1841 router
    Two Netgear switches
    Two workstations with Kali Linux (thumbdrives)
    Ethernet cables
    Serial console cable

To begin, we connected the gear using the ethernet cables, making sure to use the ethernet ports on the 1841 and NOT the serial ports:

<img width="561" height="410" alt="image" src="https://github.com/user-attachments/assets/cea33d70-ab3e-4d39-9773-ef81c71e2099" />

> Blue cable is zero/foster<br>
> Yellow cable is one/skiff

Next, we consoled into the 1841 using a USB console and PuTTY. We plugged the serial console cable (connected to 1841) into the USB port on the workstation and opened Device Manager to find the COM port it was using. We then powered on the switch (making sure to plug it in) and opened PuTTY on the workstation. Lastly, under connection → Serial,  we entered the following:

    Serial Line to Connect: COM port found in Device Manager
    Bits per sec : 9600
    Data bits : 8 
    Parity : none 
    Stop bits : 1 
    Flow control : none

After changing this configuration, under Session → Serial, change the COM port to the number recorded. Clicking open and clicking enter gives us access! Below shows a screenshot of our ROMMON  initialization:

<img width="595" height="290" alt="image" src="https://github.com/user-attachments/assets/3c489122-a8a0-47bc-b095-3cd324d96362" />

> foster subnet: 192.168.3.0/24<br>
> skiff subnet: 192.168.1.0/24

Now, we configured the appropriate IPs on the router FastEthernet interfaces. We changed the .4 gateway to .250 to keep it consistent from the previous lab. After this, we booted up our Kali onto the workstations. We did not connect them to switches yet, however!

Time to set up DHCP on the skiff server! We first left the skiff/kali live system on the Ireland Network, ensuring we had internet access. Opening a terminal, we ran `sudo apt update`. At first, we were not able to access our dhcp files due to the time not being correctly set. So we used this certain command to set it up: `timedatectl ntp -set true`.

The screenshot below is stating that the packet can’t be found. This is because it is an older version of Kali and we found sources to look up a new signing key for Kali:

<img width="457" height="509" alt="image" src="https://github.com/user-attachments/assets/2df1c2e4-df30-4e27-bbd8-276ea5d9138e" />

This screenshot shows the “timedatectl” command running as well as the update:

<img width="603" height="305" alt="image" src="https://github.com/user-attachments/assets/8f4f94ef-9851-48f2-8645-3770d27b07f6" />

The screenshot below shows trying to see if dhcp appears on our system and we also pinged 8.8.8.8:

<img width="614" height="294" alt="image" src="https://github.com/user-attachments/assets/62e6eea3-adad-4301-9a9b-8e82bb02be2b" />

Next, we installed the DHCP server using `sudo apt install isc-dhcp-server`:

<img width="575" height="286" alt="image" src="https://github.com/user-attachments/assets/7af36bbd-2b59-4c3a-86e8-3cecb629b64b" />

We then disconnected the skiff/kali NUC from the Ireland network and connected it to our skiff switch. We assigned it a manual IP address (192.168.1.2/24 gateway 192.168.1.250) and checked it was in effect with `ip addr`.

The screenshot below shows the Skiff Server’s IP address set up:

<img width="568" height="358" alt="image" src="https://github.com/user-attachments/assets/65a9176c-2111-49d8-b348-4cb53ffea571" />

This screenshot below is the Skiff Server pinging its default gateway:

<img width="582" height="316" alt="image" src="https://github.com/user-attachments/assets/2ce9a506-1296-44de-93b3-c3cf264a43df" />

The screenshot below shows the Foster Laptop’s IP address set up:

<img width="530" height="383" alt="image" src="https://github.com/user-attachments/assets/9e2c28b0-924e-4c0e-8d37-382e7a9ad9b4" />

The screenshot below shows the Foster Laptop pinging its default gateway:

<img width="589" height="246" alt="image" src="https://github.com/user-attachments/assets/e8f32cd4-23a8-464d-9e83-0ab03414f580" />

On the skiff server, we configured the DHCP server 192.168.1.12 using the following configurations:

- edit /etc/default/isc-dhcp-server
    - update line to INTERFACESv4="eth0"
- edit /etc/dhcp/dhcpd.conf
    - add the following subnet definitions to the bottom of the file:

    subnet 192.168.1.0 netmask 255.255.255.0 {
    range 192.168.1.200 192.168.1.205;
    option routers 192.168.1.1;
    }
    subnet 192.168.3.0 netmask 255.255.255.0 {
    range 192.168.3.200 192.168.3.205;
    option routers 192.168.3.1;
    }

After this is done, we started the DHCP server with `sudo systemctl start isc-dhcp-server`. It now shows active!

The screenshot below shows the active status of “isc-dhcp-server” and the red error was because Skiff was still on Automatic and not Manual and then we updated that later on:

<img width="574" height="279" alt="image" src="https://github.com/user-attachments/assets/cb3121d1-4f90-472c-ad6d-7380eaf877c7" />

We now updated the Cisco router with `ip-helper-address 192.168.1.2` on the foster interface (used the IP address of DHCP server).

<img width="501" height="157" alt="image" src="https://github.com/user-attachments/assets/81b9f804-f820-4455-a5ec-14cf478c3d00" />

We set up the foster workstation the same as we did for skiff, and with proper configuration, we were able to ping out to the skiff server!

The screenshot below shows Foster Laptop pinging Skiff Server:

<img width="565" height="374" alt="image" src="https://github.com/user-attachments/assets/0ceb89d9-0daf-45f6-a9ab-65c90e2c3097" />

**this concludes my work for this lab!**

## Deliverables

The screenshot below shows the DHCP assignment on Foster Laptop:

<img width="555" height="348" alt="image" src="https://github.com/user-attachments/assets/368548d0-89f9-4262-a7db-0cd6bc149bc1" />

The screenshot below shows the contents of “/var/lib/dhcp/dhcpd.leases” on the skiff server, showing the DHCP lease:

<img width="574" height="299" alt="image" src="https://github.com/user-attachments/assets/316a172c-35d0-412f-a339-82868447289f" />

