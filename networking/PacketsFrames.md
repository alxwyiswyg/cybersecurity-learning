# Packets and Frames

**Packet** - A piece of data used at Layer 3 (Network Layer). It contains information such as an IP header and a payload.

**Frame** - Encapsulates a packet and adds information such as MAC addresses.

**TCP/IP** (Transmission Control Protocol/Internet Protocol) - networking model similar to OSI model. It has 4 layers and can be seen as a simplified version of the OSI model

- Application
- Transport
- Internet
- Network Interface

## TCP Three-way handshake:
1. **SYN** - It is used to initiate a connection and synchronize sequence numbers between two devices.
2. **SYN/ACK** - Packet send by server to acknowledge the attempt to connect was made by client.
3. **ACK** - Used by the client or server to confirm that data has been received.

- **Syn**chronize
- **Ack**nowledge
## TCP Data Transfer

**DATA** - Devices exchange data after establishing a connection.

## TCP Connection Closing

**FIN** - Used to close a connection normally.

**RST** - Used to reset or reject a connection.
