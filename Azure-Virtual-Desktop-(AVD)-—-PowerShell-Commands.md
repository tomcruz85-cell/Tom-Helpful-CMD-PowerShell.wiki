"AVD server" usually refers to either Azure Virtual Desktop (AVD) session hosts or the Android Virtual Device (AVD) / ADB emulator server. The most commonly used commands for both are outlined below:

# 1. Azure Virtual Desktop (AVD) — PowerShell Commands

To manage AVD infrastructure, install the Az.DesktopVirtualization PowerShell module

(https://learn.microsoft.com/en-us/azure/virtual-desktop/cli-powershell) (Install-Module Az.DesktopVirtualization) and sign in (Connect-AzAccount).

powershell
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
