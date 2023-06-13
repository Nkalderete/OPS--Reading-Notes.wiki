### Pass the Hash with Mimikatz



Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.

- Pass-the-hash (PtP), Pass-the-Ticket (PtT), Over-Pass-the-Hash (OPTH), Pass-the-Cache (PtC), Kerberoast Golden Tickets, Kerberoast Silver Tickets

- Pass-the-Hash (PtH): In this technique, Mimikatz extracts the hashed password values from memory or LSASS. These hashed passwords are then used in place of actual plaintext passwords for authentication. The attacker captures the hashed password value, which is the result of a one-way mathematical function applied to the original password. Since the hash is stored in memory, Mimikatz can retrieve it and use it to authenticate to other systems without needing the actual password.

- Pass-the-Ticket (PtT): In this technique, Mimikatz extracts Kerberos tickets from memory or LSASS. Kerberos tickets are used in Windows for authentication after the initial logon. These tickets contain encrypted information about the user's identity and are issued by a domain controller. By extracting the Kerberos tickets, Mimikatz can reuse them to impersonate the legitimate user without needing their password. This allows the attacker to move laterally within the network and gain unauthorized access to other resources.


What are four ways we can defend against Mimikatz attacks. Explain how two of the mitigations can stop Mimikatz.

Change: Admin privileges, Caching policy, Turn off debugging privileges, Increse local security authority.

- Turn off debug privileges. Windows’ default settings allows local admins to debug the system, which Mimikatz can exploit. Turning off debugging privileges on machines is a best practice to safeguard your system.  

- Configure additional local security authority (LSA) protection. Upgrading to Windows 10 can help mitigate the types of authentication attacks that Mimikatz enables. However, when this isn’t possible, Microsoft has additional LSA configuration items that help reduce the attack surface area. 
