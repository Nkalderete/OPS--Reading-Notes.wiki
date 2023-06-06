### XSS with w3af, DVWA


Explain how a cross-site scripting attack works in non-technical terms.

- A cross-site scripting (XSS) attack is like a sneaky way for hackers to place harmful code on a website. They find a vulnerability in the website's code that allows them to inject their own malicious code. When unsuspecting users visit the compromised website, the hacker's code gets executed on their browsers, potentially stealing their sensitive information or manipulating the website's content.


What are the three types of XSS attacks?

- Stored XSS (Persistent XSS): In this attack, a harmful script is permanently saved on the target server and served to users when they visit a particular web page. This can cause significant damage as it affects multiple users who access the infected page.

- Reflected XSS (Non-Persistent XSS): Reflected XSS attacks occur when a malicious script is included in a URL or input field and immediately reflected back to the user in the server's response. The attacker typically creates a malicious link or sends a phishing email with the harmful script. When the victim clicks the link or interacts with the input field, the script is executed in their browser, enabling the attacker to steal sensitive information or perform other malicious actions.

- DOM-based XSS: DOM-based XSS attacks exploit vulnerabilities in a web page's Document Object Model (DOM). Unlike stored or reflected XSS attacks, DOM-based XSS doesn't involve the server-side processing of user input. Instead, the attack manipulates the client-side scripts and how the browser interprets them. By modifying the DOM, attackers can execute harmful scripts that impact the structure, content, or behavior of the web page.


If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?

- If an attacker successfully exploits a Cross-Site Scripting (XSS) vulnerability, they can inject and execute malicious code in the victim's web browser. This could enable them to steal sensitive user information, hijack user sessions, deface websites, or perform other unauthorized actions on behalf of the user.

