# General Considerations

## User privileges
- Use a low privileged account for autologon to the operating system.
- If the application requires higher privileges create a dedicated account with administrative privileges and run the service / application in context of this account. But don't use this account for autologon to the system. It would be recommented to restict logon privileges of this account (e.g. deny interactive logon)  

## Auto logon
- Ensure that passwords are not visible in clear text in the windows registry (`[HKEY_LOCAL_MACHINE\Software\Microsoft\Windows NT\CurrentVersion\Winlogon\`)
- Insteat of the autologon via clear text password the tool autologon.exe from Sysinternals suite should be used

## Applications and Services
- It should be considered to only install required applications. All unecessary tools should be removed.
- All unecessary services should be Disabled
- System/Application specific services should only be executed with necessary privileges (if possible use unprivileged accounts for that)
- Run (SCADA/HMI) application in kiosk-mode

# Additional layers of defense
Even if the application used on the HMI is operated in a KIOSK mode, there are often ways to leave this mode and access the operating system in the context of the autologon user. A good resource for possible escape methods can be found under: https://book.hacktricks.xyz/hardware-physical-access/escaping-from-gui-applications

In this section I would describe some setting that can be implemented for further hardening of the kiosk mode.

## Prevent KIOSK mode breakouts via hotkeys
This section contains some settings that try to prevent KIOSK mode escapes by using windows hotkeys.

### Disable Sticky Keys

**Via GUI:**

- Open the Ease of Access Center `Settings > Ease of Access > Keyboard`
- deselect "Allow the short cut key to start Sticky Keys"

**Via Registry:**

Disable Sticky Keys for the current user
- open registry Editor
- go to the following key:
`[HKEY_CURRENT_USER\Control Panel\Accessibility\StickyKeys]`
- edit Value "Flags" to "506" (by default the value is "510")

**Via Powershell:**
```
Set-ItemProperty -Path "HKCU:\Control Panel\Accessibility\StickyKeys\" -Name "Flags" -Value "506"
```

**Via HMI-Hardening script**
```
invoke-disablehotkeys
```



### Disable Filter Keys
**Via GUI:**

- Open the Ease of Access Center
`Settings > Ease of Access > Keyboard`
- deselect "Allow the short cut key to start Filter Keys"

**Via Registry:**

Disable Filter Keys for the current user
- open registry Editor
- go to the following key:
`[HKEY_CURRENT_USER\Control Panel\Accessibility\Keyboard Response]`
- edit Value "Flags" to "122"

**Via Powershell:**
```
Set-ItemProperty -Path "HKCU:\Control Panel\Accessibility\Keyboard Response\" -Name "Flags" -Value "122"
```

**Via HMI-Hardening script**
```
invoke-disablehotkeys
```


### Disable Toggle Keys
**Via GUI:**

- Open the Ease of Access Center
`Settings > Ease of Access > Keyboard`
- deselect "Allow the short cut key to start Toggle Keys"

**Via Registry:**

Disable Toggle Keys for the current user
- open registry Editor
- go to the following key: `[HKEY_CURRENT_USER\Control Panel\Accessibility\ToggleKeys]`
- edit Value "Flags" to "58"

**Via Powershell:**
```
Set-ItemProperty -Path "HKCU:\Control Panel\Accessibility\ToggleKeys\" -Name "Flags" -Value "58"
```

**Via HMI-Hardening script**
```
invoke-disablehotkeys
```



### Disable Windows Key
Turn off Windows Key hotkeys (e.g. Windows+R or Windows+E)

**Via Registry:**

- open registry Editor
- go to the following key: `[HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer]`
- create a new DWORD NoWinKeys and set its value to 1 (hex)

**Via GPO:**
```
User Configuration\Policies\Administrative Templates\Windows Components\File Explorer\Turn off Windows Key hotkeys
```

**Via Powershell:**
```
Set-ItemProperty -Path "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Explorer\" -Name "NoWinKeys" -Value 0x1
```

**Via HMI-Hardening script**
```
invoke-disablehotkeys
```




### Disable Quick Link Menu (Windows+X)
Turn off the Quick-Link Menu (Windows+X) is possible by deleting all contents of the folder *C:\Users\[USER_NAME]\AppData\Local\Microsoft\Windows\WinX*.








## Prevent KIOSK mode breakouts via print dialogs
This section contains some settings that try to prevent KIOSK mode escapes via print functions in the application.

### Remove XPS Printer

**Via GUI:**

- “Turn Windows feature on or off”
- In the Windows Features window, untick “Microsoft XPS Document Writer” then click “OK”.

**Via CMD:**
```
printui.exe /dl /n "Microsoft XPS Document Writer"
```

**Via Powershell:**
```
Remove-Printer -Name "Microsoft XPS Document Writer"
```

**Via HMI-Hardening script**
```
invoke-removeprinter
```


### Remove Print to PDF
**Via GUI:**

- Type “Turn Windows features” into the search bar and run “Turn Windows features on or off” result.
- In the list, just uncheck the box of “Microsoft Print to PDF”
- Hit OK and you’re done


**Via CMD:**
```
printui.exe /dl /n "Microsoft Print to PDF"
```

**Via Powershell:**
```
Remove-Printer -Name "Microsoft Print to PDF"
```

**Via HMI-Hardening script**
```
invoke-removeprinter
```




## Restrict Access to tools
This section contains some settings that try to restrict usable functions after a successful escape form the application context or when it is possible to open a file open/save dialog.


### Restrict Access to CMD

**Via GPO:**

Enable the following option:
```
User Configuration\Policies\Administrative Templates\System\Prevent access to the command prompt
```
Here, you can also disable the command prompt script processing (.cmd and .bat).


**Using the Windows registry:**

- open registry Editor
- go to the following key: `[HKEY_CURRENT_USER\Software\Policies\Microsoft\Windows\System]`(If the Windows or System key is not present, you may be required to create the)
- In the right pane, double click *DisableCMD* and set its value to "2" or "1". (if it is not present you can create one)
 - "1" means disable CMD and prevent batch files
 - "2" means disable CMD and allow batch files


### Restrict access to registry editing tools
Regedit.exe and Reg.exe are blocked (reg query ...)


**Via Registry:**

- open registry Editor
- go to the following key: `HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`
- set *DisableRegistryTools* to "1". If the Value doesn't exist, create a new 32-bit DWORD value *DisableRegistryTools* (Even on 64-bit systems)

CMD command:
```
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\System" /t Reg_dword /v DisableRegistryTools /f /d 1
```

Powershell command:
```
Set-ItemProperty -Path "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\System" -Name "DisableRegistryTools" -Force -Value 1`
```

**Via GPO:**

Enable the following option:
```
User Configuration\Policies\Administrative Templates\System\Prevent access to registry editing tools
```

### Restrict access to PowerShell
Access to PowerShell could be removed via GPO. In addition to PowerShell (powershell.exe) it is recommented to also block access to PowerShell ISE interface (powershell_ise.exe) and PowerShell Core (pwsh.exe).  

**Via GPO:**
1. Enable the following option
```
User Configuration\Policies\Administrative Templates\System\Don't run specified Windows applications
```
2. and add the entries for *powershell.exe*, *powershell_ise.exe* and *pwsh.exe* (PowerShell 7)

### Restrict access to Control panel
Prohibit access to  Control Panel (control.exe) und PC Settings (SystemSettings.exe)

**Via Registry:**

- open registry Editor
- go to the following key:`[HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer]`
- set *NoControlPanel* to "1". If the Value doesn't exist, create a new 32-bit DWORD value *NoControlPanel* (Even on 64-bit systems)

**Via GPO:**

Enable the following option:
```
User Configuration\Policies\Administrative Templates\Control Panel\Prohbit access to Control Panel and PC settings
```

## Restrict access to task manager

**Via GPO:**

Enable the following option:
```
User Configuration\Policies\Administrative Templates\System\Ctr+Alt+Del Options\Remove Task Manager
```

**Via Registry:**

- open registry Editor
- go to the following key:`[HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Policies\System]`
- edit or create *DisableTaskMgr* and set Value to "1" (hex)


### Restrict access to mmc snap-ins

Settings for restricting access to Management Console  can be found at the following location:
```
User Configuration\Policies\Administrative Templates\Windows Components\Microsoft Management Console\
```

| Policy | Setting | Description |
| ----------- | ----------- | ----------- |
| *Restrict the user from entering author mode* | Enabled | Prevents users from entering author mode. The user than is not allowed to create console files or add or remove snap-ins.  |
| *Restrict users to the explicitly permitted list of snap-ins*  | Not configured | Lets you selectively permit or prohibit the use of Microsoft Management Console snap-ins. This can be used if only specific snap-ins should be prohibited (*Enabled*), those snap-ins then must excplicitly disabled.|


Settings for restricting access to specific Management Console snap-ins can be found at the following location:
```
User Configuration\Policies\Administrative Templates\Windows Components\Microsoft Management Console\Restricted/Permitted snap-ins\
```

| Policy | Setting | Description |
| ----------- | ----------- | ----------- |
| *Active Directory Domains and Trusts* | Disabled | This snap-in allows to manage Active Directory domain and trusts. |
| *Active Directory Sites and Services* | Disabled | View and manage Sites and Services. |
| *Active Directory Users and Computers* | Disabled | Active Directory Users and Computers allows management of useres, groups and organizational units. |
| *Certification Authority* | Disabled | |
| *Certificates* | Disabled |  The Certificates snap-in allows you to browse the contents of the certificate store for yourself, a service, or a computer |
| *Computer Management* | Disabled | Computer management and related system tools |
| *Component Services* | Disabled | Component Services (COM+) managment tool |
| *Distributed File System* | Disabled | |
| *Device Manager* | Disabled | View and manage device hardware settings and driver software installed on your computer. |
| *Disk Defragmenter* | Disabled | |
| *Disk Management* | Disabled | Dynamic disk and volume management.|
| *Enterprise PKI* | Disabled | |
| *Event Viewer* | Disabled | View monitoring and troubleshooting messages from windows and other programs |
| *Event Viewer (Windwos Vista) * | Disabled | |
| *FAX Service* | Disabled | |
| *Failover Cluster Manager* | Disabled | |
| *FrontPageServer Extensions* | Disabled | |
| *Health Registration Authority (HRA)* | Disabled | |
| *Internet Authentication Service (IAS)* | Disabled | |
| *Internet Information Services* | Disabled | |
| *Indexing Service* | Disabled | |
| *IP Security Policy Management* | Disabled | Internet Protocol Security (IPSec) Administation. |
| *IP Security Monitor* | Disabled | Monitor the status of IP Security. |
| *Local Users and Groups* | Disabled | Manage Local Users and Groups |
| *Network Policy Server (NPS)* | Disabled | |
| *NAP Client Configuration* | Disabled | |
| *.NET Framework Configuration* | Disabled | |
| *Online Responder* | Disabled | |
| *Performance Logs and Alerts* | Disabled | |
| *QoS Admission Control* | Disabled | |
| *Routing and Remote Access* | Disabled | |
| *Removable Storage Management* | Disabled | |
| *Remote Desktops* | Disabled | |
| *Security Configuration and Analysis* | Disabled | |
| *Security Templates* | Disabled | Provides editing capabilities for security templates files |
| *Server Manager* | Disabled | |
| *Services* | Disabled | Starts, stops, and configures Windows services |
| *Shared Folders* | Disabled | Displays shared folders, current sessions, and open files |
| *System Inforamtion* | Disabled | |
| *TPM Management* | Disabled | Allows you to configure and manage the TPM security hardware|
| *Telephony* | Disabled | Allows to configure and manage the Telephony service.|
| *Remote Desktop Services Configuration* | Disabled | |
| *WMI Control* | Disabled | Allows configuration and control of the Windows Management Instrumentation (WMI) service. |
| *Windows Firewall with Advanced Security* | Disabled | |
| *Wireless Monitor* | Disabled | |
| *ActiveX Control* | Disabled | A results view containing an ActiveX control. |
| *Link to Web Address* | Disabled | Enables you to add an MMC node with a Web page in the results view. |

Another location for MMC snapins can be found under:

```
User Configuration\Policies\Administrative Templates\Windows Components\Microsoft Management Console\Restricted/Permitted snap-ins\Extension snap-ins\
```

| Policy | Setting | Description |
| ----------- | ----------- | ----------- |
| *AppleTalk Routing* | Disabled |  |
| *Authorization Manager* | Disabled |  |
| *Certification Authority Policy Settings* | Disabled |  |
| *Connection Sharing* | Disabled |  |
| *DCOM Configuration Extension* | Disabled |  |
| *DHCP Relay Managment* | Disabled |  |
| *Device Manager* | Disabled |  |
| *Event Viewer* | Disabled |  |
| *Event Viewer (Windows Vista)* | Disabled |  |
| *IAS Logging* | Disabled |  |
| *IGMP Routing* | Disabled |  |
| *IP Routing* | Disabled |  |
| *IPX RIP Routing* | Disabled |  |
| *IPX Routing* | Disabled |  |
| *Logical and Mapped Drives* | Disabled |  |
| *OSPF Routing* | Disabled |  |
| *Public Key Policies* | Disabled |  |
| *RAS Dialin - User Node* | Disabled |  |
| *RIP Routing* | Disabled |  |
| *SMTP Protocol* | Disabled |  |
| *SNMP* | Disabled |  |
| *Send Console Message* | Disabled |  |
| *Service Dependencies* | Disabled |  |
| *Shared Folders Ext* | Disabled |  |
| *System Properties* | Disabled |  |
| *DFS Management Extension* | Disabled |  |
| *File Server Resource Manager Extension* | Disabled |  |
| *Share and Storage Management Extension* | Disabled |  |
| *Storage Manager for SANS Extension* | Disabled |  |
| *Extended View (Web View)* | Disabled |  |

Another location for MMC snapins can be found under:

```
User Configuration\Policies\Administrative Templates\Windows Components\Microsoft Management Console\Restricted/Permitted snap-ins\Group Policy\
```

| Policy | Setting | Description |
| ----------- | ----------- | ----------- |
| *Group Policy Management* | Disabled | |
| *Group Policy Object Editor* | Disabled | Allows you to edit the local group policy objects stored on a computer |
| *Group Policy tab for Active Directory Tools* | Disabled | |
| *Resultant Set of Policy snap-in* | Disabled | Allows you to view the resultant set of policy for a user on a computer. |
| *Group Policy Managment Editor* | Disabled | If disabled the snap-in is prohibited and cannot be added to MMC or run from command line as standalone console. |
| *Group Policy Starter GPO Editor* | Disabled |  |

Another location for MMC snapins can be found under:

```
User Configuration\Policies\Administrative Templates\Windows Components\Microsoft Management Console\Restricted/Permitted snap-ins\Group Policy\Group Policy snap-in extensions\
```

| Policy | Setting | Description |
| ----------- | ----------- | ----------- |
| *Administrative Templates (Computers)* | Disabled | |
| *Administrative Templates (Users)* | Disabled | |
| *Folder Redirection* | Disabled | |
| *Internet Explorer Maintenance* | Disabled | |
| *IP Security Policy Management* | Disabled | |
| *NAP Client Configuration* | Disabled | |
| *Remote Installation Services* | Disabled | |
| *Scripts (Startup/Shutdown)* | Disabled | |
| *Scripts (Logon/Logoff)* | Disabled | |
| *Security Settings* | Disabled | |
| *Software Installation (Computers)* | Disabled | |
| *Software Installation (Users)* | Disabled | |
| *Windows Firewall with Advanced Security* | Disabled | |
| *Wired Network (IEEE 802.3) Policies* | Disabled | |
| *Wireless Network (IEEE 802.11) Policies* | Disabled | |


Another location for MMC snapins can be found under:

```
User Configuration\Policies\Administrative Templates\Windows Components\Microsoft Management Console\Restricted/Permitted snap-ins\Group Policy\Resultant Set of Policy snap-in extensions\
```

| Policy | Setting | Description |
| ----------- | ----------- | ----------- |
| *Administrative Templates (Computers)* | Disabled | |
| *Administrative Templates (Users)* | Disabled | |
| *Software Installation (Users)* | Disabled | |
| *Folder Redirection* | Disabled | |
| *Internet Explorer Maintenance* | Disabled | |
| *Scripts (Startup/Shutdown)* | Disabled | |
| *Scripts (Logon/Logoff)* | Disabled | |
| *Security Settings* | Disabled | |
| *Software Installation (Computers)* | Disabled | |

Another location for MMC snapins can be found under:

```
User Configuration\Policies\Administrative Templates\Windows Components\Microsoft Management Console\Restricted/Permitted snap-ins\Group Policy\Preference snap-in extensions\
```

| Policy | Setting | Description |
| ----------- | ----------- | ----------- |
| *Permit use of Stand Menu preference extension* | Disabled | |
| *Permit use of Shortcuts preference extension* | Disabled | |
| *Permit use of Service preference extension* | Disabled | |
| *Permit use of Scheduled Tasks preference extension* | Disabled | |
| *Permit use of Registry preference extension* | Disabled | |
| *Permit use of Regional Options preference extension* | Disabled | |
| *Permit use of Printers preference extension* | Disabled | |
| *Permit use of Preferences tab* | Disabled | |
| *Permit use of Power Options preference extension* | Disabled | |
| *Permit use of Network Shares preference extension* | Disabled | |
| *Permit use of Network Options preference extension* | Disabled | |
| *Permit use of Local Users and Groups preference extension* | Disabled | |
| *Permit use of Internet Settings preference extension* | Disabled | |
| *Permit use of Ini Files preference extension* | Disabled | |
| *Permit use of Folders preference extension* | Disabled | |
| *Permit use of Folder Opions preference extension* | Disabled | |
| *Permit use of Files preference extension* | Disabled | |
| *Permit use of Environment preference extension* | Disabled | |
| *Permit use of Drive Maps preference extension* | Disabled | |
| *Permit use of Devices preference extension* | Disabled | |
| *Permit use of Data Sources preference extension* | Disabled | |
| *Permit use of Contol Panel Settings (Users)* | Disabled | |
| *Permit use of Control Panel Settings (Computers)* | Disabled | |
| *Permit use of Application preference extension* | Disabled | |
| *Permit use of Application snap-in* | Disabled | |


# Further hardening settings of Windows components

### CTRL+ALt+DEL
| Policy | Setting | Description |
| ----------- | ----------- | ----------- |
| Remove Change Password | Enabled | Removes the option to change the users password |
| Remove Lock Computer | Enabled | Removes the option to lock the computer |
| Remove Task Manager | Enabled | Removes acccess to task manager |
| Remove Logoff | Enabled | Removes the option to logoff the user |

### GPO Settings for Start menu and task bar

Settings for restricting options in the start menu and task bar can be found at the following location:
```
User Configuration\Policies\Administrative Templates\Start Menu and Taskbar\
```

| Policy | Setting | Description |
| ----------- | ----------- | ----------- |
| *Disable context menus in the Start Menu* | Enabled | Disable Context menu (right click).  |
| *Remove search link from Start Menu* | Enabled | This policy setting allows you to remove the search link from the start menu and disables some File Explorer search elements. |
| *Remove common program groups from Start Menu* | Enabled | Removes items in the All Users profile from the Programs menu on the Start menu.|
| *Remove Favorites menu from Start Menu* | Enabled | Prevents users from adding the Favorites menu to the Strat menu or classic Start menu.|
| *Remove frequent programs list from the Start menu* | Enabled | The frequently used programs list is removed from the Start menu. |
| *Remove Games link from Start Menu* | Enabled | The start menu will not show a link to the Games folder. |
| *Remove Help menu from Start Menu* | Enabled | The policy allow you to temove the help command from the Start mneu|
| *Remove Network Connections from Start Menu* | Enabled | Allows you to Network Connections from Start Menu. |
| *Turn off all balloon notifications* | Enabled | THis policy allows you to turn off all notification balloons. |
| ...[TBD]... | | |
| ...[TBD]... | | |




### GPO Settings for hardening the file explorer

Settings for restricting the Windows file explorer can be found at the following location:
```
User Configuration\Policies\Administrative Templates\Windows Components\File Explorer\
```

| Policy | Setting | Description |
| ----------- | ----------- | ----------- |
| *Prevent access to drives from My Computer* | Enabled | Prevent access to local drives in the file explorer |
| *Remove File menu from File Explorer* | Enabled | Remove File menu from File Explorer |
| *Turn off Windows Key hotkeys* | Enabled  | Disables hotkeys (e.g. Windows+E or Windows+R) |
| *Removes File Explorer's default context menu* | Enabled | Disables the Context Menu. Disables also the context menu in Open / Save dialogs. |
| *Prevent access to drives from My Computer* | Enabled  | |
| *Remove Security tab* | Enabled  | Removes the security tab for all file system objects (in properties window) |
| *Remove Search button* | Enabled  | |
| *Remove the Search the Internet "Search again" link* | Enabled  | |
| *No Entire Network in Network Locations* | Enabled  | |
