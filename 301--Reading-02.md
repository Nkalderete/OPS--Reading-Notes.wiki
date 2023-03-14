## Port Scanners

> What is a port?
- A port is a virtual location where networking communication starts and ends

> What does a port scanner send to a port to check the current status?
- A port scanner sends a TCP or UDP network packet and asks the port about their current status. 

> When a port scanner sends a request to connect, what are the three possible responses? Describe them.
- Open, Accepted: The computer responds and asks if there is anything it can do for you.
- Closed, Not Listening: The computer responds that “This port is currently in use and unavailable at this time.”
- Filtered, Dropped, Blocked: The computer doesn’t even bother to respond.

> What is the difference between TCP and UDP?
- TCP sends each packet in order and checks for errors, verification and a 3 way handshake to confirm each packet is successful.
- UDP doesn't check for errors and is generally faster. Used widely for streaming and online video games. If a packet is missed it's gone forever



## Ports

> Telnet
- TCP port 23
- Sends information that is NOT encrypted. 

> SSH
- TCP port 22
- All information sent over network is encrypted.

> DNS
- TCP port 53/ UDP port 53 (primarily UDP)
- Communication is commonly used to convert the name that you’re typing in to the IP address of the service.

> SMTP
- TCP port 25
- Simple Mail transfer Protocol, used for sending and recieving email

> HTTP
- TCP port 80
- The Hypertext Transfer Protocol (HTTP) is the foundation of the World Wide Web, and is used to load webpages using hypertext links.

> HTTPS
- TCP port 443
-  This encrypted communication historically used SSL, or Secure Sockets Layer, although newer web servers will use a newer version of SSL called TLS, or Transport Layer Security.

> RDP
- TCP port 3389
-  The Windows operating system uses Remote Desktop Protocol, or RDP, to provide that shared desktop view.

> Ping
- Uses ICMP/ no ports
- A ping (Packet Internet or Inter-Network Groper) is a basic Internet program that allows a user to test and verify if a particular destination IP address exists and can accept requests in computer network administration




