

## 1. Process Overview

|Item|Value|
|---|---|
|**Process Name**|`csrss.exe`|
|**Full Name**|Client/Server Runtime Subsystem|
|**Category**|Windows Core Process|
|**Created By**|`smss.exe`|
|**Expected Parent**|`smss.exe`|
|**Expected Child Processes**|Normally none|
|**Default Path**|`C:\Windows\System32\csrss.exe`|
|**Runs As**|SYSTEM|
|**Startup Phase**|Early Boot|
|**Critical Process**|Yes|

---

# 2. What is `csrss.exe`?

`csrss.exe` is the **Client/Server Runtime Subsystem**.

It provides essential **user-mode support** for the Windows operating system.

Think of it as a **bridge between Windows applications and the operating system** for certain user-mode functions.

Although many responsibilities have moved into the Windows kernel over the years, `csrss.exe` is still required for Windows to function correctly.

---

# 3. Why does Windows need it?

`csrss.exe` is responsible for:

- Creating console windows
- Supporting command-line applications
- Managing console sessions
- Assisting with process/thread shutdown
- Supporting parts of the Win32 subsystem

Without it:

- Windows becomes unstable.
- Console applications may fail.
- The operating system may terminate with a critical error.

---

# 4. Windows Boot Sequence

```
System
    │
    ▼
smss.exe
    │
    ├────────► csrss.exe
    │
    ├────────► wininit.exe
    │
    └────────► winlogon.exe
```

**Remember:**

`smss.exe` creates `csrss.exe`.

---

# 5. Who Creates It?

Expected:

```
System
    ↓
smss.exe
    ↓
csrss.exe
```

Parent should be:

**`smss.exe`**

---

# 6. Expected Child Processes

Normally:

**None**

`csrss.exe` is **not** expected to launch:

- PowerShell
- CMD
- Browsers
- Office
- Notepad
- Third-party applications

If you observe this behavior, investigate further.

---

# 7. Default Location

Expected:

```
C:\Windows\System32\csrss.exe
```

Examples that require investigation:

```
C:\Users\Public\csrss.exe
```

```
C:\Temp\csrss.exe
```

```
Downloads\csrss.exe
```

---

# 8. User Context

Runs as:

```
SYSTEM
```

---

# 9. Expected Command Line

Usually minimal.

Example:

```
csrss.exe
```

Unexpected command-line arguments are uncommon and should be reviewed.

---

# 10. Expected Behavior

Normal behavior includes:

- Managing console windows
- Supporting command-line programs
- Handling session-related operations
- Coordinating certain process shutdown tasks

It should **not** normally:

- Access the internet
- Download files
- Execute PowerShell
- Launch Office applications
- Create scheduled tasks

---

# 11. Expected Network Activity

Expected:

**None**

If you see outbound network connections from `csrss.exe`, investigate carefully.

---

# 12. Expected CPU Usage

Normally:

- Very low CPU
- Low memory usage
- Brief increases during heavy console activity are expected

Constant high CPU usage is unusual and should be investigated.

---

# 13. Related Windows Event IDs

|Event ID|Description|
|---|---|
|4688|Process created|
|4689|Process terminated|
|6005|Event Log service started|
|6006|Event Log service stopped|
|6008|Unexpected shutdown|

---

# 14. Sysmon Events

|Event|Purpose|
|---|---|
|1|Process creation|
|5|Process termination|
|7|Image load|
|10|Process access|
|11|File creation|

---

# 15. Defender XDR Tables

Useful hunting tables include:

|Table|Purpose|
|---|---|
|`DeviceProcessEvents`|Process creation and relationships|
|`DeviceEvents`|Endpoint timeline|
|`DeviceImageLoadEvents`|Loaded modules|
|`DeviceFileEvents`|Related file operations|
|`DeviceNetworkEvents`|Confirm whether any unexpected network activity exists|

---

# 16. Common SOC Alerts

Typical investigations include:

- Critical system process alert
- Multiple `csrss.exe` instances beyond what's expected
- Process running from an unexpected path
- Unsigned executable
- Unexpected child process
- High CPU utilization by `csrss.exe`

---

# 17. Common Attacker Abuse (Defensive Perspective)

The genuine `csrss.exe` is not typically used to execute malicious actions directly, but defenders commonly investigate:

### 1. Masquerading

Attackers may name malware:

```
csrss.exe
```

and place it in:

- `AppData`
- `Temp`
- `Downloads`
- `Public`

The **name alone is not enough**—always verify the **path**, **signature**, and **parent process**.

### 2. Process Injection

Rather than replacing `csrss.exe`, attackers may attempt to inject malicious code into trusted processes. EDR products often generate alerts when they detect suspicious memory access or code injection activity involving critical system processes.

### 3. Process Tree Anomalies

Examples that deserve investigation:

```
csrss.exe
      ↓
powershell.exe
```

or

```
csrss.exe
      ↓
cmd.exe
```

These are not expected under normal conditions.

---

# 18. Blue-Team Investigation Checklist

When you receive an alert involving `csrss.exe`, verify:

### Identity

- Is the executable named exactly `csrss.exe`?
- Is it located in `C:\Windows\System32`?
- Is it digitally signed by Microsoft?

### Process Tree

- Is the parent `smss.exe`?
- Are there unexpected child processes?

### Behavior

- Any network connections?
- High CPU or memory?
- Unexpected command-line arguments?
- Any EDR alerts for memory injection or tampering?

### Context

- Did the activity occur during system boot?
- Did it begin after software installation or an update?
- Are there related alerts on the same endpoint?

---

# 19. MITRE ATT&CK Mapping

From a defender's perspective, alerts involving `csrss.exe` may relate to:

|ATT&CK Tactic|Defensive Focus|
|---|---|
|Defense Evasion|Masquerading or process injection|
|Privilege Escalation|Abuse of trusted processes|
|Persistence|Attempts to interfere with startup or trusted process execution|

---

# 20. Common False Positives

Possible legitimate causes include:

- Windows feature updates
- EDR security monitoring
- Debugging tools used by administrators or developers
- Virtual machine tools

Correlate with change management before concluding the activity is malicious.

---

# 21. Real SOC Investigation Example

**Alert:** _"Unsigned `csrss.exe` detected."_

**Investigation:**

1. Confirm the executable path.
2. Verify the digital signature.
3. Review the parent process (`smss.exe` expected).
4. Check for unexpected child processes.
5. Review recent file creation events.
6. Correlate with EDR timeline and threat intelligence.
7. If the executable is not the legitimate Windows binary, isolate the endpoint and escalate.

---

# 22. SC-200 Exam Focus

Remember:

- `csrss.exe` is created by **`smss.exe`**.
- It is a **critical Windows process**.
- It normally runs from **`C:\Windows\System32`**.
- It should **not** have unusual child processes or network activity.
- In Microsoft Defender XDR, investigate it using **DeviceProcessEvents**, **DeviceNetworkEvents**, and related endpoint telemetry.

---

# 23. Interview Questions

1. What is the purpose of `csrss.exe`?
2. Which process creates `csrss.exe`?
3. Why is `csrss.exe` considered a critical process?
4. What would make you suspect a fake `csrss.exe`?
5. How would you investigate an alert involving `csrss.exe`?


Small correction to keep in mind

Earlier I simplified the process tree by saying csrss.exe normally has no child processes. In practice, csrss.exe can have legitimate child processes in some Windows versions and scenarios, but interactive user applications (like Office, browsers, PowerShell, or cmd.exe) should not normally be direct children of csrss.exe. When investigating, focus on whether the observed child process makes sense for the system's normal startup and session management rather than assuming it should never have any children. This nuance is useful in real SOC investigations and avoids false positives.
