## Network Address Translation


What is the main purpose for implementing NAT on a network?

> -   NAT is to allow multiple devices to access the Internet through a single public address.


At what layer of the OSI model does NAT happen?

> -  NAT works at layer 3 because it is modifying the IP header.


What happens to packets when NAT runs out of addresses in the pool of available IPs?

> - When Network Address Translation (NAT) runs out of available IP addresses in its pool, it will no longer be able to assign unique IP addresses to new devices attempting to connect to the network.


What disadvantage does using NAT pose for routers?

> - Translation results in switching path delays. 
 
> - Certain applications will not function while NAT is enabled. 
 
> - Complicates tunneling protocols such as IPsec. 
 
> - Also, the router being a network layer device, should not tamper with port numbers(transport layer) but it has to do so because of NAT. 
 

