### Persistence



What is one of the major advantages of PowerShell Empire?

- PowerShell Integration: PowerShell is a powerful and versatile scripting language built into Windows, which gives Empire an advantage in environments where PowerShell is available. Empire utilizes PowerShell to execute various actions, such as reconnaissance, lateral movement, privilege escalation, and data exfiltration, making it highly effective in compromising Windows-based systems.


What are some of the APT groups that have been known to use PS Empire and into which step of the Cyber Kill Chain does the use of PS Empire fall?

- APT29 (Cozy Bear): A Russian-sponsored group believed to be associated with various cyber espionage activities.

- APT32 (OceanLotus): A Vietnamese APT group known for targeting organizations in Southeast Asia, particularly those aligned with political interests.

- APT34 (OilRig): An Iranian APT group that has targeted numerous organizations, mainly in the Middle East, with a focus on espionage and information theft.

- APT41: A Chinese-based APT group known for both espionage and financially motivated activities, targeting a wide range of industries.

-  PowerShell Empire is commonly used in the Exploitation phase, where the attacker leverages vulnerabilities or social engineering techniques to gain unauthorized access to a system or network.

What are the four main components needed to pull off an attack using PS Empire?

- Modules: PS Empire utilizes modules to execute specific actions on the compromised system. These modules can perform various tasks such as reconnaissance, lateral movement, privilege escalation, data exfiltration, and more. Each module is designed to carry out a specific function within the framework.

- Agents: Agents, also known as stagers, are the payloads or pieces of code that are delivered to the target system and establish communication with the PS Empire framework. They are responsible for maintaining the connection between the compromised system and the attacker's system. Agents can be designed to evade detection and often use encryption and obfuscation techniques to remain undetected by security tools.

- Listeners: Listeners are components within PS Empire that listen for incoming connections from the agents deployed on compromised systems. When an agent successfully establishes a connection, it communicates with the listener, allowing the attacker to control and issue commands to the compromised system. Listeners are essential for maintaining control and interacting with compromised systems.

- Profiles: Profiles define the settings and configuration parameters for a specific attack scenario or target environment. They can include various options related to the agent, listener, transport, encryption, and other aspects of the attack. Profiles allow the attacker to tailor the attack to the specific target, taking into account factors such as the target operating system, network architecture, and security defenses in place.
