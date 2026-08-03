
## 1. Process Overview

|Item|Value|
|---|---|
|**Process Name**|`services.exe`|
|**Full Name**|Service Control Manager (SCM)|
|**Category**|Windows Core Process|
|**Created By**|`wininit.exe`|
|**Expected Parent**|`wininit.exe`|
|**Expected Child Processes**|`svchost.exe` and other Windows service executables|
|**Default Path**|`C:\Windows\System32\services.exe`|
|**Runs As**|SYSTEM|
|**Startup Phase**|Early Boot|
|**Critical Process**|Yes|

---

# 2. What is `services.exe`?

`services.exe` is the **Service Control Manager (SCM)**.

Its primary job is to **start, stop, monitor, and manage Windows services**.

Almost every Windows feature depends on services.

Examples:

- Windows Update
- Windows Defender
- Event Log
- DNS Client
- DHCP Client
- Print Spooler
- Time Service
- Remote Registry

Without `services.exe`, Windows would boot but many core functions would not operate.

---

# 3. Why does Windows need it?

It is responsible for:

- Reading the list of installed services from the registry
- Starting automatic services during boot
- Monitoring service status
- Restarting configured services after failures
- Stopping services during shutdown
- Responding to service control requests

Think of it as the **manager of all Windows services**.

---

# 4. Boot Sequence

```
System
   ↓
smss.exe
   ↓
wininit.exe
   ↓
services.exe
   ├── svchost.exe
   ├── MsMpEng.exe (Microsoft Defender)
   ├── spoolsv.exe
   ├── WmiPrvSE.exe (indirectly through WMI service)
   └── Other service executables
```

**Key point:** `services.exe` is responsible for starting **service processes**, not normal user applications.

---

# 5. Who Creates It?

Expected chain:

```
System
      ↓
smss.exe
      ↓
wininit.exe
      ↓
services.exe
```

Expected parent:

**`wininit.exe`**

If you see `explorer.exe`, `cmd.exe`, or another unexpected process as the parent, investigate.

---

# 6. Expected Child Processes

Common legitimate children include:

|Child Process|Purpose|
|---|---|
|`svchost.exe`|Hosts Windows services|
|`spoolsv.exe`|Print Spooler|
|`MsMpEng.exe`|Microsoft Defender Antivirus|
|Vendor service executables|SQL Server, backup software, EDR agents, etc.|

It's normal for `services.exe` to have many child processes because many applications install services.

---

# 7. Default Location

Expected:

```
C:\Windows\System32\services.exe
```

Suspicious examples:

```
C:\Users\Public\services.exe
```

```
C:\Temp\services.exe
```

```
Downloads\services.exe
```

Always verify the path and digital signature.

---

# 8. User Context

Runs as:

```
SYSTEM
```

---

# 9. Command Line

Normally:

```
services.exe
```

Unusual command-line arguments should be investigated.

---

# 10. Expected Behavior

Normal behavior includes:

- Starting Windows services
- Stopping services
- Restarting failed services (if configured)
- Communicating with service processes
- Remaining active throughout system uptime

It should **not** normally:

- Open Office documents
- Browse the internet
- Execute user scripts directly
- Launch interactive user applications

---

# 11. Network Activity

`services.exe` itself typically has **little or no direct network activity**.

However, the **services it starts** (for example, Windows Update or Defender) may communicate over the network.

If you see unexpected outbound connections directly attributed to `services.exe`, review them carefully in context.

---

# 12. Important Registry Location

One of the most important registry locations for SOC analysts is:

```
HKLM\SYSTEM\CurrentControlSet\Services
```

This key contains:

- Installed services
- Startup type
- Executable path
- Service account
- Dependencies

Many investigations begin here when a suspicious service is reported.

---

# 13. Related Windows Event IDs

|Event ID|Description|
|---|---|
|4688|Process creation|
|4697|Service installed (legacy auditing, if enabled)|
|7045|New service installed|
|7035|Service control request|
|7036|Service started or stopped|

**Event ID 7045** is one of the most important service-related events for defenders.

---

# 14. Relevant Sysmon Events

|Sysmon Event|Purpose|
|---|---|
|1|Process creation|
|6|Driver loaded|
|11|File creation|
|12–14|Registry modifications|
|13|Registry value changes (useful for service configuration changes)|

---

# 15. Defender XDR Investigation

Useful tables include:

|Table|Purpose|
|---|---|
|`DeviceProcessEvents`|Service process creation|
|`DeviceRegistryEvents`|Changes under `HKLM\SYSTEM\CurrentControlSet\Services`|
|`DeviceFileEvents`|New service executables|
|`DeviceEvents`|Endpoint timeline|
|`AlertEvidence`|Related alerts|

---

# 16. Common SOC Alerts

Typical alerts include:

- New Windows service created
- Service executable changed
- Unsigned service binary
- Service started from an unusual path
- Disabled security service
- Unexpected service account

---

# 17. Common Attacker Abuse (Defensive Perspective)

Attackers often target Windows services because they can provide **persistence** and, in many cases, run with **high privileges**.

Common patterns defenders investigate include:

### A. Malicious Service Installation

A new service points to an executable in a user-writable directory (for example, `C:\Users\Public` or `C:\Temp`) instead of a trusted installation path.

### B. Service Configuration Changes

An existing service's executable path or startup type is modified unexpectedly.

### C. Security Service Tampering

Attempts to stop or disable antivirus, EDR, or logging services.

### D. Masquerading

A malicious executable named `services.exe` located outside `C:\Windows\System32`.

---

# 18. Blue-Team Investigation Checklist

When you investigate a service-related alert:

### Verify the Process

- Is `services.exe` running from `C:\Windows\System32`?
- Is it digitally signed by Microsoft?
- Is the parent process `wininit.exe`?

### Review the Service

- What is the service name and display name?
- What executable does it launch?
- Where is that executable stored?
- Is the executable signed?
- Which account does the service run as?
- What is the startup type (Automatic, Manual, Disabled)?

### Correlate Activity

- Were any registry keys under `HKLM\SYSTEM\CurrentControlSet\Services` modified?
- Was Event ID 7045 generated?
- Were related files created or modified?
- Did the service create unexpected child processes or network activity?

---

# 19. MITRE ATT&CK Mapping

Services are frequently associated with:

|ATT&CK Tactic|Defensive Focus|
|---|---|
|Persistence|Creation or modification of Windows services|
|Privilege Escalation|Abuse of services running with elevated privileges|
|Defense Evasion|Disabling security services|

---

# 20. Common False Positives

Not every new service is malicious. Legitimate examples include:

- Software installation
- Microsoft updates
- Antivirus or EDR installation
- Backup software
- Database servers
- Monitoring agents

Always verify whether the service aligns with approved software.

---

# 21. Real SOC Investigation Example

**Alert:** _"New Windows service installed."_

**Investigation:**

1. Identify the service name and executable path.
2. Check whether the executable is digitally signed.
3. Review Event ID 7045 and related registry changes.
4. Determine which process created the service.
5. Check the file hash against threat intelligence.
6. Look for related Defender XDR alerts and timeline activity.
7. Decide whether the service is authorized or requires escalation.

---

# 22. SC-200 Exam Focus

Remember:

- `services.exe` is created by `wininit.exe`.
- It manages Windows services.
- It commonly starts `svchost.exe` and other service executables.
- Event ID **7045** is highly relevant when investigating new service installations.
- In Defender XDR, correlate **process**, **registry**, and **file** events when investigating services.

---

# 23. Interview Questions

1. What is the role of `services.exe`?
2. Which process starts `services.exe`?
3. What registry location stores service configuration?
4. Which Windows Event ID is commonly used to detect a newly installed service?
5. Why are Windows services attractive for persistence?
6. How would you investigate a suspicious new service?