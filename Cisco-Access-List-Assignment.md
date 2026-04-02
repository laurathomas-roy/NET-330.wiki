# Lab Overview

For this lab, we used a guided Packet Tracer Activity to practice using standard and extended named access lists.

# Lab Procedure
Starting off, the initial configuration of routers, switches, and end devices has been completed. In addition, the router labeled "ISP" has been configured as a route generator to simulate the internet. Prior to beginning the activity, I tested pings between the network to test it has complete connectivity.

<img width="992" height="628" alt="image" src="https://github.com/user-attachments/assets/79f44971-c1e0-4655-9d24-dbe618d62a2c" />

## Configuring a Standard ACL
Standard ACLs can filter traffic based on source IP address only. A typical best practice is to configure a standard ACL as close to the destination as possible. In this activity, I will design a standard ACL to block traffic from the 192.168.11.0/24 network accessing any local networks on R3.

### Creating the ACL on Router R3

In the global configuration mode, I created a standard named ACL called STND-1, which denies any packets with a source address of 192.168.11.0/24 and permits all other traffic.

    ip access-list standard STND-1
    deny 192.168.11.0 0.0.0.255
    permit any

### Apply the ACL
I applied the ACL STND-1 as a filter on packets entering R3 through Serial 0/0/0:

    int serial 0/0/0
    ip access-group STND-1 in
    copy run start (save config)

### Test the Standard ACL
I tested the ACL by pinging from PC3 to PC5. Since the ACL is designed to block traffic with source addresses from the 192.168.11.0/24 network, PC3 (192.168.11.10) should not be able to ping PC5 (192.168.30.10).

<img width="529" height="192" alt="image" src="https://github.com/user-attachments/assets/1cb71f75-3131-4cd5-b2bf-ec7d0a66b2ec" />

## Configuring an Extended ACL
When greater granularity is required, you should use an extended ACL. Extended ACLs can filter traffic based on more than just source address. Extended ACLs can filter on protocol, source, and destination IP addresses, and source and destination port numbers. I am going to configure an extended ACL on R2 to prevent outbound packets from 192.168.10.0/24 from reaching the ISP address 200.200.200.0.

### Creating the extended ACL
I created and named an extended ACL: EXTEND-1. I then blocked traffic from the 192.168.10.0/24 network to the host, permitting all other traffic.

    ip access-list extended EXTEND-1
    deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
    permit ip any any

### Apply the ACL

    int serial 0/0/0
    ip access-group EXTEND-1 in
    copy run start

### Test the Extended ACL
From PC1, I pinged 200.200.200.0 on R1. These pings should fail, because all traffic from the 192.168.10.0/24 network is filtered when the destination is 200.200.200.1. If the destination is any other address, the pings should succeed.

<img width="497" height="255" alt="image" src="https://github.com/user-attachments/assets/5266b371-1679-480c-987d-a2fe054123e5" />

<img width="592" height="181" alt="image" src="https://github.com/user-attachments/assets/894ba632-91c1-4cfc-b4c3-611fd9aaa87e" />

## BONUS: deny access from the ISP to the File Server

### Creating the extended ACL
On R1, I created and named an extended ACL: EXTEND-2. I then blocked traffic from the 192.168.10.0/24 network to the host, permitting all other traffic.

    ip access-list extended EXTEND-2
    deny ip 200.200.200.0 0.0.0.255 host 192.168.20.210
    permit ip any any

### Apply the ACL

    int serial 0/2/0
    ip access-group EXTEND-2 in
    copy run start

### Test the Extended ACL

<img width="853" height="476" alt="image" src="https://github.com/user-attachments/assets/5c72d7f4-b698-417d-82c8-cd353a7bef87" />

## BONUS: Configure only Mail access to the Mail Server


### Creating the extended ACL
On R1, I created and named an extended ACL: EXTEND-3. I then blocked traffic from the 192.168.10.0/24 network to the host, permitting all other traffic.

    ip access-list extended EXTEND-3
    permit tcp any host 192.168.20.200 eq 25
    deny ip any any

### Apply the ACL

    int serial 0/0/0
    ip access-group EXTEND-3 in
    copy run start

### Test the Extended ACL

<img width="236" height="71" alt="image" src="https://github.com/user-attachments/assets/7052c036-fb4d-436a-9b27-de9e01ced7a4" />

## Results

<img width="461" height="451" alt="image" src="https://github.com/user-attachments/assets/2f429ff0-647a-4983-a38f-4df967e0a72c" />

<img width="485" height="110" alt="image" src="https://github.com/user-attachments/assets/6a1edfb1-4a08-47c8-a5bd-51cf623ad933" />

**This concludes my work for this lab!**

### Reflection/Troubleshooting
* The main thing I had trouble with in this lab was figuring out the syntax of the commands I was supposed to run. However, I solved this problem by reviewing the class slides and looking at cisco documentation.
* Overall, I thought this lab was cool! I liked going through the activity, I feel like it helped me learn more about exactly what I was doing.