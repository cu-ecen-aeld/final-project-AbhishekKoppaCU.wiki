# Understanding Network Drivers
## What is a Network Driver?
A Network Driver is a software component, typically part of the Linux Kernel, that enables communication between the operating system and a Network Interface Card (NIC).

* Layer: Network drivers operate at Layer 2 (Data Link Layer) of the OSI networking model.

* Kernel Space: These drivers reside in kernel space and interact directly with hardware.

* Interaction with NIC: They receive raw packets from NIC hardware, either through interrupts (NIC signals the CPU when data is ready) or via polling (driver periodically checks NIC for data).

* Packet Handling: Upon receiving data, the driver creates a sk_buff (socket buffer or skb), fills in relevant fields (e.g., packet length, protocol type, device pointers), and sends the packet up to the Linux network stack using netif_rx().

* User-Space Visibility: Once processed by the network stack, the packet becomes available to user-space applications through sockets APIs like recvfrom().

## Packet Reception Block diagram:
+--------------+
|    NIC       |
+--------------+
      |
(Interrupt or Polling)
      |
+--------------+
| Network Driver |
|  (Creates skb) |
+--------------+
      |
(netif_rx())
      |
+--------------+
| Linux Network Stack |
+--------------+
      |
(Socket API e.g. recvfrom())
      |
+--------------+
| User Space App |
+--------------+

# Character Driver vs Network Driver
| Feature      | Character Driver                                  | Network Driver                                  |
|-------------|---------------------------------------------------|-------------------------------------------------|
| Purpose      | Simple byte-stream I/O (read, write, ioctl)       | Handling packets over a network interface       |
| Example      | Serial ports, sensors                             | Ethernet driver, Wi-Fi driver                   |
| Interface    | File abstraction (`/dev/char_device`)             | Network device abstraction (`struct net_device`)|
| Packet Concept | No concept of "packets", just raw data         | Packets (`sk_buffs`) are fundamental            |
| Interaction  | `read()`, `write()`                               | `netif_rx()`, `ndo_start_xmit()`                |
| APIs         | `ioctl()`                                         | `net_device_ops`, `netif_rx()`                  |

Although character drivers and network drivers operate in different domains (simple data vs packets), both follow a similar kernel development pattern. In both drivers, a private structure (priv) is used extensively to hold driver-specific state and configuration. In character drivers, this private structure is often attached using the file->private_data field, while in network drivers, it is accessed via the netdev_priv(struct net_device *dev) function. This "priv" structure is fundamental because it cleanly separates the generic kernel interfaces (file_operations or net_device_ops) from the driver's internal logic. In both types of drivers, this design enables modular, clean, and maintainable code. Whether handling bytes or complex network packets, the driver code always refers back to this private structure to maintain context, manage state, and perform specific operations tied to the instance of the device.




# My Project: Simple Network Driver Using Character Driver Simulation
## Motivation:
* Understand how to build a Kernel Module from scratch.

* Learn the mechanics of a Network Driver.

* Face and solve real-world challenges like:

* Packet Construction and Parsing

* Reception and Transmission handling

* Byte Ordering Issues (endianness)

* User Space <-> Kernel Space Communication

## Project Design Overview
Problem: I had no real NIC attached.  

Solution: I simulated NIC behavior using a Character Device Driver alongside the Network Driver.

### Project Block Diagram:
User Space (Sender Socket)  -> ioctl() -> Character Driver -> Network Driver (TX)  

User Space (Receiver Socket) <- read()  <- Character Driver <- Network Driver (RX)

### Transmission:
* User space sends data via ioctl() to Character Driver.  

* Character Driver hands it over to Network Driver.  

* Network Driver constructs full UDP/IP packet and queues it for transmission.  

### Reception
* Receiver socket on another RPi fetches the packet.  

* Receiver socket writes received data to Character Driver.  

* Character Driver forwards it to Network Driver's RX path.

* Network Driver injects it into the network stack (like real NIC).

* Data is available to other components (e.g., actuator driver via /tmp/proxpipe).

### Detailed Steps
1. Transmitting a Packet (Simulated TX):
* Data from user space arrives via ioctl().

* The Character Driver passes it to a helper function.

* This function constructs an Ethernet frame with IP and UDP headers:

* IP header fields: version, header length, total length, source/destination IP.

* UDP header fields: source port, destination port, payload length.

* Packet is placed into an sk_buff (socket buffer).

* pinet_tx() queues the skb for transmission.

2. Receiving a Packet (Simulated RX)
* Data from network arrives at the receiver socket.

* Receiver app writes the data to the Character Driver.

* Character Driver calls the Network Driver's receive function.

* netif_rx() is used to push the packet into the Linux network stack.

### Challenges Faced and Solutions:
1. Communication Between Two Devices

* Problem: Establishing a UDP link between two RPis (or RPi + VM).

* Learning: Devices must be on the same IP subnet, and in bridged or local networking mode.

* Extra: VM networking needed to be configured to "Bridged Adapter".

2. No NIC Present
* Solution: Used a Character Driver to simulate NIC behavior.

3. Kernel/User Space Communication

* Problem: Efficiently moving data between user space and kernel.

* Solution: Used IOCTL for sending data and read() for receiving.

4. Packet Construction
Problem: Proper layout of IP and UDP headers.
Solution:
* Careful memory layout: [payload start] -> [IP Header] [UDP Header] [Actual Data]
* Used kernel structs (struct iphdr, struct udphdr).

5. Byte Ordering Issues
Problem: Different endianess between Host CPU and Network.
Solution:
* Used htons(), htonl() while writing headers.

* Used ntohs(), ntohl() while parsing headers.


# Final Achievements
* Built a custom simulated network driver.

* Understood IP/UDP packetization in kernel.

* Learned how to move data safely between user space and kernel space.

* Built a communication link between two Raspberry Pi devices over UDP.

* Gained insights into challenges real network drivers face (alignment, performance, correctness).

* Set up actuator control based on real-time sensor data transmission.

# Additional Improvements (Future Scope)
* Implement real checksum computation for IP and UDP headers.

* Use Netfilter hooks to inspect live traffic.

* Replace character driver simulation with virtual NIC devices (e.g., TUN/TAP).

* Build an interrupt-simulated mechanism instead of polling the char driver.

# Useful References
Linux Device Drivers, 3rd Edition - Network Drivers
Linux Kernel Documentation - sk_buff
Computer Networking, A top-down Approach - Kurose | Ross





