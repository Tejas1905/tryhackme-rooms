# What is Networking?

- **Platform:** TryHackMe
- **Room:** [What is Networking?](https://tryhackme.com/room/whatisnetworking7qn)
- **Date completed:** 23 December 2026
- **Topic:** Networking fundamentals — IP addresses, MAC addresses, MAC spoofing and ping

## About the room

This room was my first proper step into networking. A network is simply devices connected together so they can communicate and share resources. The Internet is the biggest example of this: a network of many smaller private networks connected together. The World Wide Web, which made the Internet usable for sharing information, was invented by Tim Berners-Lee.

The main idea of the room was identification. For devices to communicate in an organised way, they need to be identifiable on the network. The room compared this to people: we have a name, which can change, and fingerprints, which cannot. Devices have the same two kinds of identity. An IP address is like the name, because it can change and can later be given to a different device. A MAC address is like the fingerprint, because it is assigned to the network interface at the factory.

## IP addresses

IP stands for Internet Protocol. An IPv4 address is a set of numbers divided into four sections called octets, such as `192.168.1.77`. An IP address identifies a host on a network for a period of time, and the same address cannot be active on two devices in the same network at once.

Devices can have both a private and a public IP address. The private address identifies the device among other devices on its local network, while the public address identifies it on the Internet and is given out by the Internet Service Provider. In the room's example, two computers on the same home network had different private addresses, `192.168.1.77` and `192.168.1.74`, but shared the same public address for anything sent to the Internet.

IPv4 only allows about 4.29 billion addresses, which is not enough as more and more devices come online. IPv6 was created to solve this shortage and supports up to 2^128 addresses, which is effectively unlimited for practical purposes.

## MAC addresses and spoofing

MAC stands for Media Access Control. Every network interface is assigned a unique MAC address at the factory. It is a twelve-character hexadecimal number, split into pairs and separated by colons, such as `a4:c3:f0:85:ac:2d`. The first six characters identify the company that made the interface, and the last six are unique to that device.

The interesting part is that a MAC address can be faked. This is called spoofing: a device pretends to be another device by using its MAC address. It can break security designs that assume a device is trustworthy just because of its MAC address. If a firewall only allows communication from an administrator's MAC address, an attacker who spoofs that address will be treated as the administrator.

The room's interactive lab replicated a hotel Wi-Fi network where access has to be paid for. Alice had paid, so her packets reached the TryHackMe website. Bob had not, so the router binned his packets. By changing Bob's MAC address to match Alice's, the router treated Bob's traffic as Alice's and let it through, which revealed the flag `THM{YOU_GOT_ON_TRYHACKME}`. Places like cafes and hotels really do use MAC address control on guest Wi-Fi, which is why this works as an attack.

## Ping

The last task covered ping, a basic tool for checking whether a connection to another device exists and how fast it is. Ping uses the ICMP protocol, sending echo requests and measuring the time for echo replies to come back. The syntax is simple: `ping 10.10.10.10` pings the host at that address.

In the interactive lab, I pinged `8.8.8.8` and received the flag `THM{I_PINGED_THE_SERVER}`.

## Answers

| Question | Answer |
| --- | --- |
| Key term for devices that are connected together | Network |
| Who invented the World Wide Web? | Tim Berners-Lee |
| What does "IP" stand for? | Internet Protocol |
| What is each section of an IP address called? | Octet |
| How many sections does an IPv4 address have? | 4 |
| What does "MAC" stand for? | Media Access Control |
| Flag after spoofing the MAC address in the lab | `THM{YOU_GOT_ON_TRYHACKME}` |
| What protocol does ping use? | ICMP |
| Syntax to ping 10.10.10.10 | `ping 10.10.10.10` |
| Flag from pinging 8.8.8.8 | `THM{I_PINGED_THE_SERVER}` |

## What I learned

The name-and-fingerprint comparison made the two address types easy to remember. An IP address is where a device currently is on a network, and it can change. A MAC address is what the device's network interface permanently is, at least on paper.

The spoofing lab was the part that connected this to security for me. A MAC address looks like a permanent identity, but software can change what a device claims to be, so trusting a MAC address alone is a weak security design. That is a pattern I expect to see again: an identifier is only trustworthy if it cannot simply be copied.
