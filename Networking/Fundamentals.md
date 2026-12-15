# Networking Fundamentals

These notes follow the *Computer Networking* study document.

## 1. What is computer networking?

Computer networking is the interconnection of computing devices so they can communicate, exchange information, and share resources. Devices communicate using agreed protocols over wired or wireless links.

## 2. Network types

| Type | Meaning | Typical scope or use |
|---|---|---|
| PAN | Personal Area Network | Connects an individual's nearby devices, often with Bluetooth. |
| LAN | Local Area Network | Connects devices in a limited area such as a home, office, or school. |
| WLAN | Wireless LAN | A LAN that uses wireless technologies such as Wi-Fi. |
| CAN | Campus Area Network | Connects multiple LANs across a campus or organization. |
| MAN | Metropolitan Area Network | Connects networks across a city or metropolitan area. |
| WAN | Wide Area Network | Connects networks over large geographic distances. The Internet is a major example. |
| SAN | Storage Area Network | A dedicated network that gives servers access to shared storage. |

The exact geographic boundaries are not fixed; the important distinction is the purpose and scale of the network.

## 3. Common network devices

### Hub

A hub is a basic Layer 1 device. It repeats incoming signals out of its other ports, so connected devices share the same collision domain. Hubs are largely obsolete.

### Switch

A switch commonly operates at Layer 2. It learns source MAC addresses and builds a MAC address table that maps addresses to ports. It uses that table to forward Ethernet frames toward the correct destination port.

If the destination MAC address is unknown, or the frame is broadcast, the switch floods the frame within the relevant VLAN (except the incoming port). A switch does not need to send every frame to every device.

### Router

A router connects different IP networks. It examines the destination IP address and uses its routing table to decide where to forward a packet. A home router commonly combines several functions in one device.

### Wireless access point

An access point connects Wi-Fi clients to a wired network. In many home devices, the access point, Ethernet switch, and router are combined in one box, but they are separate networking functions.

## 4. MAC addresses and IP addresses

- **MAC address (Layer 2):** An address used for delivery on a local link, such as an Ethernet LAN. A network interface usually has a factory-assigned MAC address, but software can often override it or use a randomized address.
- **IP address (Layer 3):** A logical address used to identify an interface and route packets between networks. It can be assigned manually or dynamically and may change.

A MAC address is not a reliable permanent identity for a person or device. It is primarily used for local-link delivery; routers do not forward Ethernet frames unchanged across the Internet.

### Frames and packets

- Ethernet carries data in **frames**.
- IP carries data in **packets** (also called IP datagrams).
- TCP carries data in **segments**.
- UDP carries data in **datagrams**.

## 5. ARP and local communication

ARP (Address Resolution Protocol) is used on IPv4 local networks to discover the MAC address associated with an IPv4 address on the local link.

For example, when a host needs to send an IPv4 packet to another device on the same subnet, it checks its ARP cache. If it does not have a mapping, it sends an ARP request on the local network. The device using that IPv4 address can reply with its MAC address.

If the destination is outside the local subnet, the host normally resolves the MAC address of its **default gateway**, then sends the frame to the router. The IP packet still has the remote destination IP address.

> ARP does not discover a remote server's MAC address across the Internet. It resolves local-link IPv4 addresses.

## 6. Default gateway

A default gateway is the router (or Layer 3 device) a host sends packets to when the destination is not covered by a more specific route in its routing table. It provides a path to other networks, including the Internet.

## 7. Ports

TCP and UDP ports identify application endpoints on a host. Port numbers range from 0 to 65535.

- **Well-known ports:** 0–1023.
- **Registered ports:** 1024–49151.
- **Dynamic/private ports:** 49152–65535.

A client commonly uses a temporary (ephemeral) source port to connect to a server's listening destination port. For example, an HTTPS client commonly connects to TCP port 443. HTTPS can also use QUIC over UDP, commonly on port 443.

An IP address identifies a network interface for IP communication; a transport-layer port helps identify the application endpoint.