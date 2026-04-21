Layers 1-4: physical, data link, network, transport
Devices - OSI layer, function, configurations needed, etc.
Hub - physical layer, connection point between servers. 
Switch - data link layer, Connects the LAN. 
Multilayer Switch - network and data link layer, enables routing between VLANs. 
Router - transport layer, sends data to where it’s supposed to go. 
Addresses/configuration
What does a MAC address look like - numbers and letters paired into two’s. ex:00:00:00:00:00:00
Identify vendor/manufacturer/OUI and UID of MAC address - the first 6 characters (24 bits) are the OUI and the last 6 characters (24 bits) are the UID. 
What does an IPv4 address look like - 4 numbers. Ex: 192.168.30.1
How do you define the network ID and host ID of an IP address - the first, usually two or more, numbers is the network ID and that one or two numbers are the host ID. 
Reserved/private IP address ranges - 10.0.0.0/8, 172.16.0.0/12, 192.160.0.0/24
Subnet mask allocation for hosts/VLSM - 
Note: try to find a better VLSM table and add it to your Tech Journal
Wildcard mask - an inverted subnet mask, allows or denies all the traffic from a network IP address.
Switches and Routers
Network topologies - star, bus, ring, mesh
MAC Address Tables - a data structure in a network switch that maps specific device MAC addresses to physical switch ports
Routing tables - a digital data table stored in a router or networked device that acts as a map for directing IP data packets to their destinations. It contains rules and paths destination network, next-hop IP, and interface to determine the best route for traffic
Default gateway - it sends information between devices on the same network. 
Static vs dynamic routing - static routing is for communication between one LAN, dynamic routing is for communication between multiple LANs, trunk. 
Wireless routing - devices are on the same network but they aren’t connected physically. They connect, like bluetooth, to routers. 
VLANs - virtual local area network. Data link layer. 
Wireless networking terms
SSID - Service set identifier. the unique, human-readable name of a Wi-Fi network ex: Home_Network_3.
Access Point - a networking hardware device that allows Wi-Fi devices (like laptops and phones) to connect to a wired network, typically using an Ethernet cable connected to a router.
Channel - the communication pathway used to transfer data from a sender to a receiver.
WPA2 - Wi-Fi Protected Access 2, is a security protocol used to encrypt data and protect wireless networks (Wi-Fi) from unauthorized access.
DHCP - Dynamic Host Configuration Protocol, a network management protocol that automatically assigns IP addresses, subnet masks, default gateways, and DNS settings to devices (clients) on a network. It eliminates manual IP configuration, prevents conflicts, and manages IP address "leases" efficiently, often acting within routers to connect devices. 
Commands
Function and appearance of ipconfig and ipconfig /all - it edits a system. For example it can add networks to a default gateway or a computer to a router. 
Function and appearance of ping - ping can be used to make sure devices and networks are connected to each other. Ping looks like messages being sent between devices or networks. 
Function and appearance of tracert - Tracert (trace route) is a Windows command-line utility used to map the path data packets take to a destination, listing every router ("hop") along the way and measuring the latency (time) for each. It helps diagnose network congestion, bottlenecks, and connection failures.
Function and appearance of nslookup - Name Server Lookup is a command-line utility used to query DNS (Domain Name System) servers to find IP addresses, domain mappings, and specific DNS records. It is a critical network troubleshooting tool for diagnosing DNS configuration issues, verifying domain propagation, and investigating security threats like phishing by inspecting domain records.
Protocols
ICMP -  Internet Control Message Protocol is a network layer protocol used by routers and devices to communicate error messages, operational information, and diagnostics regarding IP packet transmission. It acts as a feedback mechanism for network health—reporting if data reaches its destination—and is heavily used in troubleshooting tools like ping and traceroute.
ARP - The Address Resolution Protocol is a fundamental networking protocol used to map a dynamic, logical IP address (Layer 3) to a fixed, physical MAC address (Layer 2) on a local area network (LAN). It enables devices to locate each other and communicate on Ethernet/Wi-Fi networks by finding the specific hardware address needed for data delivery. 
DHCP - Dynamic Host Configuration Protocol, a network management protocol that automatically assigns IP addresses, subnet masks, default gateways, and DNS settings to devices (clients) on a network. It eliminates manual IP configuration, prevents conflicts, and manages IP address "leases" efficiently, often acting within routers to connect devices. 
HTTP - HyperText Transfer Protocol is the foundational set of rules for transferring web data—like HTML, images, and videos—between a client (browser) and a server. It operates on a request-response model, allowing users to load webpages. HTTP is stateless, meaning each request is independent, and it commonly uses TCP for reliable communication.
RIPv2 - Routing Information Protocol version 2 is a distance-vector interior gateway protocol (IGP) used for routing IP traffic in small networks.
OSPF - Open Shortest Path First is a widely used, open-standard interior gateway protocol (IGP) designed to determine the fastest, shortest path for data packets within a single autonomous system.
IGP vs EGP - Interior Gateway Protocols (IGP) route data within a single Autonomous System (AS), while Exterior Gateway Protocols (EGP) route data between different ASes. IGP focuses on speed and interior path efficiency (e.g., OSPF, EIGRP), whereas EGP uses policies and path vectors (e.g., BGP) for inter-network communication.
Security
CIA foundations - Confidentiality, Integrity, and Availability—is a foundational security model designed to guide policies for keeping data and network systems secure. It is considered the cornerstone of information security, providing a framework for identifying vulnerabilities and implementing technical, administrative, or physical controls. 
Firewall - a network security system that monitors and controls incoming and outgoing traffic based on predetermined security rules. It acts as a barrier between trusted internal networks and untrusted external networks (like the internet) to prevent unauthorized access and malicious activity. Firewalls analyze data packets and filter them based on source/destination IP, port numbers, or protocols. 
IDS vs IPS - Intrusion Detection Systems (IDS) and Intrusion Prevention Systems (IPS) are security tools that monitor network traffic, but they differ in action and placement. IDS is passive, alerting administrators to threats, while IPS is active, sitting inline to block attacks in real-time. IDS provides visibility, whereas IPS offers automated protection.
Packet Tracer
Connect PCs to switches - use ethernet cables. 
Connect switches to routers - use ethernet cables, might have to use giganet. 
Connect routers to routers - use ethernet cables, most likely giganet ones. 
Configure router interfaces (router port enabled, IP address, subnet mask) - go into the config tab, press on button for ports, type in ip addresses and subnet masks in their respective areas. 
Configure PCs/host devices (IP address, subnet mask, default gateway) - if they’re on the same network they need to have the same network ID but different host ID, same subnet mask as their default gateway and they need to have the same default gateway as their fellow devices on their network. 
PDU vs ping - In Packet Tracer, Simple PDUs (envelopes) and ping (CLI) both test connectivity but serve different purposes. Use Simple PDUs for quick visual verification and detailed, packet-level inspection in Simulation Mode. Use ping via the Command Line Interface (CLI) for authentic, command-based testing of IP connectivity. 
Configure switch ports with VLANs (trunk vs access port, assign VLAN number) - you need to use the - - - lines (dash-dash-dash) cables to connect both the switches and the devices to the switches. Make sure to change the connection between the switches to be trunk rather than access (or maybe that was gateways or routers). Use VLAN numbers that don’t already exist on the network when making a vLAN. 
Configure wireless router and join to laptop - you have to create a wireless network on the router and make a name and password. Then you sign into it on the laptop. It's mainly in the config tab and the tab that shows the different things the laptop can do. 
Troubleshooting methodology and approaches - 1. The top-down approach. 2. The bottom-up approach. 3. The divide-and-conquer approach/ 4. The follow-the-path approach. 5. The spot-the-differences approach. 6. The move-the-problem approach.
