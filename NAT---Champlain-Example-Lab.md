# Lab Overview

For this lab, we used Champlain and the CNCS labs as an example for implementing NAT. We are using the following starting file:

<img width="973" height="660" alt="image" src="https://github.com/user-attachments/assets/be7df4e7-05c1-4e4e-802d-bfa356f96110" />

# Lab Procedure
## Configuring IP addressing/gateways
First, I assigned IPs and gateways to all of the PCs and servers using the provided Subnet Table on the packet tracer file!

<img width="328" height="214" alt="image" src="https://github.com/user-attachments/assets/a04bd96b-589a-4819-b515-ec94f96d7ecc" />

## Configuring PAT on CC Border Router
I configured PAT on the CC Border Router so that Foster and Skiff PCs can ping the BT server. First, I configured the inside/outside NAT:

<img width="388" height="66" alt="image" src="https://github.com/user-attachments/assets/9cfe2d8e-9074-4466-806f-38d9858c88f1" />

> fa0/0 = internal backbone network, fa0/1 = cc-bt external network

Next, I configured the CC Router Access list for the Foster network and Skiff network:

<img width="404" height="27" alt="image" src="https://github.com/user-attachments/assets/176dad70-b8f4-4c7c-985b-d1cc8db28428" />

Lastly, I configured pools and assigned them properly:

<img width="640" height="27" alt="image" src="https://github.com/user-attachments/assets/0419873f-17d9-463a-bb2c-4048037f2e4c" />

Below shows configured NAT with the ip nat translation table:

<img width="525" height="158" alt="image" src="https://github.com/user-attachments/assets/0bd0ec44-c47f-46da-89dd-bfb3ade7d70f" />

> NOTE: you need to send pings from the PCs to generate the table entries!

<img width="428" height="123" alt="image" src="https://github.com/user-attachments/assets/ca771e97-b37a-44d8-ae7a-7c9a491601fc" />

## Configure Static NAT on Border Router
We lastly configured NAT on the Border Router so the BT Server can access the Ireland Pub Web Server. The web server is assigned to a 192.168.7.0/24 address, but needs to be reached on a 219.93.144.0 address by the BT server. To accomplish this, I did the following command:

<img width="468" height="38" alt="image" src="https://github.com/user-attachments/assets/ef4e7a5d-9a5b-4e86-a6ea-bdcaa1f8d16c" />

Now, the BT server can access the Ireland Web server!

<img width="703" height="329" alt="image" src="https://github.com/user-attachments/assets/2865c9c6-f860-4a39-8bf2-da0d6d30381b" />

### **This concludes my work for this lab!**