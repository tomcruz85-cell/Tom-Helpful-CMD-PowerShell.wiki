_**Has all the helpful items I use for my job here for use in cmd and powershell**_

***

_Run in PowerShell:_
### ## # Restart Windows Explorer:

<pre><code>Stop-Process -Name explorer -Force; Start-Process explorer</code></pre>

CMD (Run as administrator)


***

### Makes Windows run better by clearing Windows temporary files and restart the update services:

<pre><code>@echo off</code></pre>

<pre><code>del C:\Windows\temp\*.*/s/q</code></pre>

<pre><code>del C:\Windows\prefetch\*.*/s/q</code></pre>

<pre><code>net stop bits</code></pre>

<pre><code>net stop wuauserv</code></pre>

<pre><code>del C:\Windows\SoftwareDistribution\*.*/s/q</code></pre>

<pre><code>net start bits</code></pre>

<pre><code>net start wuauserv</code></pre>



**NOTE:**
Run only when Windows Update is not in progress. Windows rebuilds these caches as needed; clearing Prefetch can temporarily slow app launches, and clearing the update cache may require files to be downloaded again.

## Run these other commands for Windows Command Prompt (cmd), PowerShell, or Run commands as an Administrator to diagnose and fix a slow computer:

# 1. System File & Image Repair Commands
<pre><code>sfc /scannow</code></pre> 
– Scans and repairs corrupted or missing Windows system files.

 <pre><code>DISM.exe /Online /Cleanup-image /Restorehealth</code></pre> 
– Repairs the underlying Windows system image and component store used by the file checker.

# 2. Hard Drive & Storage Commands

<pre><code>chkdsk /f /r</code></pre> 
– Checks your storage drive for file system errors and bad sectors (may require a system restart).

<pre><code>cleanmgr </code></pre>
– Opens the built-in Disk Cleanup utility to remove temporary files, system cache, and junk data.

<pre><code>defrag C: /o</code></pre> (or defrag C: for HDDs) – Optimizes and defragments drive performance.

# 3. Network & Diagnostic Commands

• ipconfig /flushdns – Clears the DNS resolver cache if slow loading is network-related.
• netsh winsock reset – Resets network socket catalogs to fix slow or dropped connections.
• powercfg /energy – Generates a power efficiency report to spot background apps or drivers draining hardware resources.

# 4. Use Windows + R to open these programs:

• msconfig – Opens System Configuration to manage startup programs and boot options.
• services.msc – Opens the Services panel to disable unneeded background services.
