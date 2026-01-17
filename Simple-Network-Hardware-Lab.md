# Lab Overview

For this lab, we recreated a network comprised of an 1841 router, two 2960 switches, and a laptop and server.

<img width="795" height="557" alt="image" src="https://github.com/user-attachments/assets/caabceb7-8334-4fd6-9e23-88cda3ccf9a1" />

# Lab Procedure

Starting off, we acquired the necessary gear:

    Four ethernet cables for connections
    One serial console cable for connection from router to workstation
    Two switches
    One router
    Two workstations (and laptop for notes/PuTTY!)
    Two Kali Linux thumbdrives

We connected all of our hardware using the first two ports on each device, similar to what is shown in the diagram above. We also booted into Kali on two workstations. I installed PuTTY on my laptop and connected it to the router using the serial console cable.

> Make sure the serial console cable is connected to the router on the blue port!!! It can break stuff if plugged in to the wrong port

After powering on all the hardware, I plugged in for my PuTTY connection the **serial line to connect to as my COM port** (as seen in device manager).

Now that I am connected, I began to configure the subnets and appropriate IPs on the router FastEthernet Interfaces. To do this, I opened a new packet tracer file and rebuilt the network. After building and configuring how I would do in this lab, I used the commands implemented to input into PuTTY. I used the commands below:

    router> enable
    router# configure terminal
    router(config)# interface FastEthernet0/0
    router (config-if)# ip address 192.168.3.1 255.255.255.0
    exit
    router(config)# interface FastEthernet0/1
    router (config-if)# ip address 192.168.1.1 255.255.255.0
    exit

After this is done, we were able to set and configure the default gateways and IP addresses on the Kali VMs with nmtui. We set the IP addresses to 192.168.x.2/24 (depending on the subnet) and the default gateway as 192.168.x.1. Now, everything should be set up!

Showing below, we were able to ping from the server to the laptop!

![submission](https://github.com/user-attachments/assets/b13d06ea-2547-41ea-ba4f-ecd483752b80)

# Troubleshooting
* The first problem we ran into was being not sure about how to install PuTTY on the workstations. I ended up just installing it on my laptop and it worked just as well!
* Once we got to the point of configuring the IPs, we were not sure on the proper commands to run. To get around not knowing syntax or commands, I created a Packet Tracer file and replicated the lab through this, translating the commands to our physical implementation!
* Lastly, when configuring our Kali workstations, we forgot to set our default gateways, making pings not go through to the other workstation. We were able to ping once we set them!

### **This concludes my work for this lab!**

-

-

-

### [How to reset a Cisco Router Password](https://www.cisco.com/c/en/us/support/docs/routers/1700-series-modular-access-routers/22187-pswdrec-1700.html)

    Have Putty or some other terminal program running on port connected to the router console cable
    As router starts to boot send a break signal (Ctrl-Break on Putty)
    This should put the router in ROMMON mode. 
    Type confreg 0x2142  This sets a bit in the router to bypass the startup configuration
    Type reset to reboot the router. 
    Respond no to all startup questions
    Type enable  to get into privileged mode
    Get the startup configuration into memory: copy startup-config running-config
    Enter configuration mode by typing: configure terminal
    Set a password by typing enable secret aSecretPassword
    Put the configuration register back to boot from startup: config-register 0x2102
    Save your password: copy running-config starup-config
    You can now reboot or restart your router.

### Reset Startup to default

    From putty press ctrl-break while router stats booting
    at rommon prompt type confreg 0x2142
    at rommon prompt type reset to restart the router
    When the router offers to go through setup type no
    at Router> prompt type enable to enter the privileged enable mode.
    at Router# prompt type copy running-config startup-config
    at Router# prompt type config t
    at the config prompt type config-register 0x2102
    type exit to leave config mode
    type write memory to create a configuration
    type reload to reload

### [Reset Cisco 3750 Password](https://www.cisco.com/c/en/us/support/docs/switches/catalyst-2950-series-switches/12040-pswdrec-2900xl.html)
1. configure terminal

Attach a terminal or PC with terminal emulation (for example, Hyper Terminal) to the console port of the switch.

Use these terminal settings:

    Bits per second (baud): 9600

    Data bits: 8

    Parity: None

    Stop bits: 1

    Flow Control: Xon/Xoff

2. Unplug Switch Power
3. Hold down the mode button located on the left side of the front panel, while you reconnect the power cable to the switch.
4. Release the Mode button after approximately 15 seconds when the SYST LED turns solid green. When you release the Mode button, the SYST LED blinks green.