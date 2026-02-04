# Assignment Overview

For this assignment, we researched DHCP and security concerns surrounding it, as well as how to mitigate these concerns. We wrote about three chosen security concerns and mitigations.

# Research

## Unauthorized DHCP Servers
One problem that can arise regarding the security of DHCP is the presence of rogue or unauthorized DHCP servers. Rogue DHCP servers are devices that are not authorized within a network which can offer malicious DHCP services to unsuspecting users and clients. They act almost as a man-in-the-middle attack, responding to client requests before the legitimate DHCP server can do so. Such services include misconfigurations of IP addresses, gateways, DNS servers, and more. Such misconfigurations and misinformation can lead to loss of network performance, connectivity problems, and resource loss. 

Resolving measures for unauthorized DHCP servers include incorporating network traffic analysis tools or network sniffers. These allow you to see packets and general traffic from servers that are not the legitimate DHCP server. In terms of preventing rogue DHCP servers, there are several things that can be done. Firstly, keeping an eye out for any IP address conflicts that may arise through a network manager or an alternative tool will keep IP allocation streamlined and documented. On this page, keeping a properly documented network is also very important, as knowing exactly what and where the DHCP servers are is vital. This should also be done within Active Directory or an alternative for DHCP server authentication. If a DHCP server is not authorized, it cannot be added into the network!

## DHCP Starvation
Another problem regarding DHCP security is DHCP Starvation. A DHCP Starvation attack occurs when an attacker floods the DHCP server with requests, taking up all of the available IP addresses and resources held by the server. This disables others from accessing and utilizing the DHCP server for IP leasing. This is effectively a DoS attack, as network access is cut off. With each request (the attacker sends a DHCP discover request), the MAC address is changed, “registering” a new device. 

A way to prevent DHCP Starvation attacks is to activate port security on switch ports. This allows each port to have a defined number of MAC addresses assigned, preventing clients from assigning themselves multiple MAC addresses, effectively preventing the flood of DHCP discover requests. Another solution is just manually configuring IP information on all of the endpoints of a network, but this is highly inefficient depending on the network.

## Unauthorized DHCP Clients
Lastly, a problem with DHCP security that may arise is unauthorized access by attackers to the network. DHCP can make it much easier for an attacker to gain access to a network via a valid IP address from the DHCP server. This allows them to go much more undetected on the network, enabling them to act maliciously with much less risk of being exposed. This ties in similarly to unauthorized DHCP servers, as these devices can go under the radar the same way.
	
Mitigation for unauthorized DHCP clients includes implementing DHCP snooping on network switches, allowing for the definition of trusted and untrusted ports. This allows you to block DHCP offers from unauthorized devices! In addition to this, similar measures as was done with unauthorized DHCP servers would also mitigate general clients. Monitoring network traffic with a network traffic analysis tool, AD authentication, and IP address conflict monitoring can all contribute to ensuring your network stays safe.

### Works Cited

DHCP starvation attack. ProSec GmbH. (2025, November 19). https://www.prosec-networks.com/en/blog/dhcp-starvation-attack/#elementor-toc__heading-anchor-1<br>
Global, P. (2023, December 22). The Ultimate Guide to DHCP spoofing and starvation attacks. https://info.pivitglobal.com/resources/dhcp-spoofing-and-starvation-attacks<br>
Kozierok, C. M. (2005, September 20). DHCP Security Issues. The TCP/IP Guide - DHCP security issues. http://www.tcpipguide.com/free/t_DHCPSecurityIssues.htm<br>
Petryschuk, S. (2024, October 4). Dealing with rogue DHCP servers. Auvik. https://www.auvik.com/franklyit/blog/rogue-dhcp-server/<br>
What is DHCP? | Akamai. What Is DHCP? (n.d.). https://www.akamai.com/glossary/what-is-dhcp

