All people seem to need data people

Application
Presentation
Session
Transport
Network
Data
Physical

Layer 4 Transport
- This controls things like how the two systems communicate.
  - It needs to be agreed on certain parameters, such as data being sent fully completed and backup plans if things don't go to plan. 
- TCP (FTP, HTTP) and UDP (DNS, NTP) 

Layer 3 Network
- What is the address of the system that it is going to be sent to? That is the work of Layer 3. 
  - EX: If we're trying to upload something to youtube, maybe the computer doesn't know how to get there, but what it's going to have is a default gateway that's going to have a router that it uses to send traffic to when it doesn't know where to send it. 
- IP Addressing, Routers, Routing Protocols

Layer 2 Data
- And the biggest difference between layer three and layer two network identifiers is that the layer two network is a local network. And the addresses on this layer two network really only makes sense within this layer two network. So the layer two network is going to encompass things like the Mac address of my network interface card,
the physical switch, the network interface card on the router is going to have a mac address. 
- Ethernet, WiFi, Fiber Channel, etc..

*Headers**
Layer 5,6,7 - Contains Payload 

Layer 4 - TCP (FTP, HTTP) and UDP (DNS, NTP)

# Layer 2 BUM Traffic: Broadcast, Unknown, Unicast, Multicast  

- IP addresses are things that we control and that we are able to assign to these machines.
  - Basically like a phone number, no one else has the same IP address. 
  - EX: 
![image](https://github.com/Andyjs789/Networking/assets/123623728/abf21f9c-6ea5-4671-a131-e858aed5ec75) 
    - We have computer 1 wanted to connect with computer 2. 
    - Computer 1 has the IP address for computer 2 but does not have the destination MAC. 
      - This is a problem because computers in a local network use MAC address. 
    - This means that computer 1 will make an ARP request. 
      - **Address Resolution Protocol** 
        - It's used to find the MAC address of the device from its known IP address. This means that in order to do ARP, you need the MAC address. This is typically used when knowing the MAC address and wanting to communicate in a local network where the IP address is required. 
    - What happens next is that Computer 1 is sending a broadcast layer 2 which hits the switch. 
      - Because it's a broadcast, it is flooded into every port looking for the IP. 
      - Once it hits Computer 2, it sends an ARP response back. 
        - Once it's received by Computer 1, it is added to its *ARP Table* 
          - **ARP Table**
            - It's tracking which IPs are associated with which MAC addresses. 
              - It's saying, if I need to go to IP address two, I send the Ethernet frame to MAC address two. 
      - Computer 1 will then send a layer two Unicast which will hit the switch destined for MAC 2. 
        - **Unicast** 
          - A one-to-one transmission from one point in the network to another point; that is, one sender and one receiver, each identified by a network address. 
      - The switch will see that the MAC address is for computer 2 and from here on, the two devices can communicate. 
  - All of this, is an example of a broadcast. 
**Layer Two Broadcast**  
- Any Ethernet frame that is sent to the switch that is sent to a specific address called the broadcast address. That broadcast address informs the switch that it needs to be flooded out every single port. 
- ARP Request. 

**Unknown Unicast**    
- The switch does not know which port a MAC address is on. 
![image](https://github.com/Andyjs789/Networking/assets/123623728/64ce7199-0074-4ed9-a4eb-edad5017b4cb)  
  - In the picture, between the switches is what is called an inter switch link. 
    - It can also be called *Daisy Chaining* where you can connect multiple switches together to have them act like one large switch. 
  - EX: Computer 1 wants to communicate with Computer 3 
    - Computer 1 will send an Ethernet frame but because the switch doesn't know where computer 3 or the MAC address is, it will flood out to every port, including the other switch. 
    - When the switch is flooding to the other switch to find MAC 3, the receiving switch sees MAC 3 and will respond to the switch which will update its MAC table. 

Overview: 
- ARP requests are L2 Broadcasts. 
  - Anytime a broadcast is sent out on a layer two Ethernet segment, it will be received by every other machine. 
  - ARP request is trying to find the destination MAC because an IP isn't enough to communicate in a LAN. 
- Unknown Unicast
  - If one of the switches doesn't know how to get traffic to a certain MAC address, it will issue an unknown unicast where it will generate a broadcast out every port on that layer to find the destination MAC and map it. 
- Multicast
  - Where a single source is sending some sort of traffic out to a specific group of receivers. 


# What are routers    

![image](https://github.com/Andyjs789/Networking/assets/123623728/d3806dc8-60ec-4748-9373-7f66b9ffc7ab)  
- In the picture, it is an example of how if Computer 1 needed a MAC destination, it would send an ARP request which is going to be flooded out of every single port connect to every switch. This will result in a lot of traffic. 
  - There's a limit to the size of these Ethernet network, what will need to happen is we would need to start breaking them up into smaller Ethernet networks. That's what a router can do. 

With a Router: 
![image](https://github.com/Andyjs789/Networking/assets/123623728/7406fea8-a2a0-41f0-aaf5-26ea88e1ea05)

In this photo, we can see two different broadcast domains for both switches. 
  - When computer 1 now looks for computer 3 and sends an ARP, it stops at the router. 
    - This is because 
  - By separating these two switches, the broadcast domain is cut in half and the MAC address tables on these switches as well. 

What do routers do?

Routers break up the L2 network.
- Essentially that means that they create a layer three boundary between layer two networks. Broadcasts can't cross a router. 
- They also break up the MAC table 

Each layer two segment has its own unique IP address range, its own IP subnet. 

The router is the default gateway.
- All the computers that are in the subnets, are going to use the interface on the router as their default gateway. 

Routers automatically establishes routes for directly connected networks. They know how to send traffic to the networks that is directly connected to it. 
Hubs use broadcast
Routers use IP address
Switches use MAC addresses

# Breaking Down IP Addresses and Subnets    

Each number in an IP address are called Octets. 
- **Octets** 
  - They break down into Eight binary digits. 
  - EX: 10.1.1.0/24 and 10.1.2.0/24 and 10.1.0.0/16
    - The 24 bits are the network address. 
      - In other words, the first 3 octets are part of the network address because 8*3=24. 
    - This means that they've got an address range of 10.1.1.0 through 255 cause the last number wasn't specified. 
      - 10.1.0.0/16 gives more freedom. This means that only the first two octets are network addresses and the last two can be used however the user wants. 
        - 10.1.0.0 gives you a range from that to 10.1.255.255. 
Within the Subnet, there are some special addresses. 
- **Network Address** 
  - 10.1.1.0 
- **Default Gateway**
  - 10.1.1.1
    - Typically this number is the first usable address after the network address. 
- **Broadcast Address**
  - 10.1.1.255
This means that there are 10.1.1.2 - 10.1.1.254 as options for addresses to be assigned.

# Packet Walk - Follow a Packet Through the Network    

**Payload** 
- This is the data that needs to be sent. In order to send the data we've got to have a source IP address and a destination IP. 

The next two packets are the source IP and the destination IP. 
- From the picture, the first packet is payload, then IP 10.1.1.11 then 10.1.2.13

![image](https://github.com/Andyjs789/Networking/assets/123623728/7ce6c7cd-6b25-4dee-a634-843c6d007370)  

Each computer has its own TCP IP stack. This traffic needs to be sent to the default gateway. 
- From the picture, you can see that because there is a router, there is a gateway, and we know which port it will be on (3). 
  - We also know the MAC address of the router. 
- From here we create an Ethernet frame. 
  - The source MAC address being the computer your starting from which in the picture is MAC1 
  - Then the destination MAC address which will the be Router which is MACR1. 
These Addresses ONLY matter on the COMPUTER 1 Side. 

![image](https://github.com/Andyjs789/Networking/assets/123623728/4e5030cf-1eca-4304-a8bb-d03146e3bc01)


From here, the router will analyze the packet. It first sees that the destination MAC address goes to itself on the computer 1 side of the gateway. 
- After analyzing the fact that the destination is itself, it will look deeper into the layer 3. 
  - It sees that the destination IP is 10.1.2.13 which it recognizes that it is for Computer3 that it's connected too. 
- The router will append a NEW set of layer TWO headers because at the moment the packet ends at the router instead of the destination IP address. 
  - The router has an ARP table and the ARP table deals with associating IP addressing MAC addresses. 
> REMEMBER: ARP DEALS ONLY WITH IP ADDRESSES AND MAC TABLES DEAL WITH MAC ADDRESSES. 
- When creating the new segment, it identifies that the new source MAC is MACR2 which is the MAC that is attached to the router from Computer 3 and the destination address is the MAC3 which is Port 2. This is figured out because of the destination IP address. 
It then arrives at its destination

From here, the receiving computer will analyze the packet. 
- It sees that the source came from the router and the destination is itself. 
- When it looks further, it sees that the IP is again itself to confirm that the packet went to the right place and it sees where the source came from. 
- Lastly, it looks into the payload which is the chunk of the data that was needed to be sent. 

# VLANs: Virtual Local Area Network    

**Physical Segmentation**
- Where we have each group of devices on their own physical switch. 
  - What we can do in the switch is subdivide the switch into virtual local area networks or VLANS. 

![image](https://github.com/Andyjs789/Networking/assets/123623728/42f67a1c-82a4-468f-8683-bee53329964b)  

In the photo, each VLAN is its own broadcast domain.
- If the lobby computer generates a broadcast, that broadcast would normally be received by every machine, but instead it will only be received in VLAN 30 that it was subdivided into. 
  - Essentially this creates a situation where it seems like each subnet has its own switch rather than the subdivided switch that is currently in the picture. 
- The physical switch has a single connection to the router called a trunk port. 
  - **Trunk Port**
    - It's capable of carrying multiple VLANs. 
- The ports that the computers are connected to are going to be called *access ports*
  - An access port belongs to a single VLAN. 

![image](https://github.com/Andyjs789/Networking/assets/123623728/c50243f3-32ed-443d-abbe-ece9470b16a6) 
- This is what it ends up looking like with all the subnets connecting to one switch creating separate VLANs by subdividing them. Then they are all connected through that single switch into the router made possible by the trunk port.
  - This leaves us with 4 separate interfaces, one for each VLAN. These are not physical network interfaces, they are VLAN interfaces in the router. 

VLANs give the capability of creating security boundaries within the router. 
Within each VLAN, all the machines in a VLAN are going to be part of the same subnet. 
- If a broadcast is generated, then that's the same as a broadcast being generated. 
Each VLAN also has a MAC addresses that is local to that specific VLAN.
If you want to get traffic from one VLAN to another, a router is required. 

# WAN: Wide Area Network    

A network that traverses a wide area, a large geographical distance. 

**Edge Router** 
- Edge routers connect to external networks (ISPs), while core routers manage internal network traffic. 

**Dynamic Routing Protocol** 
- Where the routers learn from each other. 
  - Dynamic routing operates with multiple protocols and algorithms that enable routers to exchange network information with other routers. With that capability, routers can choose the optimal path to arrive at a destination. 
  - The primary dynamic routing protocol is the Open Shortest Path First (OSPF).

**Default Route** 
- A configuration of the Internet Protocol (IP) that establishes a forwarding rule for packets when no specific address of a next-hop host is available from the routing table or other routing mechanisms.

# IPSEC VPN: Virtual Private Networks    

