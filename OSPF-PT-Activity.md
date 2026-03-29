# Lab Overview

For this lab, we 

# Lab Procedure

| Network Name                | Network Address | Subnet Mask     | Default Gateway | Router Acting as Gateway |
|-----------------------------|-----------------|-----------------|-----------------|--------------------------|
| Border to Data Center       | 10.23.1.0       | 255.255.255.248 | 10.23.1.1       | Border                   |
| East-Router2 to Data Center | 10.23.1.20      | 255.255.255.252 | 10.23.1.21      | East-Router              |
| Data Center to West Router4 | 10.23.1.32      | 255.255.255.252 | 10.23.1.33      | Data Center-Router       |
| East                        | 10.23.20.0      | 255.255.255.0   | 10.23.20.1      | East-Router              |
| West                        | 10.23.40.0      | 255.255.255.0   | 10.23.40.1      | West-Router              |

### Edge Configuration

**West-PC**:
- IP 10.23.40.100/24
- Default GW 10.23.40.1

**East-PC**:
- IP 10.23.20.100/24
- Default GW 10.23.20.1

### Router Configuration

First I turned on the required interfaces on the routers to make the connections green/orange:

<img width="568" height="275" alt="image" src="https://github.com/user-attachments/assets/a9421279-cc54-413d-a789-83bc1a9b8f03" />

Next, I set the following router configurations for each of the routers:

**West-Router4**:
    gig0/0: 10.23.1.34/30 (DataCenter-Router3)
    gig0/1: 10.23.40.1/24 (West-Switch)

**East-Router2**:

    gig0/1: 10.17.20.1/24 (East-Switch)


datacenter-router

    gig0/1: 10.17.1.33/30 (datacenter-router --> west-router)
    gig0/0: 10.17.1.21/30 (datacenter-router --> east-router)
    gig0/2: 10.17.1.2/30 (datacenter-router --> border-router)

border-router

    gig0/9: 10.17.1.1/30 (border-router --> datacenter-router)




### **This concludes my work for this lab!**