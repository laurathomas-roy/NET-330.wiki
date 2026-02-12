# Lab Overview

For this lab, we configured a Small Enterprise consisting of three 3750 switches, two Kali workstations, and a workstation for console.

# Lab Procedure

## Hardware
- 3750 Switch (Distribution)
  - Top switch is mutltilayer (West-MLS)
  - Middle switch is north wing (North-West-Wing Switch)
  - Bottom switch is south wing (South-West-Wing Switch)
- Two 3750 Switches (Edge)
  - Three power cables
  - Four ethernet cables
  - One console cable
- Two Kali Workstations
- One workstation for console

## Before Starting
Starting off, we removed any preexisting configurations on the switches using the command `write erase`, then reloaded using `reload`. 

> this does not delete the VLAN database, this may need to be cleaned up using VLAN commands! (`show vlan brief` to show database)

## Clearing VLAN Database
We first booted into recovery mode by holding down the “mode” button and plugging the switch in. After 15 seconds, we are prompted with a message.

To mount “flash” so we can work with the config files, we typed `flash_init`. This mounts the flash file system. We can now use `dir flash:` to see the contents of flash.

We deleted the **configuration** (config.text) and the **vlan database** (vlan.dat) using the following commands:

<img width="488" height="583" alt="image" src="https://github.com/user-attachments/assets/0900e27e-8a3a-4e0c-89e2-441e6d920e3b" />

> [!NOTE] 
> On our switches (Catalyst), they are synced with the config files in NVRAM, meaning that deleting them here will cause the switches to boot without a startup config. It will boot to the factory-fresh default config.

Typing `boot` will boot the switch to the factory fresh state!! 

> We did this for all three switches!

Next, we configured the MultiLayer Switch:
- Set the hostname: `hostname West-MLS`
- Layer 3 `ip routing`
- Define appropriate VLANs
- Create appropriate VLAN interfaces to act as the default gateway for the Distribution Area VLANs

<img width="618" height="361" alt="image" src="https://github.com/user-attachments/assets/99b1b150-fc15-4bef-92d7-b08f22d71672" />

<img width="815" height="474" alt="image" src="https://github.com/user-attachments/assets/c811dae5-3446-402d-87b4-162d975ae0b4" />

<img width="812" height="640" alt="image" src="https://github.com/user-attachments/assets/9b6fa373-76ba-4a5d-a0f0-c70e55e8f5e7" />

- Configure trunk ports to edge switches
  - Before setting the switchport trunk mode, we need to configure the “encapsulation.”
  - `switchport trunk encapsulation dot1q` (defines how packets are “tagged”)
- Save config

<img width="775" height="415" alt="image" src="https://github.com/user-attachments/assets/d9b29f38-d072-4dae-918d-ae576e71af1f" />

<img width="541" height="147" alt="image" src="https://github.com/user-attachments/assets/16a902a6-70e1-4328-a013-db5ea16d0594" />


- Configure North and South edge switches
- Set hostname to proper name (e.g,  “hostname North-West-Wing-SW”) 
  - These were set by the multi-layer switch.
- Define appropriate VLANs
- Assign access ports so that there are interfaces for both VLANs on the switch
  - These were set on Gi 2/0/1 
- Configure Trunk Ports
  - These were set 2/0/1
- Save Configuration

Lastly, we attached the workstations to the appropriate edge switches, assigning appropriate IPs and subnet masks. We are now able to ping between the two workstations!

<img width="770" height="410" alt="image" src="https://github.com/user-attachments/assets/548446db-97d7-4195-9ece-c27b6df09b06" />

<img width="424" height="295" alt="image" src="https://github.com/user-attachments/assets/3abe5f2d-57a2-4304-b79a-50a1e7c06eb5" />

<img width="306" height="297" alt="image" src="https://github.com/user-attachments/assets/e909e2f3-a79a-4650-8e8b-b6659fd87790" />

Below is a screenshot showing the Clinic PC on West being able to ping the Admin PC on West.

<img width="595" height="276" alt="image" src="https://github.com/user-attachments/assets/f9ab3704-43b8-4579-b7ff-bf3af7dc2087" />

# Notes/Troubleshooting
* For Linux (Mint), I used `ls /dev`, found the USB connection, and `screen` to console into the switch!

### **This concludes my work for this lab!**
