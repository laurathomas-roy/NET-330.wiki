# Lab Overview

For this lab, we configured a static NAT in Packet Tracer!

# Lab Procedure
Configuring static NAT is pretty straightforward. In the example below, there is a web server connected to Router One. The web server is using a private IP of 10.0.0.2. The goal is to "masquerade" the source IP. To do so, there needs to be a static mapping of 50.0.0.1 as the public IP address for the server. The goal is to configure NAT on Router One to translate to the web server's local IP address to a public IP address!

<img width="802" height="438" alt="image" src="https://github.com/user-attachments/assets/49bea44c-0be9-4ee1-837d-dfb3b89384e4" />

## Configuration of Router Interfaces
On Router One (R1), I made the following configurations:

<img width="559" height="262" alt="image" src="https://github.com/user-attachments/assets/15ceb3ef-493e-475c-884e-4557229acb94" />

On Router Zero (R0):

<img width="560" height="341" alt="image" src="https://github.com/user-attachments/assets/9160ea97-6a6f-4ff5-aef4-ee7711eeb493" />

## Configure Routing
On R1:
`R1(config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1`

On R0:
`R0(config)#ip route 50.0.0.0 255.0.0.0 20.0.0.2`

From the PCs, I cant test connectivity by pinging the router address of 20.0.0.1 and 30.0.0.1:

<img width="388" height="347" alt="image" src="https://github.com/user-attachments/assets/cb903a75-43bd-4e69-ab52-595f9ce116aa" />

However, since there is no direct route to 10.0.0.2 from the 30.0.0.0/8 network, ping will fail:

<img width="387" height="111" alt="image" src="https://github.com/user-attachments/assets/14025202-ad95-45c1-a45e-c2d490829d4c" />

## Configure Static NAT on Router 1
Time to define "Inside" and "Outside" on my NAT interfaces:

<img width="318" height="93" alt="image" src="https://github.com/user-attachments/assets/667cc5a4-4377-4b56-aab4-c259740882a4" />

And create the static rule:

`R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1`

I can now ping the web server using its NAT address of 50.0.0.1! On the web page of a PC:

<img width="568" height="217" alt="image" src="https://github.com/user-attachments/assets/90982d92-07d7-4f47-a944-bd87bc899cd9" />

### **This concludes my work for this lab!**