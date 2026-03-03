# Lab Overview

For this lab, we configured Port Address Translation, or PAT, in Packet Tracer!

# Lab Procedure
> In Dynamic Nat, translations are made IP to IP. So you need as many global IP address as you have inside local address. That's an issue if you have few global IP address and hundreds of inside local address to translate. In such situations, you need to use PAT.

For this lab, we configure the topology below so the private address PC's (on the 192.168.0.0/24 network) will all user 30.0.0.120 as their (shared) public IP address!

<img width="780" height="574" alt="image" src="https://github.com/user-attachments/assets/e1ceff7e-6490-4042-bf62-13c14fe3d294" />

> router 1 is going to be the NAT device!

## Configure Router Interfaces
On Router1: 

<img width="362" height="94" alt="image" src="https://github.com/user-attachments/assets/3ee8e7da-fdc4-4ff3-ba47-c9d8a7a5e0e9" />

> forgot to show but made hostname by `hostname Router1`!

On Router2:

<img width="323" height="92" alt="image" src="https://github.com/user-attachments/assets/26990823-6dd3-4f30-acd5-0ed7f47ab6c6" />

## Configure Routing
On Router1, I set the default route to router 2:

`ip route 0.0.0.0 0.0.0.0 30.0.0.2`

As of now, there is no connectivity between the PCs and the external networks/server. Ping fails:

<img width="389" height="113" alt="image" src="https://github.com/user-attachments/assets/53c306fa-5ace-4f3a-b47f-5544c4322a40" />

## Configure PAT on Router1
I first defined the "Inside" and "Outside" interfaces:

<img width="281" height="79" alt="image" src="https://github.com/user-attachments/assets/2189406f-8675-43ca-8bf9-161202335544" />

Next, I created an Address Pool named "test" for the Public IP addresses that 192.168 clients can use (there is only one IP in the pool, 30.0.0.120):

`R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0`

I then created an access-list that defines which internal IPs can use the Public IP pool test:

`R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255`

Lastly, I assigned the pool and access rule to the interface with a NAT statement. This basically says that access-list 1 (the 192.168 addresses) can be translated to the PAT IP from the pool "test" when going "inside" to "outside."

`R1(config)#ip nat inside source list 1 pool test overload`

> overload states the IP can be used by up to 64,000 clients!

To check if PAT is working, I connected to the web service on the server (20.0.0.2) from the browser on multiple PCs:

<img width="591" height="291" alt="image" src="https://github.com/user-attachments/assets/435e5eaa-2d01-42d9-b314-dea286467768" />

<img width="586" height="289" alt="image" src="https://github.com/user-attachments/assets/e26c17f0-4c87-49be-ae50-72aecf4ae930" />

<img width="608" height="289" alt="image" src="https://github.com/user-attachments/assets/2b470216-d9dd-48ff-b1b0-5bf36336417a" />

Yay!

For very last verification test, I went to Router1 and ran `sh ip nat translations`, which shows how TCP ports are used to track connections in the NAT Table:

<img width="501" height="68" alt="image" src="https://github.com/user-attachments/assets/47a5bc7e-f093-4fc8-aabe-f29baa6b0be2" />

### **This concludes my work for this lab!**