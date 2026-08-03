
## 1. Process Overview

| Item                         | Value                                      |
| ---------------------------- | ------------------------------------------ |
| **Process Name**             | `smss.exe`                                 |
| **Full Name**                | Session Manager Subsystem                  |
| **Category**                 | Windows Core Process                       |
| **Created By**               | System (Kernel)                            |
| **Expected Parent**          | **System (PID 4)**                         |
| **Expected Child Processes** | `csrss.exe`, `wininit.exe`, `winlogon.exe` |
| **Default Path**             | `C:\Windows\System32\smss.exe`             |
| **Runs As**                  | SYSTEM                                     |
| **Startup Phase**            | Windows Boot                               |
| **Critical Process**         | Yes                                        |

---

# 2. What is `smss.exe`?

`smss.exe` is the **first user-mode process** started by Windows after the kernel initializes.

Think of it as the **manager of Windows startup**.

Without it, Windows cannot continue booting into the graphical interface or logon screen.

---

# 3. Why does Windows need it?

Its responsibilities include:

- Creating user sessions
- Initializing environment variables
- Starting the Windows subsystem
- Starting the Client/Server Runtime (`csrss.exe`)
- Starting Windows Initialization (`wininit.exe`)
- Starting the Logon Process (`winlogon.exe`)
- Preparing paging files
- Completing the transition from kernel mode to user mode

---

# 4. Windows Boot Sequence

```
Power On
      │
      ▼
BIOS / UEFI
      │
      ▼
Windows Boot Manager
      │
      ▼
Windows Loader (winload.exe)
      │
      ▼
Kernel (ntoskrnl.exe)
      │
      ▼
System (PID 4)
      │
      ▼
smss.exe
      │
      ├──────────────► csrss.exe
      │
      ├──────────────► wininit.exe
      │                     │
      │                     ├──► services.exe
      │                     ├──► lsass.exe
      │                     └──► lsm.exe
      │
      └──────────────► winlogon.exe
```

📌 **Memorize this diagram.** It appears repeatedly in Windows internals, EDR timelines, and SOC investigations.

---

# 5. Why is it called "Session Manager"?

A **Windows Session** is an environment where users and system processes run.

Examples:

- Console logon
- Remote Desktop (RDP)
- Terminal Services

`smss.exe` creates and manages these sessions.

---

# 6. Who Creates `smss.exe`?

Only the **System process (PID 4)**.

Expected parent:

```
System (PID 4)
        ↓
    smss.exe
```

If another process appears as its parent, investigate the telemetry because that is not expected.

---

# 7. Expected Child Processes

Normally:

|Child|Purpose|
|---|---|
|`csrss.exe`|Windows subsystem|
|`wininit.exe`|Starts core Windows services|
|`winlogon.exe`|Handles user logon|

Normally you should **not** see:

- `powershell.exe`
- `cmd.exe`
- `notepad.exe`
- Browsers
- Office applications

If you do, investigate immediately.

---

# 8. Default Path

```
C:\Windows\System32\smss.exe
```

Any other location deserves investigation.

Examples:

❌

```
C:\Users\Public\smss.exe
```

❌

```
C:\Temp\smss.exe
```

---

# 9. User Context

Runs as:

```
SYSTEM
```

---

# 10. Command Line

Normally very simple.

Typical command line:

```
smss.exe
```

Unexpected parameters are uncommon and should be reviewed.

---

# 11. Expected Behavior

Normal activities include:

- Creating Session 0
- Creating user sessions
- Launching core Windows processes
- Initializing environment variables
- Configuring paging files

It **does not** normally:

- Browse the Internet
- Launch Office
- Execute PowerShell
- Run user applications

---

# 12. Network Activity

Expected:

**None**

If an EDR shows outbound network connections directly from `smss.exe`, treat it as highly suspicious until proven otherwise.

---

# 13. Related Windows Event IDs

|Event ID|Meaning|
|---|---|
|4688|Process creation|
|4689|Process termination|
|6005|Event Log service started|
|6008|Unexpected shutdown|
|12|OS startup|

---

# 14. Relevant Sysmon Events

|Event ID|Purpose|
|---|---|
|1|Process creation|
|5|Process terminated|
|7|Image loaded|
|11|File creation|
|12–14|Registry changes|

---

# 15. Defender XDR Investigation

Useful tables include:

|Table|Why|
|---|---|
|`DeviceProcessEvents`|Verify process creation, parent, and children|
|`DeviceEvents`|Endpoint timeline|
|`DeviceImageLoadEvents`|DLL loading|
|`DeviceRegistryEvents`|Registry changes around startup|
|`DeviceFileEvents`|Unexpected file activity|

---

# 16. Common SOC Alerts

You might see alerts such as:

- Critical process terminated
- Process masquerading
- Wrong executable path
- Unsigned executable
- Unexpected child process
- Boot process anomaly

---

# 17. Common Attacker Abuse (Defensive Perspective)

The genuine `smss.exe` is **rarely abused directly** because it starts very early and is a protected system component.

However, defenders should watch for:

- **Masquerading:** Malware named `smss.exe` placed in user-writable folders.
- **Process tree anomalies:** `smss.exe` appearing with an unexpected parent or spawning unusual child processes.
- **Boot-chain tampering:** Activity that interferes with normal startup, sometimes associated with bootkits or rootkits.

The focus is on detecting deviations from normal behavior, not on expecting the real `smss.exe` to execute malicious actions.

---

# 18. Blue-Team Investigation Checklist

When investigating `smss.exe`:

### Identity

- Is the name exactly `smss.exe`?
- Is it running from `C:\Windows\System32`?
- Is it digitally signed by Microsoft?

### Process Tree

- Is the parent **System (PID 4)**?
- Did it create only the expected child processes (`csrss.exe`, `wininit.exe`, `winlogon.exe`)?

### Behavior

- Any unexpected network connections?
- Any unusual command-line arguments?
- Any related EDR alerts for boot integrity or process tampering?

### Context

- Did the alert occur immediately after boot?
- Were Windows updates or driver changes installed recently?
- Are there signs of kernel or boot-chain compromise?

---

# 19. MITRE ATT&CK Mapping

`smss.exe` is most relevant when investigating:

|ATT&CK Tactic|Defensive Focus|
|---|---|
|Defense Evasion|Masquerading as `smss.exe`|
|Persistence|Boot-chain modifications|
|Privilege Escalation|Early boot or system startup abuse|

---

# 20. Common False Positives

Possible benign causes for alerts include:

- Windows feature updates
- EDR/antivirus startup hooks
- Virtual machine tools
- Driver installation during boot

Always correlate with recent maintenance or software deployment.

---

# 21. Real SOC Investigation Example

**Alert:** _"Process named `smss.exe` detected in AppData."_

**Investigation:**

1. Confirm the executable path.
2. Verify the digital signature.
3. Check the parent process.
4. Review whether it spawned any unexpected child processes.
5. Compare the file hash with threat intelligence.
6. Review nearby Defender XDR timeline events.
7. If confirmed malicious, isolate the endpoint and escalate.

---

# 22. SC-200 Exam Points

Remember these facts:

- `smss.exe` is the **first user-mode process**.
- It is created by **System (PID 4)**.
- It should run from **`C:\Windows\System32`**.
- It normally creates **`csrss.exe`**, **`wininit.exe`**, and **`winlogon.exe`**.
- It should **not** initiate user applications or network activity.

---

# 23. Interview Questions

1. Why is `smss.exe` considered the first user-mode process?
2. Which process creates `smss.exe`?
3. What child processes should `smss.exe` normally create?
4. Why is a network connection from `smss.exe` unusual?
5. What would make you suspect a fake `smss.exe`?