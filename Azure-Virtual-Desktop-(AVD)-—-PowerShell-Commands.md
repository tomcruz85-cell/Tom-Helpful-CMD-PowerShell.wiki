"AVD server" usually refers to either Azure Virtual Desktop (AVD) session hosts or the Android Virtual Device (AVD) / ADB emulator server. The most commonly used commands for both are outlined below:

# 1. Azure Virtual Desktop (AVD) — PowerShell Commands

To manage AVD infrastructure, install the Az.DesktopVirtualization PowerShell module

(https://learn.microsoft.com/en-us/azure/virtual-desktop/cli-powershell) (Install-Module Az.DesktopVirtualization) and sign in (Connect-AzAccount).

**Use Powershell**
```
Get-AzWvdSessionHost -ResourceGroupName "<RG>" -HostPoolName "<PoolName>"
```

• Lists all session hosts in a pool, their availability, and whether drain mode is active.
• Enable or disable Drain Mode.powershell
```
Update-AzWvdSessionHost -ResourceGroupName "<RG>" -HostPoolName "<PoolName>" -Name "<HostName>" -AllowNewSession:$false
```

• Prevents new users from connecting during maintenance ($true re-enables sessions).
   List active user sessions.powershell
```
Get-AzWvdUserSession -ResourceGroupName "<RG>" -HostPoolName "<PoolName>"
```

• Shows everyone currently logged into the host pool.
• Force log off a user session.powershell
```
Remove-AzWvdUserSession -ResourceGroupName "<RG>" -HostPoolName "<PoolName>" -SessionHostName "<HostName>" -Id <SessionId>
```

• Terminates a stuck or idle user session.
• Generate a new host registration token.powershell
```
New-AzWvdRegistrationInfo -ResourceGroupName "<RG>" -HostPoolName "<PoolName>" -ExpirationTime (Get-Date).AddHours(4)
```

• Creates a key required to join new VMs to an existing host pool.

On the Windows Session Host (CMD / PowerShell)

• `qwinsta (Query Session):` Lists active and disconnected RDP sessions directly on the local VM.

• `rwinsta <SessionID>`: (Reset Session): Forcefully resets/logs off a hung session locally.

• `dsregcmd /status`: Verifies Entra ID (Azure AD) join and single sign-on (SSO) health.

Restart the ADB server.

Bash
```
adb kill-server && adb start-server
```

• Fixes unresponsive or offline virtual devices.
• List running emulators & devices.

Bash
```
adb devices
```

• Displays active instances and their ports (e.g., emulator-5554).
• Shut down a running emulator cleanly.

Bash
```
adb -s emulator-5554 emu kill
```

Command-line switches: Use [Perfmon](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/perfmon) parameters to jump directly to specific views:• perfmon /sys — Performance Monitor

• `perfmon /res` — Resource View

• `perfmon /rel` — Reliability Monitor

• `perfmon /report` — 60-second System Diagnostics report

• `perfmon /sys` — Starts the Performance Monitor.

