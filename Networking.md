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
