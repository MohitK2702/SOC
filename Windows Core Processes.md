| Process               | Purpose                   | Created By (Parent)                 | Expected Child Processes                | Default Path                                 | Runs As                              | Common SOC Alerts                | Common Attacker Abuse (Defensive View) | Blue Team Investigation                            |
| --------------------- | ------------------------- | ----------------------------------- | --------------------------------------- | -------------------------------------------- | ------------------------------------ | -------------------------------- | -------------------------------------- | -------------------------------------------------- |
| **System**            | Windows kernel            | Kernel                              | smss.exe                                | N/A                                          | SYSTEM                               | High CPU, driver issues          | Kernel/rootkit activity                | Check drivers, kernel events, EDR alerts           |
| **smss.exe**          | Session Manager           | System                              | csrss.exe, wininit.exe, winlogon.exe    | `C:\Windows\System32`                        | SYSTEM                               | Multiple instances, wrong path   | Process masquerading                   | Verify path, parent, signature                     |
| **csrss.exe**         | Client/Server Runtime     | smss.exe                            | None                                    | `C:\Windows\System32`                        | SYSTEM                               | Unexpected children              | Masquerading                           | Verify path, parent, no child processes            |
| **wininit.exe**       | Initializes Windows       | smss.exe                            | services.exe, lsass.exe, lsm.exe        | `C:\Windows\System32`                        | SYSTEM                               | Unexpected children              | Masquerading                           | Verify parent, child processes, signature          |
| **services.exe**      | Service Control Manager   | wininit.exe                         | svchost.exe, service executables        | `C:\Windows\System32`                        | SYSTEM                               | New services, service creation   | Malicious service persistence          | Review new services, service path, Event ID 7045   |
| **svchost.exe**       | Hosts Windows services    | services.exe                        | Depends on hosted service               | `C:\Windows\System32`                        | SYSTEM/Local Service/Network Service | Suspicious network traffic       | Masquerading, service abuse            | Check path, hosted services, command line, network |
| **lsass.exe**         | Authentication & security | wininit.exe                         | None                                    | `C:\Windows\System32`                        | SYSTEM                               | Credential access alerts         | Credential dumping                     | Verify parent, signature, memory-access alerts     |
| **lsm.exe**           | Local Session Manager     | wininit.exe                         | None                                    | `C:\Windows\System32`                        | SYSTEM                               | Session anomalies                | Masquerading                           | Verify path and parent                             |
| **winlogon.exe**      | Interactive logon         | smss.exe                            | userinit.exe                            | `C:\Windows\System32`                        | SYSTEM                               | Logon anomalies                  | Credential theft, persistence          | Review logon events and spawned processes          |
| **userinit.exe**      | Initializes user session  | winlogon.exe                        | explorer.exe                            | `C:\Windows\System32`                        | User                                 | Unexpected child processes       | Registry persistence                   | Verify startup chain and registry values           |
| **explorer.exe**      | Windows shell             | userinit.exe                        | cmd.exe, powershell.exe, browsers, apps | `C:\Windows`                                 | User                                 | Office spawning shells           | User-context malware                   | Review child processes and command lines           |
| **taskhostw.exe**     | Hosts DLL-based tasks     | services.exe/explorer.exe           | Depends on task                         | `C:\Windows\System32`                        | User                                 | Suspicious scheduled tasks       | Task abuse                             | Review scheduled tasks and command line            |
| **RuntimeBroker.exe** | UWP permission broker     | svchost.exe                         | UWP apps                                | `C:\Windows\System32`                        | User                                 | High CPU/network                 | Masquerading                           | Verify path, parent, resource usage                |
| **dllhost.exe**       | COM Surrogate             | svchost.exe/explorer.exe            | COM objects                             | `C:\Windows\System32`                        | User                                 | COM hijacking                    | COM abuse                              | Review loaded DLLs and COM registrations           |
| **conhost.exe**       | Console host              | cmd.exe, powershell.exe             | None                                    | `C:\Windows\System32`                        | User                                 | Unexpected parent                | Masquerading                           | Verify parent process                              |
| **wmiprvse.exe**      | WMI Provider Host         | svchost.exe                         | Scripts/processes                       | `C:\Windows\System32\wbem`                   | SYSTEM                               | Remote execution                 | WMI persistence                        | Review WMI events and spawned processes            |
| **SearchIndexer.exe** | Search indexing           | services.exe                        | None                                    | `C:\Program Files\Microsoft\Search`          | SYSTEM                               | Resource spikes                  | Masquerading                           | Verify path and signature                          |
| **SearchHost.exe**    | Windows Search UI         | explorer.exe                        | None                                    | `C:\Windows\SystemApps`                      | User                                 | Wrong path                       | Masquerading                           | Validate location and parent                       |
| **spoolsv.exe**       | Print Spooler             | services.exe                        | Print-related processes                 | `C:\Windows\System32`                        | SYSTEM                               | Print service exploitation       | Print Spooler abuse                    | Review service state, child processes              |
| **dwm.exe**           | Desktop Window Manager    | winlogon.exe                        | None                                    | `C:\Windows\System32`                        | User                                 | Unusual network activity         | Masquerading                           | Verify path, parent, signature                     |
| **fontdrvhost.exe**   | Font Driver Host          | wininit.exe                         | None                                    | `C:\Windows\System32`                        | User                                 | Unexpected instances             | Masquerading                           | Validate parent and path                           |
| **audiodg.exe**       | Audio engine              | svchost.exe                         | None                                    | `C:\Windows\System32`                        | User                                 | High CPU                         | Masquerading                           | Verify signature and behavior                      |
| **msiexec.exe**       | Windows Installer         | services.exe/explorer.exe           | Installer processes                     | `C:\Windows\System32`                        | SYSTEM/User                          | Unexpected software installation | Installer abuse                        | Review command line and installed software         |
| **powershell.exe**    | PowerShell                | explorer.exe, cmd.exe, services.exe | Scripts/child tools                     | `C:\Windows\System32\WindowsPowerShell\v1.0` | User                                 | Encoded commands                 | Script-based attacks                   | Inspect command line, script logs, parent process  |
| **pwsh.exe**          | PowerShell 7              | explorer.exe, cmd.exe               | Scripts                                 | `C:\Program Files\PowerShell`                | User                                 | Suspicious automation            | Script abuse                           | Review execution history and parent                |
| **cmd.exe**           | Command interpreter       | explorer.exe, services.exe          | Many utilities                          | `C:\Windows\System32`                        | User                                 | Office → CMD                     | Command execution                      | Review parent, command line, children              |
| **wscript.exe**       | Windows Script Host       | explorer.exe                        | Script files                            | `C:\Windows\System32`                        | User                                 | VBScript execution               | Script abuse                           | Check executed script and parent                   |
| **cscript.exe**       | Console Script Host       | cmd.exe                             | Script files                            | `C:\Windows\System32`                        | User                                 | Automated scripts                | Script abuse                           | Review script content and arguments                |




System
   ↓
smss.exe
   ├── csrss.exe
   ├── wininit.exe
   │      ├── services.exe
   │      │      └── svchost.exe
   │      ├── lsass.exe
   │      └── lsm.exe
   └── winlogon.exe
          └── userinit.exe
                 └── explorer.exe
                        ├── cmd.exe
                        ├── powershell.exe
                        ├── browsers
                        ├── Office applications
                        └── user applications


We'll follow the same template for every process, covering:

1. Overview
2. Purpose
3. Why Windows needs it
4. Startup sequence
5. Who creates it
6. Parent process
7. Child processes
8. Default path
9. User context
10. Command line
11. Normal behavior
12. Related Windows Event IDs
13. Sysmon events
14. Defender XDR tables
15. Common SOC alerts
16. Common attacker abuse (defensive perspective)
17. Blue-team investigation checklist
18. MITRE ATT&CK mapping
19. Common false positives
20. Real SOC investigation example
21. SC-200 exam points
22. Interview questions

---

# Process 1: System (NT Kernel & System)

## 1. Process Overview

|Item|Value|
|---|---|
|Process Name|**System**|
|PID|Usually **4**|
|Executable|Kernel process (not a normal `.exe`)|
|Runs As|SYSTEM|
|Parent Process|None (created by the Windows kernel)|
|Child Processes|`smss.exe` (Session Manager)|
|Default Path|N/A (kernel-managed)|
|Digital Signature|Microsoft Windows Kernel|

---

## 2. What is the System process?

The **System** process represents the **Windows kernel** running in kernel mode.

It is responsible for:

- Managing hardware
- Memory management
- CPU scheduling
- Driver execution
- Interrupt handling
- File system operations
- Creating the first user-mode process (`smss.exe`)

Think of it as the bridge between Windows software and the hardware.

---

## 3. Why does Windows need it?

Without the **System** process:

- Windows cannot boot.
- Drivers cannot communicate with hardware.
- Memory cannot be managed.
- User processes cannot be scheduled.
- Interrupts cannot be handled.

It is one of the most fundamental components of Windows.

---

## 4. Startup Sequence

```
BIOS / UEFI
      ↓
Windows Boot Manager
      ↓
Windows Loader
      ↓
Kernel (ntoskrnl.exe)
      ↓
System (PID 4)
      ↓
smss.exe
```

---

## 5. Who Creates It?

The **Windows kernel (`ntoskrnl.exe`)** creates the System process during boot.

Unlike normal processes, it is **not started by another user-mode process**.

---

## 6. Parent Process

There is **no parent process**.

Expected value:

```
Parent = None
```

If an EDR shows an unusual parent for the System process, investigate the telemetry because the real System process should not have one.

---

## 7. Child Processes

Normally:

```
System
    ↓
smss.exe
```

No other direct child processes are expected.

---

## 8. Default Location

The System process itself has **no executable path** because it is a kernel process.

Related kernel image:

```
C:\Windows\System32\ntoskrnl.exe
```

---

## 9. User Context

Runs as:

```
SYSTEM
```

with the highest privileges.

---

## 10. Expected Behavior

Normal activities include:

- Handling hardware interrupts
- Disk I/O
- Memory management
- Driver communication
- Thread scheduling
- File system operations

You will often see CPU time attributed to "System" during heavy disk or driver activity.

---

## 11. Related Windows Event IDs

While the System process itself does not generate a unique event ID, investigate related events such as:

|Event ID|Purpose|
|---|---|
|6005|Event Log service started|
|6006|Event Log service stopped|
|6008|Unexpected shutdown|
|41|Kernel-Power unexpected restart|
|12|Operating system started|
|13|Operating system shutdown|

---

## 12. Relevant Sysmon Events

|Sysmon Event|Use|
|---|---|
|1|Process creation (`smss.exe`)|
|6|Driver loaded|
|7|Image loaded|
|11|File creation|
|12–14|Registry activity (driver/service related)|

---

## 13. Defender XDR Tables

When investigating boot or kernel-related activity, you may pivot to:

|Table|Purpose|
|---|---|
|`DeviceProcessEvents`|Process creation (e.g., `smss.exe`)|
|`DeviceEvents`|General endpoint events|
|`DeviceImageLoadEvents`|Driver and image loads|
|`DeviceFileEvents`|File operations|
|`DeviceRegistryEvents`|Registry modifications|

---

## 14. Common SOC Alerts

Examples include:

- Unexpected kernel crashes (BSOD)
- Driver loading alerts
- Unsigned kernel driver detection
- Rootkit detection
- Suspicious boot activity
- Kernel tampering alerts

---

## 15. Common Attacker Abuse (Defensive Perspective)

Attackers generally **do not replace the genuine System process**. Instead, they may try to:

- Install malicious kernel drivers.
- Abuse vulnerable drivers to gain kernel privileges.
- Attempt to disable security controls at the kernel level.
- Hide malicious activity using rootkit techniques.

From a defender's perspective, focus on **unexpected driver loads, unsigned drivers, and kernel integrity alerts**, rather than expecting the System process itself to behave maliciously.

---

## 16. Blue-Team Investigation Checklist

When you see alerts involving the System process:

- Is the endpoint experiencing crashes or instability?
- Were any new drivers installed recently?
- Are all loaded drivers digitally signed?
- Did a security product detect kernel tampering?
- Were there recent Windows updates or driver updates?
- Are there EDR alerts for rootkits or bootkits?
- Review the boot timeline for anomalies.

---

## 17. MITRE ATT&CK Mapping

Common techniques associated with kernel-level abuse include:

|Tactic|Example Focus|
|---|---|
|Privilege Escalation|Abuse of vulnerable drivers|
|Defense Evasion|Kernel-level hiding techniques|
|Persistence|Boot-start drivers|

---

## 18. Common False Positives

Legitimate reasons for alerts include:

- Windows Update installing drivers.
- Graphics driver updates.
- Antivirus or EDR driver updates.
- Hardware changes.
- Virtual machine tools updates.

Always correlate with change management if available.

---

## 19. Real SOC Investigation Example

**Alert:** "Unsigned kernel driver detected."

**Investigation:**

1. Identify the driver name and path.
2. Verify whether it is digitally signed.
3. Check when it was installed.
4. Correlate with recent software or hardware changes.
5. Review related EDR telemetry.
6. If the driver is unknown or malicious, escalate immediately.

---

## 20. SC-200 Exam Focus

For SC-200, remember:

- The **System** process is **not** a normal executable.
- It has **no parent process**.
- It is created by the Windows kernel.
- Kernel-related alerts often require correlating process, driver, and endpoint telemetry in Microsoft Defender XDR rather than investigating the process alone.

---

## 21. Interview Questions

1. Why does the System process not have a parent process?
2. Why is its PID commonly 4?
3. What is the difference between **System** and **SYSTEM**?
4. Can malware replace the System process?
5. How would you investigate a kernel-level alert?
6. What types of alerts involving the System process would you escalate immediately?
