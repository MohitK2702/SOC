
## Week 1 – Windows basics and structure

Focus: Understand how Windows is organized and how to move around it confidently.scribd+1

- Topics
    
    - Windows architecture at a high level: user mode vs kernel mode, basic OS components, important system processes (`System`, `svchost.exe`, `csrss.exe`, etc.).linkedin+1
        
    - File system and directories: `C:\Windows`, `C:\Users`, Program Files, System32; difference between system folders and user folders.linkedin+1
        
- Practice (each day)
    
    - Use your own Windows machine or a VM to explore directories and Task Manager; try sorting processes by CPU, memory, and name.linkedin+1
        
    - Create, rename, move, and delete folders/files; observe file paths and extensions using File Explorer.pbdd+1
        
- Recommended resources
    
    - “Windows Fundamentals” lesson list on LetsDefend (introduction, filesystem, directory structure).[letsdefend](https://app.letsdefend.io/training/lessons/windows-fundamentals)
        
    - Any beginner Windows OS overview (e.g., Microsoft Learn: Windows Fundamentals, Windows basics videos).[youtube](https://www.youtube.com/watch?v=szQhcE2qXJ8)[scribd](https://www.scribd.com/document/974687231/Windows-OS-Learning-Roadmap)
        

## Week 2 – Command line, users, and processes

Focus: Get comfortable with Command Prompt/PowerShell and understand users/groups and processes.scribd+2

- Topics
    
    - Command line basics: CMD vs PowerShell, running commands as admin.medium+1
        
    - Users and groups: local accounts, administrators vs standard users, group membership basics.linkedin+1
        
    - Process and service management: viewing processes, stopping them, understanding services.scribd+1
        
- Practice
    
    - Run core commands: `ipconfig`, `netstat`, `tasklist`, `taskkill`, `whoami`, `net user`, `systeminfo`, `wmic`, `dir`, `type`.medium+1
        
    - Create a new local user, add/remove it from groups, then view it via GUI and `net user` from the command line.[youtube](https://www.youtube.com/watch?v=szQhcE2qXJ8)[linkedin](https://www.linkedin.com/posts/amranhossainhridoy_socanalyst-windowssecurity-blueteam-activity-7416187587838574592-0jJ-)
        
    - Watch what happens in Task Manager when you open/close applications and services.linkedin+1
        
- Recommended resources
    
    - “Windows OS Fundamentals for SOC Analysts” notes (commands + basic logs).[scribd](https://www.scribd.com/document/871201855/Windows-OS-Fundamentals)
        
    - Articles listing “Windows commands for cyber professionals” for extra practice ideas.[medium](https://medium.com/@danyallsaleem2906/windows-commands-for-cyber-professionals-36b88ab3b5ff)
        

## Week 3 – Event logs, key directories, and security

Focus: Learn where Windows keeps evidence (logs and key paths) and how attacks/persistence show up there.manageengine+3

- Topics
    
    - Event logs: Application, Security, System; basic use of Event Viewer and filtering.linkedin+1
        
    - Important Security event IDs for SOC: 4624/4625 (logons), 4672 (special privileges), 4688 (process creation), plus PowerShell/Sysmon events if you install Sysmon.manageengine+1
        
    - Key directories for forensics and threat hunting:
        
        - Credentials/registry hives: `C:\Windows\System32\config\SAM`, `SECURITY`, `SYSTEM`, `SOFTWARE`.[linkedin](https://www.linkedin.com/posts/revati-doke-44200016b_cybersecurity-socanalyst-threathunting-activity-7370381639715131392-wqFG)
            
        - Event log storage: `C:\Windows\System32\winevt`.linkedin+1
            
        - Execution history: `C:\Windows\Prefetch`, `C:\Windows\AppCompat\Programs\Amcache.hve`.[linkedin](https://www.linkedin.com/posts/revati-doke-44200016b_cybersecurity-socanalyst-threathunting-activity-7370381639715131392-wqFG)
            
        - Startup/persistence paths in user and global startup folders.geeksforgeeks+1
            
- Practice
    
    - Trigger some events (log on/log off, fail login, run new programs) and find them in Event Viewer by event ID and source.linkedin+1
        
    - Browse the directories above and note what files live there (without deleting or modifying anything).linkedin+1
        
    - Write a small “incident note” for one simulated case (e.g., several failed logins) with time, user, and your interpretation.linkedin+1
        
- Recommended resources
    
    - Windows security/event ID cheat sheets (e.g., “10 critical Windows Event IDs” style guides).manageengine+1
        
    - LinkedIn posts on “Windows & Linux Fundamentals Every SOC Analyst Must Know” and “SOC Analyst Cheat Sheet: Essential Windows Directories”.linkedin+1
        

## Week 4 – Active Directory basics and attacker view

Focus: Move from standalone Windows knowledge to enterprise AD + how attackers and defenders use it.owasp+2

- Topics
    
    - Active Directory fundamentals: domains, domain controllers, OUs, users/groups, Group Policy, Kerberos vs NTLM.fortinet+1
        
    - Common attack ideas (high‑level only for now): pass‑the‑hash/ticket, Kerberoasting, DCSync, Golden/Silver Tickets, persistence via GPO or service accounts.owasp+1
        
    - How these attacks appear from a defender’s perspective: unusual authentication patterns, new admin users, suspicious service ticket usage, and replication behavior.linkedin+1
        
- Practice
    
    - Read student‑friendly AD notes or blogs that walk you through an AD lab, even if you don’t build the full lab yet.medium+1
        
    - Draw a simple diagram of a domain: DC + a few user machines, users/groups, and trust relationships; then mark where you’d place logs and SIEM agents.scribd+1
        
    - Map at least 3 AD‑related attack techniques to MITRE ATT&CK and write one or two sentences on how you’d try to detect each using Windows logs.owasp+1
        
- Recommended resources
    
    - “Active Directory Basics | Cybersecurity Student Hub” for beginner notes. [akira-8.github](https://akira-8.github.io/cybersecurity-student-hub/notes/active-directory-basics/)
        
    - “Offensive Active Directory 101” slide decks to understand how attackers think about AD.[owasp](https://owasp.org/www-chapter-frankfurt/assets/slides/41_OWASP_Frankfurt_Stammtisch.pdf)
        

## How to use this plan week‑to‑week

Assuming you study around **10–12 hours per week**, you could split it like this:linkedin+1

- Weekdays (Mon–Fri):
    
    - 60–90 minutes per day: one concept (e.g., Windows services) + 15–30 minutes hands‑on (running commands or exploring logs).[letsdefend](https://app.letsdefend.io/training/lessons/windows-fundamentals)[youtube](https://www.youtube.com/watch?v=szQhcE2qXJ8)
        
- Weekends (Sat–Sun):
    
    - 2–3 hour block: small “mini‑project”, like “generate and analyze 4625 failed‑login events” or “list all startup persistence locations and check them on your system”.