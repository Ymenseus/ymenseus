# Aymen Boutchicha

# Contact me : [LinkedIn](https://www.linkedin.com/in/boutchichaaymen/)

**[CompTIA Security+ certified](https://cp.certmetrics.com/comptia/en/public/verify/credential/d0fc8e8624ba443490f1216bb1fac99a) · Seeking an entry-level SOC analyst role**

I investigate Windows activity in a home lab. I use Wazuh and Sysmon to trace alerts back to the processes that triggered them, then document what the evidence supports and what still needs checking.

## Featured investigation — Who ran `net user`?

I kept seeing alerts for a command that lists local Windows accounts. To understand what triggered them, I ran the same command from PowerShell and compared the two process chains.

| Observation | Process chain | Account |
| --- | --- | --- |
| Recurring activity | `wazuh-agent.exe` → `net.exe` → `net1.exe` | SYSTEM |
| My manual test | `explorer.exe` → `powershell.exe` → `net.exe` → `net1.exe` | My Windows user |

I matched Sysmon process GUIDs to parent GUIDs to reconstruct the manual test. For the recurring activity, I traced the command to the Wazuh agent. The records left one question open — which specific assessment check requested the account list?

I wrote two rules to suppress alerts for the observed inventory pattern. Four matching events remained in the archive with no corresponding alerts. My manual test still produced two alerts.

## SOC lab portfolio

| Project | What I investigated |
| --- | --- |
| [01 · Wazuh deployment and endpoint monitoring](https://github.com/Ymenseus/soc-lab-01-wazuh-siem) | Did the PowerShell script text reach the server? I matched Windows Event 4104 records to the Wazuh archive and verified the script contents. |
| [02 · Windows detection engineering](https://github.com/Ymenseus/soc-lab-02-detection-engineering) | Which events triggered my rules? I reviewed failed logons, Startup folder writes, DNS queries, process access and PowerShell activity. |
| [03 · Incident investigation and alert tuning](https://github.com/Ymenseus/soc-lab-03-incident-investigation) | I compared automated and interactive account discovery in the case above and documented the limits of each suppression rule. |

## Lab setup

I run two VirtualBox VMs on a Windows 11 laptop with 16 GB of RAM. A Windows 10 endpoint forwards Security, Sysmon and PowerShell events to Wazuh on Ubuntu Server. I use PowerShell to inspect endpoint records and `jq` to compare them with archived events and alerts.

## Technical skills

| Area | Tools and practical experience |
|---|---|
| SIEM | Wazuh, alert investigation, event correlation |
| Endpoint monitoring | Sysmon, Windows Event Logs, PowerShell logging |
| Detection engineering | Custom XML rules, PCRE2, alert tuning |
| Threat hunting | Process tree analysis, event correlation, MITRE ATT&CK |
| Operating systems | Windows, Ubuntu Server |
| Scripting and data analysis | PowerShell, Bash, jq, JSON |
| Version control | Git, GitHub, GitHub Desktop |
| Virtualization | VirtualBox, NAT and host-only networking |


**Currently learning** Git and GitHub for versioning detection rules and investigation notes.
