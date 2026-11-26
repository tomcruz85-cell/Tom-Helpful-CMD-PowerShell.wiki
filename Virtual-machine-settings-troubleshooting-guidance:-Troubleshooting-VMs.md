# Summary
This guide provides a systematic approach to diagnosing and resolving issues with virtual machine (VM) settings in Hyper-V environments. Because VM configuration directly influences both performance and manageability, resolving these issues promptly is essential to maintaining a stable environment. The guide includes a structured troubleshooting checklist, resolutions for common problems, and recommendations for collecting diagnostic data to support efficient issue resolution.

**NOTE:**
`Tools and logs and tools may varies from tool to tool (AWS,Azure, Hyper V, Etc...). However, the troubleshooting process remains about the same.`

### This article applies to the following scenarios:

Hyper-V hosts that run on Windows Server
Standalone and clustered Hyper-V deployments
Management tools that include Hyper-V Manager, Failover Cluster Manager, System Center Virtual Machine Manager (SCVMM), or Windows PowerShell

If you're experiencing a VM settings issue, start by following the [Troubleshooting checklist](https://github.com/tomcruz85-cell/Tom-Helpful-CMD-PowerShell/wiki/Virtual-machine-settings-troubleshooting-guidance:-Troubleshooting-VMs#:~:text=Check%20the%20change%20and,data%20that%20you%20collected). The checklist helps you isolate the cause of the issue and resolve the most common problems before you try more advanced troubleshooting steps.

# Troubleshooting checklist
Before you start deep-dive troubleshooting, follow this checklist to help isolate what's causing the issue. The steps in this checklist might also help you fix the most common underlying issues.

## Step 1: Gather information and review the symptoms
 **- Check the change and maintenance history. Check for any recent changes or operational events, including the following events:**

* Operating system updates
* Driver or firmware changes
* Configuration changes
* Third-party software installations or updates
* Scheduled maintenance
* Cluster failover tasks
* Storage migrations that affect VMs

 **- Check host and VM versions: Make sure that the following components are up to date, and the versions are compatible with one another:**

* Operating system of the Hyper-V host
* VM configuration
* Integration services

**- Gather and review log data. Review log entries for relevant events or messages. For recommendations about which data to collect, see your starting point, review the following information:**

* System event log
* Hyper-V event log (In Event Viewer, go to Applications and Services Logs > Microsoft > Windows > Hyper-V)
* Any process dump files that you collected
* Any network trace data that you collected

# Step 2: Check the health of the VMs and the underlying infrastructure
 - Make sure that the VMs and the infrastructure are up to date, including the following components:

* Windows (operating system and drivers) and Hyper-V
* Storage hardware, firmware, and drivers
* Host firmware
* To check the health of the VMs, use Hyper-V Manager. If any of the VMs are "stuck" or unresponsive

* To check the health of the VMs, use Hyper-V Manager. If any of the VMs are "stuck" or unresponsive, finish this checklist. Then, if you need further troubleshooting assistance, see [Troubleshoot inaccessible or unresponsive Hyper-V VMs in clustered or standalone environments](https://learn.microsoft.com/en-us/troubleshoot/windows-server/virtualization/hyper-v-start-state-access-failures-clustered-standalone).

* To check the health of the failover clusters and cluster resources, use Failover Cluster Manager. If you find issues in the cluster infrastructure, finish this checklist. Then, see [High Availability troubleshooting documentation for Windows Server](https://learn.microsoft.com/en-us/troubleshoot/windows-server/high-availability/high-availability-overview) to identify appropriate troubleshooting assistance.

* To check the health of the storage subsystem, run chkdsk in scan mode. Open a Windows Command Prompt window as an administrator, and then run the following command:

**Console**
```
chkdsk /scan
```
If chkdsk identifies issues, see [Data corruption and disk errors troubleshooting guidance](https://learn.microsoft.com/en-us/troubleshoot/windows-server/backup-and-storage/troubleshoot-data-corruption-and-disk-errors).

# Step 3: Check resource availability
For both the Hyper-V hosts and the guest VMs, use Task Manager and Performance Monitor (PerfMon) or other monitoring tools to assess the resource loads in the physical memory, CPU, storage, and network resource categories. Make sure that resources are consistently available. For more information about resource usage and Hyper-V, see [Performance Tuning Hyper-V Servers](https://learn.microsoft.com/en-us/windows-server/administration/performance-tuning/role/hyper-v-server/).

# Step 4: Check permissions
To access VM settings, make sure that you belong to the Hyper-V Administrators group.

_** Note**_
`If you're running Hyper-V on a single computer (such as in a testing environment), membership in the local Administrators group is sufficient to configure VMs.`
`***`

# Step 5: Compare results across multiple consoles and tools
Try using different methods to access VM settings, and compare the results. Use the following tools:

* Hyper-V Manager

* Failover Cluster Manager

* System Center Virtual Machine Manager (SCVMM)

* Windows PowerShell

Source: https://learn.microsoft.com/en-us/troubleshoot/windows-server/virtualization/virtual-machine-settings-troubleshooting-guidance 

I have created this article for convenience and it has helped me a fair amount. Still a work in progress and am adapting this as a better troubleshooting guide from it's source content. 