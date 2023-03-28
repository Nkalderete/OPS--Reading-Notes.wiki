## What is Active Directory?


What exactly is “Active Directory” and are the key services it provides?

> - Microsoft’s directory and identity management service for Windows domain networks.

What are the differences between a domain, forest, and tree in Active Directory?

> - A domain is a collection of objects (e.g. users, devices) that share the same Active Directory database. A domain is identified by a DNS name like company.com.

> - A tree is a collection of one or more domains with a contiguous namespace (they have a common DNS root name like marketing.company.com, engineering.company.com, and sales.company.com).

> - A forest is a collection of one or more trees that share a common schema, global catalog, and directory configuration—but aren’t part of a contiguous namespace. The forest typically serves as the security boundary for an enterprise network.

How can objects (e.g. users, devices) within a domain be grouped?

> - Objects within a domain can be grouped into organizational units (OUs) to simplify administration and policy management. Administrators can create arbitrary organizational units to mirror functional, geographical, or business structures, and then apply group policies to OUs to simplify administration.

Explain the benefits of Active Directory, as you would to a family member.

> - Active Directory is a technology used by organizations to manage and organize their digital resources, such as computers, users, and files. They have; simplified login, centralized management, enhanced security, improved collaboration and can save money in the long run.