# Assignment Overview

For this assignment, we researched DNS and security concerns surrounding it, as well as how to mitigate these concerns.

# Research

### **Recursive vs Iterative DNS queries:**
Iterative DNS queries have the client, or resolver, accept a complete answer or a referral to a separate DNS server, whereas recursive queries do not accept referrals to another DNS server. With recursive queries, if a request is sent for translation to an IP address, the DNS server may only respond with the answer or that the resource does not exist. This can be simply represented by pinging an internal resource (DNS server, workstation, and target all on the same network), as the DNS server will either recognize the internal resource on the network or not. Iterative DNS queries are more complex, as there are several DNS servers involved with different naming hierarchies and queries. It starts with a recursive query from the client to its DNS server, which then either returns the definitive answer or iteratively queries other internet DNS servers until an answer is found. This is commonly seen when a client requests an IP address for a website outside of their network. Queries may need to go through the root layer, com layer, etc. to resolve the query with a definitive answer.

### DNS Recursion
With enabling DNS recursion on a DNS server for any client on the Internet, a DoS attack via DNS amplification can occur. This is done by taking advantage of DNS resolvers to flood a target server or network with traffic and requests, making it inaccessible. Specifically, it works by sending lots of small requests and queries that can send back very large responses to the target server or network, possibly by bots or scripts. Sending DNS queries with the source IP address of the target makes it so an influx of large responses will be sent there, making a very large amount of traffic, effectively becoming an DoS attack. (Cloudflare)

### How should recursion be configured on an organization’s DNS server? 
On an organization's DNS server, I believe it would be important to mitigate as much of the vulnerability as possible for DoS and DNS amplification attacks. To do so, they should reduce the total number of open DNS resolvers to ensure that DNS resolvers only reply to trusted sources. This makes it so spoofed IP addresses or random attackers cannot easily leverage them. As well as this, it can be helpful to verify source IPs and reject any internal traffic with spoofed IP addresses. This can be done through ISPs as well as the implementation of ingress filtering.

### DNS Views: How they work and their benefits? 
DNS views are utilized to provide different information to different clients to improve security and general privacy of DNS zone records. With views, different answers can be provided to the same DNS query depending on the source. An example of this are two views splitting into an internal view and external view. When two clients query the same request, they may receive different IP addresses corresponding to whether they are internal or external. This can be incredibly helpful in navigating sensitive information or IP addresses, implementing a form of access control to IPs.

### What is IP Address Management, and why are many organizations moving in that direction for managing DNS and DHCP? 
IP Address Management (IPAM) is a set of tools for managing IP address infrastructure, automatically discovering DNS servers and IP address infrastructure servers on the network. It allows you to work on a centralized interface for straightforward and simple management (Microsoft). In a broader sense, IPAM segments internal IP blocks. It is incredibly helpful in managing IPs and their assignments/allocations, and greatly decreases the risk of misconfigurations. IPAM ensures efficiency within the network and its performance in a more centralized manner, making it definitely desirable for organizations to take on (WhatIsMyIP).

## Works Cited

About DNS views. docs.infoblox.com. (n.d.). https://docs.infoblox.com/space/nios90/280763374/About+DNS+Views

Cisco. (2023, February 14). Cisco Prime Network Registrar 11.1 caching and authoritative DNS user guide - managing DNS views [Cisco Prime Network Registrar 11.1]. Cisco. https://www.cisco.com/c/en/us/td/docs/net_mgmt/prime/network_registrar/11-1/dns/guide/DNS_Guide/DNS_Guide_chapter_01011.html

DNS amplification ddos attack | cloudflare. DNS amplification attack. (n.d.). https://www.cloudflare.com/learning/ddos/dns-amplification-ddos-attack/

Garn, D. (2024, September 24). Recursive vs. iterative DNS queries: What’s the difference?: TechTarget. Search Networking. https://www.techtarget.com/searchNetworking/answer/Recursive-vs-iterative-DNS-queries-Whats-the-difference

Inc., S. (n.d.). Views: DNS Server - Synology Knowledge Center. Knowledge Center. https://kb.synology.com/en-us/SRM/help/DNSServer/dns_server_view_mng?version=1_3

Manage DNS views. Cloudflare Docs. (n.d.). https://developers.cloudflare.com/dns/internal-dns/dns-views/

Written and Edited by Lizzy Schinkel & WhatIsMyIP.com® Editorial ContributorsLizzy Schinkel is a tech writer for WhatIsMyIP.com®, Written and Edited by Lizzy Schinkel & WhatIsMyIP.com® Editorial Contributors, Schinkel, L., Technically Reviewed by Brian GilbertBrian Gilbert is a network administrator and technical reviewer for WhatIsMyIP.com®, Gilbert, T. R. by B., & Gilbert, B. (n.d.). Understanding IP address management (IPAM). WhatIsMyIP.com®. https://www.whatismyip.com/ip-address-management/
