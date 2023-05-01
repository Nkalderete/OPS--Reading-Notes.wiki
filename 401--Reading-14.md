### Intrusion Detection and Prevention Systems (IDS/IPS)


List 2 differences between firewalls and an IDS?

- Firewalls are network security devices that monitor and control incoming and outgoing network traffic based on predetermined security rules, while Intrusion Detection Systems (IDS) monitor network traffic for signs of potential malicious activity or security policy violations.
- The main difference between firewalls and IDS is that firewalls are proactive in preventing unauthorized access, while IDS are reactive and detect threats that have already made it past the firewall.
- Another difference is that firewalls typically operate at the network layer (Layer 3) or transport layer (Layer 4) of the OSI model, while IDS operate at the application layer (Layer 7) to analyze the actual content of network packets.


Under what circumstances would you choose a network-based IDS over a host-based IDS?

- A network-based intrusion detection system (NIDS) is suitable for monitoring a large number of hosts and network segments simultaneously, making it ideal for organizations with extensive networks.
- A host-based intrusion detection system (HIDS) is a more granular approach, allowing for in-depth inspection of individual hosts and their activities, making it more suitable for organizations with fewer systems to monitor or those that require higher levels of security.
- In general, an organization may choose a NIDS for detecting network-level attacks such as DoS, DDoS, and port scans, while a HIDS may be used for detecting file tampering, privilege escalation, or other system-level attacks on individual hosts.


Name 3 major drawbacks of a NIDS?

- False positives: A NIDS can generate false alarms or alerts, indicating that an intrusion has occurred when it hasn't. This can be caused by various factors, such as misconfigured rules, outdated signatures, or network traffic that resembles malicious activity but is actually benign. False positives can lead to wasted resources, distraction from real threats, and decreased trust in the NIDS.
- Network latency: A NIDS needs to analyze network traffic in real-time to detect intrusions. This can introduce some degree of network latency or delay, especially if the NIDS is processing large volumes of data or running on a busy network. High latency can impact network performance, cause delays in legitimate traffic, and reduce the effectiveness of the NIDS.
- Cost and complexity: Deploying and maintaining a NIDS can be costly and complex. It requires specialized hardware and software, skilled personnel to configure and manage it, and ongoing updates to keep up with new threats and vulnerabilities. For smaller organizations or those with limited resources, a NIDS may not be a practical or feasible solution.

