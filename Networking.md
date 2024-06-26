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

