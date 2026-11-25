***Run in PowerShell:***

_Restart Windows Explorer:_
This command comes in handy when rebooting the computer will not solve your issues with the task bar or file explorer.

```
Stop-Process -Name explorer -Force; Start-Process explorer
```
 
---

CMD (Run as administrator)

The code block below makes Windows run better by clearing Windows temporary files and restarting the update services. I usually make this into a .BAT file and create a local rule/policy, in task scheduler, using local admin (or domain admin) credentials, to run weekly at a specific time. @echo off makes it a silent task to run in the background.

However, all the commands (excluding @echo off) can be run separately in CMD as administrator.

See below:

<pre style="white-space: pre; overflow-x: auto;">
@echo off
del C:\Windows\temp\*.*/s/q
del C:\Windows\prefetch\*.*/s/q
net stop bits
net stop wuauserv
del C:\Windows\SoftwareDistribution\*.*/s/q
net start bits
net start wuauserv
</pre>

**NOTE:**

Run only when Windows Update is not in progress. Windows rebuilds these caches as needed; clearing Prefetch can temporarily slow app launches, and clearing the update cache may require files to be downloaded again.

---

*Run these other commands for Windows Command Prompt (cmd), PowerShell, or Run commands as an Administrator to diagnose and fix a slow computer:*

**1. System File & Image Repair Commands– Scans and repairs corrupted or missing Windows system files.**

```
sfc /scannow
```
- A built-in Windows utility that scans, detects, and automatically repairs corrupted system files, using a healthy backup copy to resolve issues like crashes, frozen apps, and update failures.

```
DISM.exe /Online /Cleanup-image /Restorehealth
```
* Repairs the underlying Windows system image and component store used by the file checker.

**2. Hard Drive & Storage Commands**

```
chkdsk /f /r
```

– Checks your storage drive for file system errors and bad sectors (may require a system restart).

Disk Cleanup:
```
cleanmgr
```

* Opens the built-in Disk Cleanup utility to remove temporary files, system cache, and junk data.

Run Disk Defragmentation:
```
defrag C: /o
```
* (or defrag C: for HDDs) – Optimizes and defragments drive performance.

**3. Network & Diagnostic Commands**


```
ipconfig /flushdns
```
* Clears the DNS resolver cache if slow loading is network-related.


```
netsh winsock reset
```
* Resets network socket catalogs to fix slow or dropped connections.

```
 powercfg /energy
```
* Generates a power efficiency report to spot background apps or drivers draining hardware resources.

4. Use Windows + R to open these programs:

```
msconfig
```
* Opens System Configuration to manage startup programs and boot options.

```
services.msc
```
* Opens the Services panel to disable unneeded background services.

_**Use this HTML to make Github stop using wrap around text in code:**_
```
<pre style="white-space: pre; overflow-x: auto;">
Your very long line of code that you do not want to wrap goes here...
</pre>
```

Command-line switches: Use [Perfmon](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/perfmon) parameters to jump directly to specific views:• perfmon /sys — Performance Monitor

• `perfmon /res` — Resource View

• `perfmon /rel` — Reliability Monitor

• `perfmon /report` — 60-second System Diagnostics report

• `perfmon /sys` — Starts the Performance Monitor.

In your GitHub Wiki, paste the text below and put your CMD/PowerShell commands/scripts between the HTML, to stop the wrap around native wrap around formatting - just replace "Your very long line of code that you do not want to wrap goes here..." with your code/scripts.