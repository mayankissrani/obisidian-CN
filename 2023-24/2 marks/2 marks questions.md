
![[Pasted image 20260506181849.png]]

## ANSWER (a)

- **Resource Sharing:** Allows multiple users to share physical hardware (like printers and storage drives) and software resources (like centralized databases and applications) to reduce overall costs.
    
- **Interpersonal Communication:** Facilitates seamless, real-time communication across the globe through emails, video conferencing, instant messaging, and Voice over IP (VoIP).
    
- **Centralized Information Access:** Enables users to access massive amounts of distributed information rapidly via the World Wide Web, cloud storage, and remote database servers.
    
- **E-Commerce and Services:** Serves as the backbone for modern digital economies, enabling online banking, digital marketplaces, supply chain management, and multimedia entertainment (like streaming and online gaming).


## ANSWER (b)

**Advantages:**

- **High Reliability & Fault Tolerance:** If one link or node fails, it does not bring down the entire network, as data can be dynamically routed through alternative paths.
    
- **High Security & Privacy:** Because every connection is a dedicated point-to-point link, unauthorized nodes cannot intercept or interfere with the data being transmitted between two devices.
    

**Disadvantages:**

- **High Cost:** It is the most expensive topology to implement because it requires a massive amount of cabling and multiple I/O ports on every device (specifically, $n(n-1)/2$ links for $n$ nodes).
    
- **Complex Installation & Scalability:** Wiring, installing, and reconfiguring a fully connected mesh network is highly complex and physically bulky, making it very difficult to scale up as the number of nodes increases.


## ANSWER (c)

- **Fixed-size framing:** The size of every frame is constant and predetermined. No delimiter or boundary bits are needed because the fixed length itself indicates the end of the frame (e.g., ATM cells which are always 53 bytes).
    
- **Variable-size framing:** The size of the frame can vary depending on the data payload. It requires explicit delimiters (like bit stuffing or character stuffing) to mark the beginning and end of each frame (e.g., Ethernet frames).
    

## ANSWER (d)

- A bridge is a Data Link Layer device that connects two or more LAN segments to create a single, larger network.
    
- It works by examining the source MAC address of incoming frames to build a forwarding table, and uses the destination MAC address to selectively filter or forward traffic only to the segment where the destination resides, thereby reducing collisions.
    

## ANSWER (e)

   Delivery refers to how the network layer handles a packet to ensure it reaches its final destination. It is categorized into two types:

- **Direct Delivery:** The sender and the final destination host are on the exact same physical network.
    
- **Indirect Delivery:** The destination host is on a different network, requiring the packet to be routed through one or more intermediate routers to reach it.
    

## ANSWER (f)

- The Token Bucket is a traffic shaping algorithm that generates "tokens" at a constant, fixed rate and stores them in a bucket of a specific capacity.
    
- In order to transmit a data packet, the sender must consume a token. This guarantees a steady average transmission rate while uniquely allowing for sudden bursts of data (up to the number of tokens currently in the bucket).
    

## ANSWER (g)

- Registered ports are the port numbers ranging from **1024 to 49151**.
    
- While not strictly controlled by IANA (Internet Assigned Numbers Authority) like well-known ports, they can be registered by software vendors to prevent conflict and are used for specific user applications or temporary processes (e.g., Port 8080 is often registered for alternate HTTP web traffic).
    

## ANSWER (h)

- **Connection-Oriented:** Requires establishing a dedicated logical path (handshake) before sending data. It guarantees reliable, in-order delivery and acknowledges received packets (Example: **TCP**).
    
- **Connection-Less:** No prior connection setup is required. Each packet is treated independently and routed dynamically. It is faster and requires less overhead, but does not guarantee delivery or packet order (Example: **UDP**).
    

## ANSWER (i)

- Telnet (Teletype Network) is an older application-layer protocol used to provide bidirectional, interactive, text-based communication with a remote computer over a network.
    
- It allows a user to remotely log in and execute commands on a server via a virtual terminal. Because it transmits all data (including passwords) in unencrypted plain text, it is largely considered insecure today and has been replaced by SSH.
    

## ANSWER (j)

- Data compression (handled at the Presentation Layer) is the process of mathematically encoding information using fewer bits than its original representation.
    
- Its primary goal in networking is to reduce the physical size of data payloads, which conserves storage capacity, saves transmission bandwidth, and speeds up the transfer of files across the network.
