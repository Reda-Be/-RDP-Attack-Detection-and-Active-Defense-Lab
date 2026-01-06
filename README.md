<h1>🛡️ RDP Attack, Detection, and Active Defense Lab</h1> <h3>(Wazuh & Windows Server 2022)</h3>

This project demonstrates a full security cycle: simulating an RDP brute force attack, detecting the threat with Wazuh, and implementing an automated response to ban the attacker.

<h2>🪟 Phase 1: Windows Target Preparation</h2>

🖥️ Windows PowerShell To set up the brute force baseline, I verified the audit policy to ensure that logon failures are correctly recorded on the Windows 2022 VM:

auditpol /get /subcategory:"Logon"

Output: System audit policy Category/Subcategory Setting Logon/Logoff Logon Success and Failure

<img width="681" height="87" alt="vérifie eches" src="https://github.com/user-attachments/assets/76c4f874-1388-44f2-a983-911a7f59a586" />

🖥️ Windows PowerShell Verification of the Wazuh agent configuration:

Select-String -Path "C:\Program Files (x86)\ossec-agent\ossec.conf" -Pattern "Security" -Context 2,2

🖥️ Windows PowerShell Creation of a test user with RDP access rights:

New-LocalUser -Name "testeur" -Password (Read-Host -AsSecureString) -FullName "Test User" -Description "Account for brute force testing" Add-LocalGroupMember -Group "Remote Desktop Users" -Member "testeur"

📸 <img width="887" height="269" alt="user rdp creation vr" src="https://github.com/user-attachments/assets/4d482fdf-2a92-40c0-b5a7-7a625310d46f" />


<h2>🐉 Phase 2: Attack Simulation</h2>

💀 Kali Linux Terminal Creation of a wordlist with 50 fake passwords for the attack:

cd ~/Desktop && for i in {1..50}; do echo "password$i" >> pass.txt; done

💀 Kali Linux Terminal Launching the brute force attack using Hydra:

hydra -l testeur -P ~/Desktop/pass.txt -t 4 rdp://192.168.100.50


<img width="700" height="418" alt="commande brute hydra" src="https://github.com/user-attachments/assets/e06be859-31f9-42af-8561-347f8eee9d51" />


📊 Detection Analysis I check the logs on Wazuh: here is the result showing the individual alerts (Rule 60122) and the "Multiple Windows logon failures" alert (60204), which is triggered after the individual alert was fired 7 times within a 360 seconds (timeframe).

📸 <img width="1911" height="271" alt="multi vrais 1" src="https://github.com/user-attachments/assets/a4063c4f-f760-408c-8e4a-bd8a1b1eb6ec" />


<h2>⚙️ Phase 3: Active Response Configuration</h2>

💀 Kali Linux (Wazuh Manager) I decided to configure Wazuh to automatically block an attacker's IP via the Windows Firewall as soon as the Level 10 alert "Multiple Windows Logon Failures" is triggered.

First, I checked the global command list to see the available options:

sudo grep -A 40 "<command>" /var/ossec/etc/ossec.conf

The output showed two usable commands for Windows: win_route-null and netsh.

Why choose netsh over win_route-null?

I chose netsh because it creates a persistent rule in the Windows Firewall. Unlike win_route-null, which only modifies the routing table, netsh is easier for administrators to manage via the Windows GUI and the block remains active even after a system reboot.

📸 <img width="411" height="196" alt="route and ntsh" src="https://github.com/user-attachments/assets/5294c163-aab5-4865-9de0-292a599c423e" />


Then, I edited the configuration file:

sudo nano /var/ossec/etc/ossec.conf

I added the following block:

📸<img width="382" height="139" alt="rules mis" src="https://github.com/user-attachments/assets/c0e21188-f990-467a-b90c-51b21b3eb912" />


Technical Breakdown:

command netsh: The "What". It tells the manager to use the netsh executable. In Wazuh, this triggers a script that runs Windows Firewall commands to block an IP.

location defined-agent: The "Where" (type). This specifies that the action should not be done on the manager, but on a specific agent.

agent_id 004: The "Target". The block command will only be sent to the agent with ID 004 (the Windows Server).

rules_id 60204: The "Trigger". This tells Wazuh: "Do not act on a single password failure (Rule 60122), but act ONLY if you detect the Level 10 alert (Multiple Failures)." This prevents blocking legitimate users who make a single mistake.

timeout 0: The "Duration". 0 means the block is permanent. The Windows Firewall rule will remain active until an administrator manually deletes it.


<h2>🚫 Phase 4: Verification of Automated Defense</h2>

After that, I launched a brute force attack with:

hydra -l testeur -P ~/Desktop/pass.txt rdp://192.168.100.50 -t 1 -V

📸 <img width="689" height="443" alt="hydra bloque " src="https://github.com/user-attachments/assets/7c2c0110-77bd-4239-b7c0-844f411419ef" />


Hydra had to stop because it could no longer communicate with the server. Why? Because between attempt 1 and attempt 3, Wazuh Active Response detected the attack and ordered the Windows Firewall to block the attacker's IP. The firewall then began to DROP all packets coming from the attack machine.

Proof of the block is shown by filtering the logs for the attacker's IP, confirming that the Wazuh agent detected the 8 connection failures (including previous attempts) and sent the info to the manager on the Kali machine, which triggered the "Multiple Windows logon failures" rule.

📸 <img width="970" height="885" alt="data log multi 1" src="https://github.com/user-attachments/assets/fd9d7264-02ba-4595-9442-e04c4b42ef7d" />

📸 <img width="964" height="852" alt="data log multo 2" src="https://github.com/user-attachments/assets/a3861f5e-cfc3-4b4c-869b-11fdc2fb65a9" />


The manager then responded to the agent: execute the active response script with the "add" option for the attacker's IP 192.168.10.35. The Windows agent then launched the command in the background via netsh.exe:

(netsh advfirewall firewall add rule name="Wazuh Active Response" dir=in action=block remoteip=192.168.100.35)

Result: The Windows Firewall instantly blocks every packet coming from the Kali machine.
📸 <img width="899" height="281" alt="preuve ban powershell" src="https://github.com/user-attachments/assets/eb26b46c-8543-4f77-819b-8ddb09ba7393" />





Alert and results on the Wazuh dashboard
📸 <img width="1518" height="152" alt="wazu complet rule 657" src="https://github.com/user-attachments/assets/5e9db294-4545-43d9-85f7-82a019b0d1d1" />


📸 <img width="1088" height="852" alt="preuve ban  1" src="https://github.com/user-attachments/assets/911da82f-4071-42d3-a4bb-e614be721cd6" />

📸 <img width="1541" height="850" alt="preuve ban 2" src="https://github.com/user-attachments/assets/7ce63c7e-c227-4029-9621-8c253c7856cf" />



🎯 Conclusion & Expertise

This lab demonstrates the implementation of a complete security lifecycle: Protection, Detection, and Response.

By coupling Wazuh with Active Response, a standard monitoring tool is transformed into a powerful Intrusion Prevention System (IPS). Automating the response via netsh drastically reduces the window of exposure for the Windows server: the attacker is banned in seconds, long before they can test even a fraction of their wordlist.

⚔️ Attack Simulation Mastery (Red Team Validation)

This project highlights my ability to adopt an attacker's mindset to validate defensive robustness:

  Attack Surface Reconnaissance: Deep understanding of RDP vulnerabilities and Windows audit policies.

  Wordlist Engineering: Creating targeted payloads to simulate realistic brute force scenarios.

  Hydra Proficiency: Advanced tool usage with specific flags (-t 1, -V) to test the accuracy of detection thresholds.

  Offensive Log Analysis: Critical observation of attack signatures in logs to optimize detection rules.

🛡️ Key Technical Takeaways:

   Event Correlation: Successfully distinguishing a single typo from a brute force attack using timeframes.

   Automation: The speed of an automated response far exceeds any possible human intervention.

   Persistence: Using native firewall rules ensures the security policy remains active even after a system reboot.
