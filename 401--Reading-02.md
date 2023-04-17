## Cloud Security Principles and Frameworks


Explain the levels of abstraction in AWS to someone without a technical background.


    - Imagine you're building a house, and you need to start from scratch by digging a foundation, building the walls, and putting on the roof. But what if there was a company that could take care of all of that for you, so you could just move in and start living there? That's what AWS does for building software applications.
    - Infrastructure layer: This is like the foundation and walls of a house. It's the basic level of computing resources, such as virtual servers, storage, and networking, that you need to run your application.
    - Platform layer: This is like the plumbing and electrical systems in a house. It's the level of services that provide specific functionality for your application, such as a database, messaging system, or machine learning tools.
    - Application layer: This is like the furniture and decorations in a house. It's the level of your actual application code that runs on top of the platform layer.



What are the control plane and data plane responsible for in container abstraction?


    - A containers control plane that is responsible for exposing the API and interfaces to define, deploy, and lifecycle containers. This is also sometimes referred to as the container orchestration layer.
    - A containers data plane that is responsible for providing capacity (as in CPU/Memory/Network/Storage) so that those containers can actually run and connect to a network. From a practical perspective this is typically a Linux host or less often a Windows host where the containers get started and wired to the network.



Where does AWS Lambda fall in the layers of abstraction and what makes it so special?



    - AWS Lambda is a service that falls within the application layer of abstraction in AWS. It is a compute service that allows you to run your code without having to provision, manage, or scale any servers.

    - AWS Lambda is unique because: Serverless architecture, Pay-as-you-go pricing, Supports multiple programming languages and integrates with other AWS services.


