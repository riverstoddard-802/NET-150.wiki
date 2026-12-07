OSI Model

Layers 1-4

    Layer 1 - Physical, The literal Physical parts, hubs
    Layer 2 - Data link, Switch, Broadcast Domain, MAC addresses 
    Layer 3 - Network
    Layer 4 - Transport
    Layer 5 - Sessions
    Layer 6 - Presentation
    Layer 7 - Applications

Devices - OSI layer, function, configurations needed, etc.

  Hub - Layer 1 (Physical), A hub is a multiport device, which has multiple ports in a device and shares the data to multiple ports altogether. A hub acts as a dumb switch that does not know, which data needs to be forwarded where so it broadcasts or sends the data to each port.

  Switch - Layer 2 (Datalink), Switch reads MAC address and builds a MAC address table and sends frames to the destination port, 

  Multilayer Switch, a network switch that forwards data at OSI Layer 2 (using MAC addresses) while also handling Layer 3 routing (using IP addresses) and sometimes higher-layer tasks in hardware

  Router - Layer 3 (Network), routers guide and direct network data, using packets that contain various kinds of data—such as files, communications, and simple transmissions like web interactions.

**Addresses/configuration**

  What does a MAC address look like - The MAC address is a 12 digit hexadecimal number that is most often displayed with a colon or hypen separating every two digits (an octet), making it easier to read.

  Identify vendor/manufacturer/OUI and UID of MAC address - OUI / Vendor Prefix (first 6 hex digits / 3 bytes, e.g., AA:BB:CC): Assigned by the IEEE to identify the manufacturer or vendor—though some block types like MA-M (28-bit) or MA-S (36-bit) extend past the first 6 hex characters. - UID / Device ID (remaining hex digits, e.g., 11:22:33): Assigned by the vendor to distinguish one individual network interface from another within their allocated block.

  What does an IPv4 address look like - 123.123.123, 192.168.0.1, 0.0.0.0 - The IPv4 address is a 32-bit number that uniquely identifies a network interface on a machine. An IPv4 address is typically written in decimal digits, formatted as four 8-bit fields separated by periods. Each 8-bit field represents a byte of the IPv4 address. This form of representing the bytes of an IPv4 address is often referred to as the dotted-decimal format. 

  How do you define the network ID and host ID of an IP address - the network ID (which identifies the specific network or subnet) and the host ID (which identifies a specific device on that network)

  Reserved/private IP address ranges - 10.0.0.0/8 10.0.0.0 – 10.255.255.255, 172.16.0.0/12 172.16.0.0 – 172.31.255.255, 192.168.0.0/16 192.168.0.0 – 192.168.255.255

  Subnet mask allocation for hosts/VLSM - matching each network segment's exact host count to the smallest fitting IPv4 block, starting with the largest subnet first
     Note: try to find a better VLSM table and add it to your Tech Journal
<img width="233" height="216" alt="image" src="https://github.com/user-attachments/assets/00d362cf-91d8-4ca7-a7e0-c1c4857c065a" />

  Wildcard mask - A wildcard mask is a 32-bit number used in computer networking to tell routers and firewalls which bits of an IP address must match exactly (0) and which bits can vary or be ignored (1).

**Switches and Routers**

  Network topologies

  Ring = Ring Topology is a network configuration in which each device is connected to two other devices, forming a closed circular path. Data travels around the ring in a fixed direction until it reaches its destination.

  Mesh = Mesh Topology is a network structure in which each device is connected to multiple other devices, creating several communication paths within the network. It provides high redundancy and reliability.

  Bus = Bus Topology is a network structure in which all devices are connected to a single main communication cable called the backbone. Data sent by any device travels along this common cable and is received by the intended device.

  Star = Most commonly used for LAN - Star Topology is a network layout in which all devices are connected to a central device such as a switch or hub.

  MAC Address Tables - a lookup table inside a network switch that maps device MAC addresses to specific switch ports and VLANs so Ethernet frames go straight to the right place instead of flooding every port.

<img width="334" height="265" alt="image" src="https://github.com/user-attachments/assets/66d2b755-7e96-4113-b394-3e7945e20799" />

  Routing tables - a data table stored in a router or network host that lists pathways to network destinations and tells the device where to send data packets next

<img width="715" height="511" alt="image" src="https://github.com/user-attachments/assets/3b8fef36-0c45-4432-bfbe-03424b1216ae" />

  Default gateway - The default gateway is the IP address of the router interface a host sends traffic to when the destination is outside its own subnet.

  Static vs dynamic routing - Static routing uses manually entered paths set by a network administrator, while dynamic routing lets routers automatically discover and update paths using routing protocols

  Wireless routing - the process of directing data packets across wireless networks

  VLANs - Layer 3 (Network) - Virtual Local Area Network - Trunk Ports (Connects switches to other switches) - Access Ports (connects switches to end devices)
   
  Subnet Mask - A subnet mask is a 32-bit number used with an IP address to divide it into two parts the network ID, an the host ID. Divides network into small chunks

  Broadcast Domain - A broadcast domain is the set of devices that receive a Layer 2 broadcast, such as a frame sent to FF:FF:FF:FF:FF:FF  or an ARP request.

**Wireless networking terms**

  SSID - Service Set Identifier is the technical name of a Wi-Fi network that your router or access point broadcasts so nearby devices can find and join it. It appears in your device's list of available Wi-Fi networks.

  Access Point - (WAP or AP) is a networking device that acts as a bridge, letting wireless devices (like phones, laptops, and smart gadgets) connect to a wired local area network (LAN) over Wi-Fi

  Channel - a pathway—either a physical medium or a logical connection—used to carry data signals between devices

  WPA2 - a wireless security protocol introduced in 2004 that encrypts Wi-Fi traffic and authenticates devices using 128-bit AES encryption and the CCMP protocol

  DHCP - Dynamic Host Configuration Protocol (DHCP) automatically assigns IP addresses and network settings—like the subnet mask, default gateway, and DNS servers—to devices when they join an IP network

**Commands**

  Function and appearance of ipconfig and ipconfig /all - ipconfig shows a quick summary of basic TCP/IP settings for active Windows network adapters, while ipconfig /all expands that view with detailed hardware, DHCP, and DNS information across all adapters

  Function and appearance of ping - a command-line network diagnostic tool used to test whether a specific device or server is reachable across an Internet Protocol (IP) network

  Function and appearance of tracert - a network diagnostic utility used to track and display the exact path that data packets take to reach a specific destination

  Function and appearance of nslookup - a text-based command-line tool that queries Domain Name System (DNS) servers to map domain names to IP addresses, run reverse IP lookups, and check DNS records for troubleshooting

**Protocols**

  ICMP - Internet Control Message Protocol (ICMP) is a connectionless network-layer (Layer 3) supporting protocol in the Internet protocol suite that routers and hosts use to report delivery errors and run network diagnostics - does not carry end-user application data or use port numbers; instead, it sends control and status messages encapsulated inside IP packets

  ARP - Address Resolution Protocol, Makes a internal table that connects/relates a IPv4 to a MAC address, Computer joins network and requests IPv4 to router, Maps a IPv4 to a MAC address on the network

  DHCP - Dynamic Host Configuration Protocol (DHCP) automatically assigns IP addresses and network settings—like the subnet mask, default gateway, and DNS servers—to devices when they join an IP network

  HTTP - HTTP (Hypertext Transfer Protocol) is the application-layer protocol that powers data exchange on the web, letting clients like browsers and apps fetch resources and send data to servers

  RIPv2 - Routing Information Protocol version 2 (RIPv2) is a classless distance-vector interior gateway protocol (IGP) that uses UDP port 520 and measures path cost by hop count up to a maximum of 15 hops (with 16 meaning unreachable)

  OSPF - "Open Shortest Path First", a link-state interior gateway protocol (IGP) that finds the fastest path for IP packets within a single autonomous system. It runs directly over IP (protocol 89), uses multicast addresses (224.0.0.5/224.0.0.6 for IPv4 and ff02::5/ff02::6 for IPv6)

  IGP vs EGP - Interior Gateway Protocols (IGPs) route traffic inside a single Autonomous System (AS) or organization, while Exterior Gateway Protocols (EGPs) route traffic between different Autonomous Systems, such as across the internet

**Security**

  CIA foundations - **Confidentiality** (Keeps sensitive data private so only authorized people, systems, or processes can view it. Common controls include encryption, multi-factor authentication (MFA), least-privilege access, and physical locks.), **Integrity** (Ensures data stays accurate, complete, and trustworthy—and hasn't been tampered with or improperly altered. Common controls include hashing/checksums, digital signatures, write permissions, change management, and audit logs.), and **Availability** (Ensures authorized users can reliably access systems and data when they need them. Common controls include backups, redundant hardware/networks, failover systems, DDoS protections, and disaster recovery plans.)

  Firewall - a network security system that monitors and controls inbound and outbound network traffic based on preset security rules

  IDS vs IPS - An Intrusion Detection System (IDS) monitors traffic and alerts administrators to suspicious activity, while an Intrusion Prevention System (IPS) monitors traffic in real time and actively blocks threats

**Packet Tracer**

  Connect PCs to switches

  Connect switches to routers

  Connect routers to routers

  Configure router interfaces (router port enabled, IP address, subnet mask)

  Configure PCs/host devices (IP address, subnet mask, default gateway) - SET DEFAULT GATEWAY EVERY TIME

  PDU vs ping - a Simple PDU (Protocol Data Unit) is essentially a graphical, one-shot ping between two devices

  Configure switch ports with VLANs (trunk vs access port, assign VLAN number)

  Configure wireless router and join to laptop

  Troubleshooting methodology and approaches

