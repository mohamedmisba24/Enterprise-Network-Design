# Enterprise Network Design

<img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/e9dfeeec-2e86-4b27-abc5-56eafb519e21" />

A multi-VLAN enterprise network built in Cisco Packet Tracer with inter-VLAN routing, HSRP, DHCP, DNS and access control.

## Topology

<img width="800" alt="Topology" src="https://github.com/user-attachments/assets/5264b859-bbe5-424f-8dc6-c779592d962c" />

## Devices

- 2 routers (Cisco 2911): R1 active, R2 standby
- 2 switches (Cisco 2960)
- 6 PCs and 1 server

## Addressing

| VLAN | Department | Network | Virtual gateway | R1 | R2 |
|------|------------|---------|-----------------|----|----|
| 10 | HR | 192.168.10.0/24 | .1 | .2 | .3 |
| 20 | IT | 192.168.20.0/24 | .1 | .2 | .3 |
| 30 | Finance | 192.168.30.0/24 | .1 | .2 | .3 |

Server1 (DNS): `192.168.30.5`

## Features

- **Inter-VLAN routing:** router-on-a-stick using subinterfaces
- **HSRP:** R2 takes over if R1's link goes down (Packet Tracer does not support VRRP)
- **DHCP:** both routers hand out addresses from separate ranges
- **DNS:** `misba-enterprise.com` resolves to Server1
- **Access control:** HR cannot reach Finance PCs but can still reach Server1

## Screenshots

### HSRP failover
<img width="700" alt="HSRP failover" src="https://github.com/user-attachments/assets/0ae68bbf-8027-4ae9-aa52-134db16b8f93" />

### HSRP recovery
<img width="700" alt="HSRP recovery" src="https://github.com/user-attachments/assets/94b7a124-5dcd-4728-8e04-4137237d591d" />

### DHCP
<img width="800" alt="DHCP on PC1" src="https://github.com/user-attachments/assets/99fd2f61-6399-41f7-9ef5-cc035dfb4587" />

<img width="600" alt="DHCP pools" src="https://github.com/user-attachments/assets/8e056a6a-c79b-48fa-8e55-1b44cf7e39de" />

### Access control and DNS
<img width="600" alt="Access control and DNS" src="https://github.com/user-attachments/assets/01769f21-bcf8-4696-b9ed-8611b19e3304" />

## How to run

1. Open `MA.pkt` in Cisco Packet Tracer 9.0.1 or later.
2. Wait until the link arrows turn green.
3. From an HR PC, ping a Finance PC (blocked) and `misba-enterprise.com` (replies).
