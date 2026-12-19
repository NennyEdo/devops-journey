# Networking: How data travels
- TCP/IP has 4 layers: Application, Transport, Internet, Link
- HTTPS = HTTP + TLS encryption, usually on port 443

##  Network Type
- Lan(Local area network)- a network that connects computers and device in small areas, like home, office so they can share files,printers,cctv or use the internet.
- WLAN (Wireless LAN) similar to LAN but it is without cble e.g nectwork connection in places like malls, Multiple building, offices (wireless connection with phone, laptop through wifi)
- WAN (Wide area network) Network that connects computer over long distances and continent, across cities and countries, like connection from US To Nigeria 
- Internet (Largest WAN) network connection from different WAN
- CAN (Campus are network) It is a private, high-speed network that connects several buildings in one campus or limited area like university, hospitals

## Traffic flow
- Unicast (One to one connection, data goes from one device to a specific device e.g data goes from a client to server e.g  customer that sends communiaction or data durect to server)
- Multicast (One to group, data goes from one device to many devices e.g someone stays in a hotel to watch tv that shows what some other tv shows, group only e.g Neflix)
- Broadcast (One to all e.g if one sends a broadast in that network, everyone on that network will be able to receive that traffic)

## Networking Devices
- Hub ( A network device that connects multiple computing device in a LAN e.g the disadvantage of a hub is that it sends data to all connected devices on that LAN there, all connected device share same bandwidth, there is no filtering done, it is not intelligent, it slow)
- Switch (A switch connects devices in the same VLAN, switch has 24 seperate ports, can be physical or virtual, switch send data to only intended device(target device) it allows bandwidth segmentation, switch is faster and secure and more intilleng compared to a Hub, can handle to devices unlike hub)
- VLAN  (A switch can be configured (virtually) into seperate segment in a LAN called Virtual LAN that can be used to group devices logically) Advantages, yu can configure differet VLANs in segments, e.g seperae VLAN for different departments so that communication from one team will happen just within that team, it is more secure devices in one VLAN cannot see traffic from other VLANs, isolation, data only goes to the right VLAN.
- Router
-   Connects different LAN networks or VLANs together, networks that are not the same will be connected using router
-   Phyical or virtual
-   How to connect a router (If you have two different location procure a router in both location >> connect the router to LAN >> Then reach out to your network provider to get WAN configuration)

## Wireless network devices
- WAPS (Wireless access point)

## IP Address
- Internet protocol address, a set of rules that governs how data is sent or received through internet
-   Address of the client is called "client ip address"
-   Address of the server is called "server IP address"

## Format of IP addressing

### HOW TO Confirm your IP Address
-   On Windows 
`` bash
iponfig
``

- On Linux 
``` bash
ip addr
```
### IP VERSIONS
- IPV4 AND IPV6

- IPV4 is written in decimal notation and Has 32 bits (4 fields with one byte long)
e.g of ipv4 [192.178.223.101]

- IPV6 is written in Hexadecimal notation

### How can computer read and understand IP
- Computing device uses Binary numbering system in zeros and one (01001101010)


## Lab 1: ping and tracert

- Hop 1: 192.168.0.1 (home router), ~2 ms
- Hop 2: timed out (router not answering probes)
- Hop 3: 10.10.25.73 (private IP, likely ISP), ~20 ms
- Biggest jump: hop 2 to 3, where traffic leaves my home network
- Lesson: `*` means no reply to the probe, not necessarily a broken connection

