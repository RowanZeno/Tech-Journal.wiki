2/20/26: lab 6.1
In packet tracer I can't figure out how to properly connect the two Mumbai switches to the Mumbai router. I looked up tutorials but the commands don't work because 172.16.0.0 overlaps with seria10/1/0 which is how the router was originally. I didn't make this router from scratch it was given to me and set up by my teacher. 
Turns out they had to redo the packet tracer. 
I learned that in order to know/calculate the subnet mask all you have to do is look at the CIDR. The CIDR tells you how many 1's you have. 8 1's =255
put the rest of the ones in a table like this:
128 64 32 16 8 4 2 1
 1   1  0  0 0 0 0 0

2/24/26:
In a paragraph or two, describe in your own words how traceroute finds the path of routers between a source and destination IP:
Traceroute sends out pings/messages to the default gateway who then find a similar ip address that you are looking for and sends it to that default gateway. Then that default gateway pings the computers on it's network until it finds the ip address and then the destination ip address sends a reply back to the sender once it reaches them. 

3/3/26: Create an entry for configuring static routes so that you can use it as a reference for future labs.
configuring static route: you have to put in commands for each router to make sure they are all connected to one another. If they aren't all connected to each other than they won't be able to ping each other/send messages to each other. In packet tracer: click on a router - go to CLI - type enter - type in the command "enable" - then "config terminal" - example of what you'd type next: 
R2(config)#ip route 192.168.10.0 255.255.255.0 10.10.20.1 
R2(config)#ip route 10.10.10.0 255.255.255.0 10.10.20.1 
R2(config)#ip route 192.168.20.0 255.255.255.0 10.10.20.1 

3/6/26: Include entry for "Static Routing" on Edge Routers: static routing is easier when there's only two routers and four networks. 
Include any issues/troubleshooting steps
I kept getting the ip route command wrong by putting in the wrong destination network and next hop. my teacher helped me identify what the next hop number was and helped me realize I was putting in the computer ip rather than the whole networks. 

3/17/26: in the CLI tab you can press the up arrow key to show your previous command. it makes running the same command faster.
commands used:
R1:
enable
config terminal
router rip
version 2
network 192.168.20.0
network 10.10.10.0
network 10.10.20.0

R2:
enable
config terminal
router rip
version 2
network 192.168.30.0
network 10.10.20.0

R3:
enable
config terminal
router rip
version 2
network 192.168.10.0
network 10.10.10.0

3/20/26:
DHCP: dynamic host configuration protocol. DHCP have leases that only last a certain period of time. 
DORA: discover, offer, request, acknowledgement. (4 step process) DHCP client to DHCP server. renewing and rebinding DHCP skips to request and acknowledgement. for rebinding it sends a request broadcast. 

wild card mask is the opposite of a subnet mask. example: subnet:255.255.255.0 wild card mask:0.0.0.255

9.2 lab:
R2: CLI, enable, config terminal, router ospf 1, network 192.168.30.0 0.0.0.255 area 0, network 10.10.20.0 0.0.0.255 area 0

R3:same basic commands, network 192.168.10.0 0.0.0.255 area 0, network 10.10.10.0 0.0.0.255 area 0

R1:same basic commands, network 192.168.20.0 0.0.0.255 area 0, network 10.10.10.0 0.0.0.255 area 0, network 10.10.20.0 0.0.0.255 area 0

command: show ip ospf neighbor. I had no trouble with this lab. 

3/24/26: lab 10.1
How do you set the IP and subnet mask on different interfaces of a multilayer switch? You write different ones on different FastEthernets. 
How do you enter simulation mode in Packet Tracer? You press the simulation button in the bottom right corner. 
How do you set which types of packets you want to see in Simulation Mode? In event list you press edit filters and make sure the ones you want to see are on and the ones you don't want to see are off. 

Document the use of "Simulation Mode": it's used to show where ping/data travels between different devices on a network. it helps looks for specific type of data.
Document how to save configurations on routers: you go into the router, go to config, in settings press save which is next to NVRAM. 
Enter useful Packet Tracer Tips/Tricks you pick up: when testing ping it most likely will fail at first but that doesn't mean your set up is wrong. try it again and it should succeed if you configured your devices correctly. 

3/27/26: just worked on essay outline.

3/31/26:
Entry for creating VLANs on a switch: you assign each VLAN a number and name. you then give them one of the fastEthernets. in order to do those steps, you have to go into the config tab of the switch. there's VLAN database tab here you can add a VLAN. 
Entry for configuring an interface as an Access port: Access port is default for the switch. 
Entry for configuring an interface as a Trunk port: For a trunk port you just go to the gigabit/Ethernet and change access to trunk and then make sure your VLANs box is checked/on. 

4/3/26:
press on the wireless router, go to the GUI tab, turn internet connection type to static ip, turn the internet ip address into 192.168.30.1 and give it a subnet mask of 255.255.255.0, scroll down to router ip, which is in network setup, and use the LAN ip address and subnet mask in the table, then enable DHCP server, and save settings. go to wireless, network mode: wireless-N only, I named mine wireless and then disable SSID broadcast. save settings and then go to wireless security, security mode: WPA2 personnel, and my passphrase was password, save settings. on each of the laptops go to PC wireless in the desktop tab, profiles, new, put in the name you chose, I did wireless, click next till you see wireless security and change it to WPA2 personal, then enter your passphrase, mine was password, then press save, and connect to network. Connect the Wired Router to the Wireless Router using a crossover cable and correct ports. Connect the Wired Router to the Web Server using a crossover cable and the correct ports. make sure to follow the ip configs in the table. then press on the laptops, go to desktop and go to web browser and type the servers ip address to see if its connected. 

problems: I made the internet ip address and ip address the same but it doesn't work. even when I change the ip address's last number to a different number it still says that it's in the internet ip address range so it doesn't work. it turned out to be a teacher error. I did everything the way I was supposed to but the laptops refuse to connect to the server. I had to redo the entire lab. 

4/7/26: taking quiz 2. 
study guide I made for quiz:
IGP vs EGP: IGP - manages routing within a single system. EGP - manages routing between different systems.
Distance Vector vs. Link State: Dis.Vec. only share their routing tables with neighbors. Link State shares their data with everyone.
Definition of VLAN: Virtual Local Area Network. connects devices that are on different routers. 
Access vs Trunk Ports: Access ports - connect end devices to 1 VLAN. Trunk ports - connect routers with multiple VLANs. 
