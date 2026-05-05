
### **(i) SNMP (Simple Network Management Protocol)**

- **Core Purpose & Architecture:** SNMP is an application-layer protocol widely used for monitoring, configuring, and managing network devices (routers, switches, servers, printers) from a central location. It operates primarily on a Client-Server or Manager-Agent model.
    
- **Key Components:** The architecture relies on three main components: an **SNMP Manager** (the central monitoring console), an **SNMP Agent** (a software module residing on the managed device that collects metrics), and a **MIB** (Management Information Base), which is a hierarchical, structured database of the parameters and variables the device can expose or modify.
    
- **Basic Operations:** The manager and agents communicate using a set of simple, standard commands: **GET** (used by the manager to retrieve a specific metric, like CPU load or interface bandwidth), **SET** (used by the manager to remotely modify a device's configuration), and **TRAP** (an unsolicited, asynchronous alert sent by the agent to the manager to immediately report a critical event, such as a link failure).
    
- **Evolution and Security:** While early versions (SNMPv1 and SNMPv2c) were widely adopted, they lacked robust security and transmitted data (including community strings used as passwords) in plain text. **SNMPv3** is the current standard, introducing critical security enhancements including strong data encryption, message integrity checks, and secure user authentication to prevent unauthorized tampering with network infrastructure.
    

---

### **(ii) DNS (Domain Name System)**

- **Primary Function:** DNS acts as the decentralized, hierarchical "phonebook" of the Internet. Its primary role is to translate human-readable domain names (like `[www.example.com](https://www.example.com)`) into the numerical IP addresses (like `192.168.1.1` or an IPv6 equivalent) that network routers use to identify devices and route data packets.
    
- **Hierarchical Structure:** The system is organized in an inverted tree structure to distribute the load globally. It starts with **Root Servers** at the top, followed by **Top-Level Domain (TLD) Servers** (managing extensions like .com, .org, .edu, or .in), and finally **Authoritative Name Servers**, which hold the actual, verified DNS records (A records, MX records, etc.) for specific domains.
    
- **The Resolution Process:** When a client application (like a web browser) requests a web page, the local DNS resolver first checks its cache. If the IP address is not found, the resolver performs a **Recursive Query**, systematically asking the Root, then the TLD, and finally the Authoritative server until the correct IP address is located and returned to the client.
    
- **Importance of Caching:** To drastically reduce network traffic, lower query latency, and decrease the processing load on root and authoritative servers, DNS relies heavily on **caching**. Local operating systems, ISPs, and resolvers temporarily store previously resolved IP addresses for a specified duration known as the Time-To-Live (TTL).
    

---

### **(iii) Data Compression**

- **Definition & Objective:** Data compression (often conceptualized at the Presentation Layer of the OSI reference model) is the process of encoding information using fewer bits than its original representation. Its primary objectives in networking are to conserve storage capacity and significantly reduce the bandwidth required for transmission over communication channels.
    
- **Lossless Compression:** In this methodology, mathematical algorithms reduce the data size without any loss of the original information, ensuring the exact original file can be perfectly reconstructed upon decompression. This is mandatory for critical data like text documents, executable programs, and source code. Common techniques include Run-Length Encoding, Huffman Coding, and Lempel-Ziv-Welch (LZW).
    
- **Lossy Compression:** This technique achieves vastly higher compression ratios by permanently identifying and discarding redundant, unnecessary, or less critical information. It is heavily utilized for multimedia files (such as JPEG for images, MP3 for audio, and MP4 for video) where minor quality degradation is acceptable and generally imperceptible to human senses.
    
- **Impact on Network Performance:** By shrinking the physical payload size of packets, data compression effectively increases the "throughput" of a network link. It decreases overall transmission time, lowers network congestion, and makes highly efficient use of limited or expensive bandwidth, which is especially critical in low-speed connections or heavy-traffic WAN environments.