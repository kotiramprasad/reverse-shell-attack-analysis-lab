# reverse-shell-attack-analysis-lab
This lab demonstrates a controlled simulation of a reverse TCP attack using Metasploit Framework within a virtual lab environment.  The objective was to understand how reverse shell attacks work and how SOC teams detect and respond to them.
🎯 Objective

Understand reverse TCP attack workflow

Analyze attacker methodology

Observe system behavior during compromise

Study detection indicators from a Blue Team perspective

🔍 Reverse TCP Attack Concept (High-Level)

In a reverse TCP attack:

The attacker identifies a vulnerable service.

A malicious payload is generated.

The payload is executed on the target system.

Instead of the attacker connecting to the victim,
the victim system initiates a connection back to the attacker.

A remote session is established.

This technique is commonly used to bypass firewall restrictions.

🛠 Lab Environment

Kali Linux (Attacker Machine)

Windows 10 VM (Target)

Isolated Virtual Network

Metasploit Framework

📊 Observed Attacker Capabilities (After Compromise)

Once access was established, the attacker was able to:

View system information

Enumerate network configuration

Capture screenshots

Monitor keystrokes

Maintain remote access

🚨 Security Risks Identified

A successful reverse shell can lead to:

Full system compromise

Credential harvesting

Data exfiltration

Lateral movement

Privilege escalation

🛡 SOC Detection & Defense Insights

During this lab, I studied how SOC teams detect such attacks:

✔ Unusual outbound connections
✔ Suspicious process execution
✔ Antivirus alerts
✔ Windows Event Logs (Process Creation – Event ID 4688)
✔ Firewall logs showing outbound connection to unknown IP

🔐 Mitigation Techniques

Disable unnecessary services

Regular vulnerability patching

Endpoint Detection & Response (EDR)

Application whitelisting

Network traffic monitoring

Least privilege access model

📌 Key Learning Outcome

This lab helped me understand that reverse shell attacks rely heavily on:

User execution of malicious files

Outbound network communication

Lack of endpoint monitoring

As a future SOC Analyst, understanding both attacker techniques and defensive detection strategies is essential.

⚠ Disclaimer

This simulation was conducted strictly in a controlled virtual lab environment for educational purposes only.
