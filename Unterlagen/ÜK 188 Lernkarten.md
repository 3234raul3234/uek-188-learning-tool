# UEK 188 Flashcards

Answer yourself first, then expand. Important terms have the German word in brackets, because the exam is in German.

## Network & VMware
> [!question]- What do the VMware network modes Bridged, NAT, Host-only and Custom (VMnet10) mean?
> Bridged = the VM sits directly in the real network with its own IP. NAT = the VM goes to the internet through the host computer. Host-only = only VM ↔ host, no internet. Custom (e.g. VMnet10) = an own virtual network, here the hotel network.

> [!question]- Why does a /26 network have 62 usable hosts? Which subnet mask (Subnetzmaske) is /26?
> 26 bits are network, 6 bits are left for hosts: 2⁶ = 64 addresses, minus network address and broadcast = 62 hosts. /26 = 255.255.255.192.

> [!question]- Hotel network 172.18.20.64/26: network address, first host, last host, broadcast?
> Network address .64, first host .65 (gateway OPNsense), last host .126, broadcast .127.

> [!question]- ping shows "Reply from <your own IP>: Destination host unreachable". What is a typical cause in a VM?
> The VM cannot reach the target network and answers itself, e.g. a wrong network adapter (NAT instead of VMnet10). Fix: VM > Settings > Network Adapter > Custom > VMnet10.

> [!question]- `nslookup google.ch` fails, but `nslookup google.ch 8.8.8.8` works. What does that tell you?
> The network works, but the configured DNS server does not resolve names. Fix the DNS server (e.g. on the firewall set an upstream DNS like 8.8.8.8 / query forwarding).

> [!question]- Which command shows IP, subnet mask, gateway, DNS server and MAC address of a Windows client?
> `ipconfig /all`. Always check the host name first, so you are on the right computer.

## Remote access
> [!question]- RDP vs SSH: what is each used for, and which port?
> RDP (Remote Desktop Protocol) = the whole Windows desktop, port 3389 (TCP/UDP). SSH (Secure Shell) = an encrypted command line, mostly Linux, port 22 (TCP).

> [!question]- How do you enable Remote Desktop on Windows and connect to titan?
> `sysdm.cpl` > Remote > allow remote connections (firewall rule group "Remote Desktop" in `wf.msc`). Connect with `mstsc` > titan. Administrators may always connect.

> [!question]- How do you install and start SSH on Ubuntu so that it also starts after a reboot?
> `sudo apt install -y openssh-server`, then `sudo systemctl enable --now ssh` (enable = autostart, --now = start now). Check: `systemctl status ssh` → "active (running)". Config file: /etc/ssh/sshd_config.

> [!question]- Why does SSH ask "Are you sure you want to continue connecting?" the first time?
> The server's fingerprint (host key) is still unknown. With yes it is saved. Later SSH warns if the key changes (protection against a fake server).

## DHCP
> [!question]- What are the 4 steps of DHCP (DORA)?
> **D**iscover (client searches by broadcast) → **O**ffer (server offers an IP) → **R**equest (client requests it) → **A**cknowledge (server confirms).

> [!question]- What is a scope (Bereich), a reservation (Reservierung) and an exclusion (Ausschluss)?
> Scope = IP range the server hands out. Reservation = always the same IP for one MAC address. Exclusion = addresses in the scope that are never handed out (e.g. for servers and printers).

> [!question]- Which DHCP options did the hotel scope need: 003 and 006?
> 003 Router = default gateway 172.18.20.65 (OPNsense). 006 DNS servers = first .65, after AD 172.18.20.120 (titan) + 8.8.8.8.

> [!question]- How do you make sure ws01 always gets 172.18.20.66 from DHCP?
> Create a reservation with the MAC address of ws01 (from `ipconfig /all`).

> [!question]- What is a lease (Lease-Dauer)?
> The time a client may use its IP address (in the hotel 8 days). The client renews it before it runs out.

> [!question]- Which commands get a new IP from DHCP on a client?
> `ipconfig /release` (give the IP back), `ipconfig /renew` (get a new one), `ipconfig /all` (check).

> [!question]- A client has 169.254.x.x. What does that mean and what are possible causes?
> APIPA: the client did not reach a DHCP server. Check: cable/network adapter, is the DHCP service running, is the scope full, typo in the scope, and in a domain: is the DHCP server authorised in AD?

> [!question]- After promoting the server to a domain controller, clients get 169.254.x.x and dhcpmgmt.msc shows red arrows. Why?
> In a domain the DHCP server must be authorised (autorisiert) in AD. Fix: right-click the server in `dhcpmgmt.msc` > Authorise > F5, then `ipconfig /renew` on the client.

## Active Directory & DNS
> [!question]- What is AD DS and what is a domain controller (Domänencontroller, DC)?
> AD DS = the central "phone book" of the company: users, groups and computers in one place. A DC is the server that runs AD and checks the logons.

> [!question]- What is the difference between a domain, an OU and a group?
> Domain = administrative and security boundary (e.g. hoviwi.local). OU (Organisationseinheit) = folder for sorting objects; GPOs are linked there. Group = collects users to give them permissions.

> [!question]- What is a forest (Gesamtstruktur)?
> The top level of AD. It contains one or more domains. For hoviwi.local a new forest was created.

> [!question]- What is the DSRM password?
> Directory Services Restore Mode: the emergency password to repair AD on the domain controller.

> [!question]- Domain user (Domänenbenutzer) vs local user (lokaler Benutzer)?
> A domain user is stored in AD and works on every domain computer. A local user only works on one single computer.

> [!question]- Name two ways to sign in with a domain user.
> `HOVIWI\thokni` (NetBIOS name\user) or `thokni@hoviwi.local` (UPN).

> [!question]- What must be set before ws01 can join the domain hoviwi.local?
> ws01 must use the domain controller titan (172.18.20.120) as DNS server, otherwise it cannot find the domain. Then `sysdm.cpl` > Change > member of domain > hoviwi.local, sign in with a domain admin, restart.

> [!question]- Why is DNS so important for Active Directory?
> Clients find the domain controllers via SRV records. Without working DNS there is no logon, no GPOs and no domain join.

> [!question]- Forward lookup zone vs reverse lookup zone?
> Forward = name → IP (A record), e.g. titan → 172.18.20.120. Reverse = IP → name (PTR record), zone 20.18.172.in-addr.arpa. Test: `nslookup titan.hoviwi.local` and `nslookup 172.18.20.120`.

> [!question]- Name the most important DNS records.
> A (name → IPv4), AAAA (name → IPv6), CNAME (alias), MX (mail server), PTR (IP → name, reverse lookup), SRV (services, e.g. finding AD domain controllers), NS (responsible name server).

## Permissions
> [!question]- Authentication (Authentifizierung) vs authorisation (Autorisierung)?
> Authentication: the system checks that you really are who you say (user name + password). Authorisation: then it checks what you may do. Before that comes Authentisierung: you state your identity.

> [!question]- Share (Freigabe) and NTFS permissions contradict each other. Which applies?
> Share permissions only apply over the network (the front door), NTFS applies locally and over the network (the room key). Over the network the stricter of the two applies.

> [!question]- What is the usual practice for share vs NTFS permissions?
> Share: Everyone = Full control. The real permissions are set with NTFS on the Security tab.

> [!question]- Name the NTFS permission levels. What can "Modify" (Ändern) do that "Write" cannot?
> Full control, Modify, Read & execute, List folder contents, Read, Write. Modify can also delete files, but not change permissions. Only Full control can change permissions and take ownership.

> [!question]- What is inheritance (Vererbung) in NTFS and when do you break it?
> Subfolders and files automatically take the permissions of the parent folder. You break it when a folder must be protected more strictly (e.g. accounting or HR).

> [!question]- Explicit vs inherited permissions: which wins? And what about deny?
> Explicit (set directly on the object) wins over inherited. A deny beats an allow on the same level.

> [!question]- What are the effective permissions (effektive Berechtigungen) of a user?
> The sum of the permissions of all his groups, minus the denies. Over the network also limited by the share permission.

> [!question]- What happens to NTFS permissions when you copy or move a file?
> Copy → the file gets the permissions of the target folder. Move on the same partition → it keeps its permissions. Move to another partition → like copying, it gets the target's permissions.

> [!question]- Why do you give permissions to groups and not to single people?
> A new employee only has to be added to the group. That is clearer and causes fewer mistakes. Pro method: AGDLP.

> [!question]- What does AGDLP mean?
> **A**ccounts go into **G**lobal groups, these into **D**omain **L**ocal groups, and these get the **P**ermissions. Never give permissions directly to users.

> [!question]- What is the principle of least privilege (minimale Rechte)?
> Everyone gets only the rights they need for their work, and no more.

## Disks & partitions
> [!question]- Why should shared data not be on C:?
> C: is the system partition. Separate data partitions are clearer, easier to back up, and a full data disk does not stop Windows.

> [!question]- GPT vs MBR?
> GPT = modern, disks over 2 TB, many partitions. MBR = old, max. 2 TB and max. 4 primary partitions.

> [!question]- What does "dynamically allocated" (dynamisch) mean for a virtual disk?
> The disk file only grows when data is written. It does not take the full size at once.

> [!question]- Which partitions did the hotel server get for its data?
> F: shares (Freigaben), H: home folders (Homes), K: customers (Kunden), P: roaming profiles (Profiles). Disk initialised with GPT, volumes formatted with NTFS.

> [!question]- Why does the second disk not appear as a target in Windows Server Backup?
> It needs a volume with a drive letter (`diskmgmt.msc` > new simple volume). Installing the feature "Windows Server Backup" only installs the program. Don't choose the DVD drive as target.

## Shares, home folders & profiles
> [!question]- The folder is called "Front-office", the share "Frontoffice". Which name do you use in \\titan\...?
> Only the share name counts in the network path and in a GPO: `\\titan\Frontoffice`.

> [!question]- Where do you set the home folder (Basisordner) and the roaming profile of a user?
> ADUC (`dsa.msc`) > user > Properties > Profile tab: profile path `\\titan\Profiles\thokni`, home folder: connect H: to `\\titan\Homes\thokni`.

> [!question]- Who may have NTFS permissions on a user's home folder?
> Only the user himself, SYSTEM and Administrators. Never another user.

> [!question]- What does %username% insert in a path, and what can go wrong?
> The user's logon name. If the logon name is different from the planned login (e.g. TH instead of thokni), the folders get the wrong name.

> [!question]- The share Homes already points to H:\. Why is the home folder H:\Homes\thokni wrong?
> \\titan\Homes\thokni then points to H:\thokni, which does not exist. The folder is one level too deep, so the client says "H:\ not available".

> [!question]- What is a roaming profile (servergespeichertes Profil)?
> The user profile is stored on the server and follows the user to every domain computer. Windows adds a version to the folder, e.g. thokni.V6.

## Group policies (GPOs)
> [!question]- What is a GPO (Gruppenrichtlinie)?
> A package of settings that the domain controller automatically distributes to users or computers.

> [!question]- You created a GPO, but it has no effect. What did you forget?
> A GPO only works when it is linked to an OU (or the domain), and it only applies to the objects in that OU. Then the user logs on again or runs `gpupdate /force`.

> [!question]- Where in a GPO do you create a mapped network drive?
> User Configuration > Preferences > Windows Settings > Drive Maps > New > Mapped Drive (action Create, path `\\titan\Frontoffice`, reconnect, drive letter).

> [!question]- How do you make a drive mapping apply to one department only?
> Common tab > item-level targeting (Zielgruppenadressierung) > security group, e.g. HOVIWI\Frontoffice. A drive for everyone (Exchange) gets no targeting.

> [!question]- Which commands do you use to test GPOs on the client?
> `gpupdate /force` (reload policies now), `gpresult /r` (applied GPOs and the user's groups), `net use` (connected network drives).

> [!question]- gpresult shows the GPO as applied, but the drive is missing. Possible causes?
> The share does not exist or has another name, the targeting points to the wrong group, the user is not in the group (or did not log on again since), or NTFS permissions are missing.

## Print server
> [!question]- How do you set up the network printer pr-office on titan?
> Role Print and Document Services (role service Print Server), driver HP Universal Print Driver PCL 6, `printmanagement.msc` > add printer as TCP/IP device (not IPP) with 172.18.20.116, share it as pr-office. Client: `\\titan\pr-office`.

## Operations & monitoring
> [!question]- Which start types does a Windows service have?
> Automatic, Automatic (delayed start), Manual (also trigger start) and Disabled.

> [!question]- Which values do you monitor on a server at least?
> CPU, RAM, free disk space, network, whether the services are running (availability) and the event log (errors, logons).

> [!question]- What is a threshold and why are there warning and critical levels?
> A limit from which an alarm is raised. The warning gives you time to react before the value becomes critical and the service fails.

> [!question]- Name monitoring tools and a protocol for them.
> PRTG, Zabbix, Checkmk, Nagios; Windows: Performance Monitor, Event Viewer. Protocols: SNMP, WMI.

> [!question]- Where do you find errors of a service in Windows?
> In the Event Viewer under Windows Logs → System or Application, in PowerShell with `Get-WinEvent`.

## Updates & patches
> [!question]- What does clean patch management look like?
> Review updates → install in a test group first → test → release for everyone → update the operations documentation. Make a backup or snapshot first.

> [!question]- What is WSUS or a software distribution system?
> A central server that approves updates and distributes them to the clients, e.g. WSUS, Intune or SCCM/MECM. That way you control what is installed and when.

> [!question]- What is Patch Tuesday?
> On the 2nd Tuesday of the month Microsoft publishes its regular security updates.

## Consoles (Win + R)
> [!question]- Which Win+R command opens: computer name/domain/RDP, network adapters, Device Manager, Disk Management?
> `sysdm.cpl`, `ncpa.cpl`, `devmgmt.msc`, `diskmgmt.msc`.

> [!question]- Which Win+R command opens: DHCP, DNS, AD Users and Computers, Group Policy Management?
> `dhcpmgmt.msc`, `dnsmgmt.msc`, `dsa.msc`, `gpmc.msc`.

> [!question]- Which Win+R command opens: Print Management, Windows Server Backup, firewall, Remote Desktop client?
> `printmanagement.msc`, `wbadmin.msc`, `wf.msc`, `mstsc`.

## Method & documentation
> [!question]- What are the 6 steps of IPERKA?
> Inform, Plan, Decide, Realise, Control, Evaluate (Informieren, Planen, Entscheiden, Realisieren, Kontrollieren, Auswerten). A checklist belongs to "Plan".

> [!question]- In which order do you build a Windows domain infrastructure, and why?
> Network → names (DNS) → domain (AD) → users & permissions. Each step needs the previous one.

> [!question]- What belongs in operations documentation (Betriebsdokumentation)?
> System overview (servers, IPs, roles), services and their dependencies, permission concept, patch level, monitoring thresholds, emergency and recovery procedure, change log.

> [!question]- Name 3 good habits that prevent mistakes when you configure servers.
> Read exactly (one letter like Home/Homes breaks it), check the host name before running a command, test after every step, take a snapshot before big changes, and update the documentation as you go.
