# LAN

LAN - Local Area Network

Star Topology - each device is individually connected to the central network device like switch or hub. Most commonly found because of reliability and scalability. This topology is more expensive than any other topology. If the central device fails, the others devices will no longer be able to send or receive data.

Bus Topology - All devices are connected to the same main cable, known as a backbone cable. Because all the data travels through the same cable, the network can become slow. Troubleshooting can also be difficult because it is hard to find the source of a problem. This topology is easy to set up and cost-effective.

Ring topology - Devices are connected directly to each other forming a loop. The data travels through other devices untill it reaches destination. Easy to troubleshoot thanks to only one direction for data to accros the netowrk, but its also isn't efficient way of data traveling because before data reach destination it must go through every single device on the way. Broken device will result in breaking the whole network

Switch - A network device that connects multiple devices in a local network (LAN) and sends data to the correct device using MAC addresses.

Router - Connects networks and passes data between them. It uses routing to choose the path for data.

Switch:
Connects devices within a local network.

Router:
Connects different networks and forwards data between them.

ARP (Address Resolution Protocol) - protocol that allows a device to find another device's MAC address using its ip address in local network 

DHCP (Dynamic Host Configuration Protocol) - a Protocol used to assign an ip address to computer who doesn't have one yet. DHCP can also assign a subnet mask and a default gate.

### DHCP DORA Process
 
1. DHCP Discover - A request to find available DHCP servers on the network.
 
2. DHCP Offer - A server replies with an IP address that the device can use.
 
3. DHCP Request - The device sends a request to confirm that it wants to use the offered IP address.
 
4. DHCP ACK - The server confirms that the device can use the assigned IP address.