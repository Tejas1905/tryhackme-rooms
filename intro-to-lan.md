# Intro to LAN

- **Platform:** TryHackMe
- **Room:** [Intro to LAN](https://tryhackme.com/room/introtolan)
- **Date completed:** 28 December 2026
- **Topic:** Local Area Networks — topologies, switches, routers, subnetting, ARP and DHCP

## About the room

This room built on [What is Networking?](what-is-networking.md) and looked at the technologies and designs that power private networks. LAN stands for Local Area Network: the network inside a home, school or office. The room covered how such a network is laid out, the hardware that connects it, and the protocols that let devices find each other and get IP addresses automatically.

## LAN topologies

A topology is the design or layout of a network. The room covered three designs, each with its own trade-offs.

**Star topology** connects every device individually to a central device such as a switch or hub, and all data passes through that centre. It is the most common design today because it is reliable and easy to scale: adding a device just means plugging it into the centre. The downside is cost, since it needs more cabling and dedicated equipment, and if the central device fails, everything connected to it loses the network.

**Bus topology** connects all devices to a single backbone cable, like leaves on a branch. It is cheap and easy to set up, but all data travels along the same cable, so it quickly becomes slow and bottlenecked when several devices communicate at once. It also has a single point of failure: if the backbone cable breaks, no device can send or receive data.

**Ring topology** connects devices directly to each other in a loop, and data travels around the loop, forwarded by each device, until it reaches its destination. It needs little cabling and does not bottleneck like a bus, but data may have to pass through many devices to arrive, and one cut cable or broken device breaks the whole network.

The interactive lab let me break each topology in the way it is vulnerable — cutting cables, overwhelming the bus with packets, and breaking the switch in the star — and completing it gave the flag `THM{TOPOLOGY_FLAWS}`.

## Switches and routers

A **switch** connects multiple devices, such as computers and printers, on a local network using ethernet. Switches come with 4, 8, 16, 24, 32 or 64 ports and are common in larger networks like businesses and schools. A switch is smarter than a hub: it keeps track of which device is connected to which port, so when a packet arrives it sends it only to the intended target instead of repeating it to every port. That reduces unnecessary network traffic.

A **router** connects different networks together and passes data between them. The process is called routing: creating a path between networks so data can be delivered. Switches and routers can also be connected to each other to add redundancy, giving data multiple paths so that if one path goes down, another can be used.

The simple way to remember the difference: a switch connects devices inside one network, and a router connects networks to each other.

## Subnetting

Subnetting is dividing a network into smaller pieces, called subnets. Instead of one large network where everything can reach everything, the network is split into smaller, more manageable sections — for example, one subnet for accounting and another for HR.

Subnetting works using a subnet mask, which is a 32-bit number made of four octets, each ranging from 0 to 255. Within a subnet, addresses have specific roles:

- The **network address** identifies the start of the network itself.
- A **host address** identifies an individual device within the network.
- The **default gateway** is the device responsible for sending data to another network — usually the router.

## ARP

ARP, the Address Resolution Protocol, connects the two identifiers from the previous room. A device's IP address is its logical identifier, used to route traffic, while its MAC address is its physical identifier on the local network. To actually deliver data to an IP address on the same network, a device needs to know which MAC address that IP belongs to.

ARP solves this with two message types. The device broadcasts an ARP **Request** to every device on the network, asking which device has a specific IP address. The device that owns that IP sends back an ARP Reply with its MAC address, and the first device stores the pairing in its cache so it does not have to ask again.

## DHCP

IP addresses can be assigned manually, by typing them into each device, or automatically by a DHCP server. DHCP is what happens when a phone joins home Wi-Fi and just works without anyone configuring it.

The process has four steps. First, the device sends a **DHCP Discover** packet to find a DHCP server on the network. The server replies with a DHCP Offer, an IP address the device could use. The device answers with a **DHCP Request**, confirming it wants the offered address. Finally, the server sends a **DHCP ACK**, acknowledging the assignment, and the device can start using the address.

## Answers

| Question | Answer |
| --- | --- |
| What does LAN stand for? | Local Area Network |
| Verb for the job routers perform | Routing |
| Device that centrally connects devices and sends data to the correct location | Switch |
| Topology that is cost-efficient to set up | Bus Topology |
| Topology that is expensive to set up and maintain | Star Topology |
| Flag from the interactive topology lab | `THM{TOPOLOGY_FLAWS}` |
| Technical term for dividing a network into smaller pieces | Subnetting |
| Bits in a subnet mask | 32 |
| Range of an octet of a subnet mask | 0–255 |
| Address that identifies the start of a network | Network Address |
| Address that identifies devices within a network | Host Address |
| Device responsible for sending data to another network | Default Gateway |
| What does ARP stand for? | Address Resolution Protocol |
| ARP packet category that asks whether a device has a specific IP | Request |
| Physical identifier of a device | MAC Address |
| Logical identifier of a device | IP Address |
| DHCP packet used by a device to retrieve an IP address | DHCP Discover |
| DHCP packet sent after being offered an IP address | DHCP Request |
| Last DHCP packet sent from the server | DHCP ACK |

## What I learned

The room tied the previous networking basics into a working local network. Devices connect through a switch in a star layout, the router and default gateway handle anything leaving the network, subnetting decides which devices belong together, ARP translates IP addresses into MAC addresses so data can actually be delivered, and DHCP hands out IP addresses automatically so nobody has to configure them by hand.

The topology lab also showed that every design has a weak point. A bus dies with its backbone cable, a ring dies with any break in the loop, and a star dies with its central switch. Knowing where a network breaks is as important as knowing how it works, especially in security, where a single point of failure is exactly what an attacker looks for.
