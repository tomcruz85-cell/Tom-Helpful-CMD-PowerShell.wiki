"AVD server" usually refers to either Azure Virtual Desktop (AVD) session hosts or the Android Virtual Device (AVD) / ADB emulator server. The most commonly used commands for both are outlined below:

# 1. Azure Virtual Desktop (AVD) — PowerShell Commands

To manage AVD infrastructure, install the [Az.DesktopVirtualization PowerShell module](https://learn.microsoft.com/en-us/azure/virtual-desktop/cli-powershell) (Install-Module Az.DesktopVirtualization) and sign in (Connect-AzAccount).
• Check session hosts & status.powershell
Get-AzWvdSessionHost -ResourceGroupName "<RG>" -HostPoolName "<PoolName>"
Use code with caution.
Lists all session hosts in a pool, their availability, and whether drain mode is active.
• Enable or disable Drain Mode.powershell
Update-AzWvdSessionHost -ResourceGroupName "<RG>" -HostPoolName "<PoolName>" -Name "<HostName>" -AllowNewSession:$false
Use code with caution.
Prevents new users from connecting during maintenance ($true re-enables sessions).
• List active user sessions.powershell
Get-AzWvdUserSession -ResourceGroupName "<RG>" -HostPoolName "<PoolName>"
Use code with caution.
Shows everyone currently logged into the host pool.
• Force log off a user session.powershell
Remove-AzWvdUserSession -ResourceGroupName "<RG>" -HostPoolName "<PoolName>" -SessionHostName "<HostName>" -Id <SessionId>
Use code with caution.
Terminates a stuck or idle user session.
• Generate a new host registration token.powershell
New-AzWvdRegistrationInfo -ResourceGroupName "<RG>" -HostPoolName "<PoolName>" -ExpirationTime (Get-Date).AddHours(4)
Use code with caution.
Creates a key required to join new VMs to an existing host pool.

On the Windows Session Host (CMD / PowerShell)

• qwinsta (Query Session): Lists active and disconnected RDP sessions directly on the local VM.
• rwinsta <SessionID> (Reset Session): Forcefully resets/logs off a hung session locally.
• dsregcmd /status: Verifies Entra ID (Azure AD) join and single sign-on (SSO) health.

[2](https://www.atlasavd.com/blog/azure-virtual-desktop-powershell-cheat-sheet). Android Virtual Device (AVD) — Emulator & ADB Server

If you are running headless Android emulators on a build/CI server via the Android Emulator command-line tool and ADB:
• Start a headless AVD (no GUI window).bash
emulator -avd <AVD_Name> -no-window -no-audio -no-boot-anim
Use code with caution.
Ideal for Linux servers or automated testing pipelines.
• List available AVDs.bash
emulator -list-avds
Use code with caution.
• Restart the ADB server.bash
adb kill-server && adb start-server
Use code with caution.
Fixes unresponsive or offline virtual devices.
• List running emulators & devices.bash
adb devices
Use code with caution.
Displays active instances and their ports (e.g., emulator-5554).
• Shut down a running emulator cleanly.bash
adb -s emulator-5554 emu kill
Use code with caution.
• Install an APK or open a shell.bash
adb install app.apk
adb shell
Use code with caution.
Deploys apps or opens a root terminal on the virtual device.
Which platform are you working with, and what is your goal? Let me know if you need:
• Azure Virtual Desktop (AVD): Scripts for automated scaling, FSLogix troubleshooting, or bulk host deployment
• Android Virtual Device (AVD): Commands for CI/CD headless setups, network/proxy routing, or snapshot management