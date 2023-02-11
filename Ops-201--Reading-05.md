## Command Line Tools


- SMB works through a client-server approach, where a client makes specific requests and the server responds accordingly. This is known as a response-request protocol. This protocol facilitates file shares between networked computers.


- There are various SMB protocol versions to meet the needs of evolvng networks; 
    SMB 1.0(1984), Samba (1992), CIFS (1996), NQ (1998), NETSMB (2004), SMB 2.0(2006) SMB 2.1(2010) SMB 3.0(2012) SMB 3.1.1(2015)

- SMB is a network file sharing protocol that requires an open port on a computer or server to communicate with other systems. SMB ports are generally port numbers 139 and  445.

- Port 139 is used by SMB dialects that communicate over NetBIOS. It operates as an application layer network protocol for device communication in Windows operating systems over a network. For example, printers and serials ports communicate via Port 139.

- Port 445 is used by newer versions of SMB (after Windows 2000) on top of a TCP stack, allowing SMB to communicate over the Internet. This also means you can use IP addresses in order to use SMB like file sharing.

- While port 139 and 445 aren't inherently dangerous, there are known issues with exposing these ports to the Internet. You can check if a port is open by using the netstat command.

-

