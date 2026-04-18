# Lab Overview

For this lab, we configured IPv6 between two sites. We began with the following scenario:

<img width="1303" height="426" alt="image" src="https://github.com/user-attachments/assets/053c9526-fa2a-40a4-b6d8-f0871de00c84" />

* 2620:E4:C000::/64 assigned prefix to Champlain College
* 2001:1890:139D::/64 assigned prefix to Middlebury College
* 1800:2200:185::/64 is the network used by the ISP, VTEL, to connect Champlain and Middlebury

# Lab Procedure
## Champlain College Router
First, I assigned a General Prefix for the internal Champlain network. From config mode:

```
ipv6 general-prefix champ-pre 2620:E4:C000::/64
```

Next, I configured FastEthernet0/1 with an IP address using the named general prefix. 

```
config-if: ipv6 address 2620:E4:C000::1/64
config: ipv6 unicast-routing
```

## Configure Champlain Host using SLAAC
SLAAC is a service that host can use to auto-assign an IP address based on the local routers prefix and the hosts MAC address. On Champlain Host -> Desktop -> IP Configuration, click auto-config under IPv6 Configuration:

<img width="924" height="181" alt="image" src="https://github.com/user-attachments/assets/0783b34d-ded6-482c-ba3c-dc9a0ca3becf" />

I can now ping 2620:E4:C000::1 from the Desktop Command Prompt!

<img width="386" height="215" alt="image" src="https://github.com/user-attachments/assets/2838ae7b-eea7-45d1-947f-c7460666a616" />

## Middlebury Router
First, I assigned a General Prefix for the internal Middlebury network. From config mode:

```
ipv6 general-prefix middle-pre 2001:1890:139D::/64
```

Next, I configured FastEthernet0/1 with an IP address using the named general prefix. 

```
config-if: ipv6 address 2001:1890:139D::1/64
config: ipv6 unicast-routing
```

## Configure Middlebury Host using SLAAC
On Middlebury Host -> Desktop -> IP Configuration, click auto-config under IPv6 Configuration:

<img width="921" height="183" alt="image" src="https://github.com/user-attachments/assets/27fed7ac-adc1-40e7-b91f-857ba7185998" />

I can now ping 2001:1890:139D::1 from the Desktop Command Prompt!

<img width="380" height="151" alt="image" src="https://github.com/user-attachments/assets/ff3feeaf-b34f-440e-9c4b-1e5c94eb6700" />

## Configure VTEL Router
I first enabled ipv6 unicast-routing, as was done with Champlain and Middlebury. Next on FastEthernet0/0, I assigned an IP address:

```
ipv6 address 1800:2200:185::/64 eui-64
```

I can see that an IPv6 address has been assigned via `show ipv6 interface brief`:

<img width="372" height="118" alt="image" src="https://github.com/user-attachments/assets/05981ca2-2d54-4b2d-9fbc-0f00096c1c1f" />

## Configure Middlebury and Champlain router ISP interfaces to get IPv6 addresses
Lastly, to configure the Middlebury and Champlain router ISP interfaces to get IPv6 addresses! On all three of the routers, I enabled RIP with a process number:

```
ipv6 rip process1 enable
```

Below shows `show ipv6 route` from all three routers, showing all of the networks on each of the routers:

**Champlain:**

<img width="496" height="198" alt="image" src="https://github.com/user-attachments/assets/9df0e683-a10e-40ba-ac93-b80a230d6da1" />

**Middlebury:**

<img width="494" height="224" alt="image" src="https://github.com/user-attachments/assets/2bb23ce2-1b78-4e85-b830-fd2ff9f855a1" />

**VTEL:**

<img width="498" height="198" alt="image" src="https://github.com/user-attachments/assets/a0f5015b-de27-4e35-9d1d-ac8560bc6c0a" />

I can lastly check connectivity via a ping between Champlain and Middlebury!

<img width="662" height="266" alt="image" src="https://github.com/user-attachments/assets/74d3196a-bc92-449f-9dfc-278047b04bfe" />

**This concludes my work for this lab!**