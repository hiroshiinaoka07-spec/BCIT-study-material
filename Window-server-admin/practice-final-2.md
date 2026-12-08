# ACIT 3420 — Windows Server Administration — Practice Final Exam 2

**Suggested time:** 2 hours.
**Format:** Part A — 50 multiple choice (1 mark each). Part B — 12 multi-select (2 marks each, all-or-nothing). Part C — 7 short answer / scenario (5 marks each). **Total: 109 marks.**
**Scope:** the whole course, Weeks 1–15: lectures, labs, handouts, lab videos and discussion questions. It's asked from different angles than Practice Final 1. Lab environment: `Adatum.com`, DC **CA-VAN-SVR1** (`192.168.239.1`), second DC **CA-VAN-SVR2**, child DC **CA-VAN-SVR3** (`bby.adatum.com`), tree / secondary DNS **CA-VAN-SVR4** (`indy.com`), file server **CA-VAN-SVR6**, storage server **CA-VAN-SVR7**, client **CA-VAN-CLIENT1**.

Do it closed-book. The answer keys are at the bottom, hidden, and each answer is tagged with its course topic.

---

## Part A — Multiple Choice (choose ONE)

### Platform, installation and accounts (Weeks 1–2)

**A1.** In VMware Workstation, which network mode puts a VM directly on the host's physical LAN, with its own IP from that LAN's DHCP server?

- A) NAT (VMnet8)
- B) Host-only (VMnet1)
- C) Bridged (VMnet0)
- D) Custom host-only (VMnet9)

**A2.** A new VM shows "no operating system" and tries to **PXE boot** right after you attach the Windows ISO. What happened?

- A) The ISO is corrupt
- B) You didn't press a key at "Press any key to boot from CD or DVD", so the firmware fell through to network boot
- C) The VM needs a TPM
- D) The VM's disk is formatted with ReFS

**A3.** Where does Lab 1A tell you to store your VM files?

- A) In your OneDrive folder, so they're backed up
- B) In a dedicated local folder, not OneDrive, because syncing slows down or corrupts the virtual disks
- C) On a USB flash drive
- D) In `C:\Windows\System32`

**A4.** A server runs **Windows Server 2012** (not R2). You want it on Windows Server 2022. What is the supported approach?

- A) An in-place upgrade directly to 2022
- B) Upgrade in steps (for example to 2016, then to 2019 or 2022), or migrate the roles to a new 2022 server
- C) Convert it with `DISM /Set-Edition`
- D) Raise the domain functional level first, and the OS upgrades automatically

**A5.** What is Microsoft's best-practice way to move a **domain controller** to a newer Windows Server version?

- A) An in-place upgrade during business hours
- B) Back up `ntds.dit`, reinstall the OS, and restore the file
- C) Add a new DC running the new version, let it replicate, transfer the FSMO roles, then demote the old DC
- D) Seize all the FSMO roles onto a member server

**A6.** Which statement about **ReFS** is true?

- A) It supports EFS encryption and disk quotas
- B) It can be used as the boot volume
- C) It uses checksums and integrity streams and can repair corruption automatically when it sits on a Storage Spaces mirror
- D) It needs `chkdsk` to run offline to repair corruption

**A7.** What does **Azure Arc** do for an on-premises Windows Server?

- A) Migrates the server into an Azure VM
- B) Projects the server into Azure as an Arc-enabled server, so Azure can manage it (policy, monitoring, updates, hotpatch, pay-as-you-go licensing) while it stays on-premises
- C) Replaces Active Directory with Microsoft Entra ID
- D) Provides a site-to-site VPN to Azure

**A8.** What does a **Shielded VM** protect against?

- A) Ransomware inside the guest OS
- B) A malicious or compromised Hyper-V fabric administrator stealing or tampering with the VM. It's BitLocker-encrypted with a vTPM and only starts on hosts the Host Guardian Service has attested as healthy
- C) Network attacks from other VMs on the same virtual switch
- D) Running out of host memory

**A9.** Which statement about **Standard vs Datacenter** is correct?

- A) Datacenter supports more RAM and more CPU sockets than Standard
- B) Only Datacenter can be a domain controller
- C) The scalability limits are the same. The key differences are virtualization rights (2 VMs vs unlimited) and Datacenter-only features such as S2D
- D) Standard doesn't need CALs

**A10.** A small legal firm has 20 staff and one server, and doesn't want to buy CALs. Which edition fits?

- A) Datacenter
- B) Standard
- C) Essentials (up to 25 users / 50 devices, no CALs needed)
- D) Hyper-V Server

**A11.** On a Server Core installation, which **`sconfig`** option sets a static IP address and DNS server?

- A) 1 — Domain/workgroup
- B) 2 — Computer name
- C) 7 — Remote Desktop
- D) 8 — Network settings

**A12.** In the PsTools lab video, which command shows the **machine SID**?

- A) `whoami /groups`
- B) `psgetsid`
- C) `ipconfig /all`
- D) `sysprep /generalize`

**A13.** What is the **krbtgt** account?

- A) The account that runs the DNS service
- B) The disabled built-in domain account whose password hash signs Kerberos tickets (TGTs)
- C) The default account for joining computers to the domain
- D) A local account on every member server

**A14.** You are signed in to **CA-VAN-SVR1**, a domain controller. Which command creates a **domain** user?

- A) `net user student1 P@ssw0rd /add`
- B) `net user student1 P@ssw0rd /add /domain`
- C) `net localgroup Users student1 /add`
- D) `New-LocalUser student1`

### Active Directory Domain Services (Weeks 3–4)

**A15.** You suspect AD replication problems between CA-VAN-SVR1 and CA-VAN-SVR2. Which command should you run **first** for an overview?

- A) `repadmin /replsummary`
- B) `ntdsutil` → `metadata cleanup`
- C) `dcdiag /fix`
- D) `sysprep /generalize`

**A16.** CA-VAN-SVR2 died and will never come back. It held the RID Master role. Which tool can **seize** the role onto CA-VAN-SVR1?

- A) `repadmin /syncall`
- B) `ntdsutil` → `roles` → `seize RID master`
- C) `dcdiag /test:fsmocheck`
- D) `netdom query fsmo`

**A17.** On a **Server Core** installation, which pair of PowerShell commands deploys the first DC of a new forest?

- A) `Install-WindowsFeature DNS` then `Add-DnsServerPrimaryZone`
- B) `Install-WindowsFeature AD-Domain-Services` then `Install-ADDSForest`
- C) `Install-ADDSDomainController` then `Install-WindowsFeature AD-Domain-Services`
- D) `dcpromo /unattend` only

**A18.** What is the **DSRM password** you set during promotion used for?

- A) Logging on as the domain Administrator
- B) Booting the DC into Directory Services Restore Mode to repair or restore AD
- C) Encrypting the SYSVOL share
- D) Authorizing DHCP

**A19.** `adatum.com` and `indy.com` are in **one forest**. What is `indy.com` in relation to `adatum.com`?

- A) A child domain
- B) A separate tree in the same forest (a different namespace)
- C) An OU
- D) A site

**A20.** In a **multi-domain** forest where **not every DC is a GC**, where should the **Infrastructure Master** not be placed?

- A) On a DC that is also a global catalog
- B) On the PDC Emulator
- C) On a DC in the forest root domain
- D) On a Server Core DC

**A21.** All DCs in a domain run Windows Server 2022. What is the **highest** domain functional level you can choose?

- A) Windows Server 2022
- B) Windows Server 2019
- C) Windows Server 2016
- D) Windows Server 2025

**A22.** After the DC was restored from an old snapshot, Client1 shows *"The trust relationship between this workstation and the primary domain failed."* What fix did the lab video use?

- A) Raise the domain functional level
- B) Move the client into a workgroup, restart, then rejoin the domain (or run `Test-ComputerSecureChannel -Repair`)
- C) Run `sysprep /generalize` on the DC
- D) Add the client to Domain Admins

**A23.** A regular domain user has joined 10 computers to the domain. The 11th join fails. Why?

- A) The forest functional level is too low
- B) `ms-DS-MachineAccountQuota` defaults to 10. Pre-stage the computer account or use an admin account
- C) The user's password expired
- D) Only Enterprise Admins can join computers

**A24.** You want a branch technician (not a Domain Admin) to finish installing an **RODC** later. What do you do first in ADUC?

- A) Right-click Domain Controllers → **Pre-create Read-only Domain Controller account**, naming the site and the delegated administrator
- B) Add the technician to Domain Admins temporarily
- C) Seize the PDC Emulator to the branch server
- D) Run `djoin /provision` for the RODC

**A25.** Where is the **membership** of a Universal group stored, which is why changes to it cause extra replication?

- A) In SYSVOL
- B) In the global catalog
- C) Only on the PDC Emulator
- D) In the local SAM of each server

**A26.** In an **offline domain join**, which command runs on the **target computer** (the one that can't reach a DC)?

- A) `djoin /provision /domain adatum.com /machine BRANCH-PC1 /savefile C:\odjblob`
- B) `djoin /requestodj /loadfile C:\odjblob /windowspath %windir% /localos`
- C) `Add-Computer -DomainName adatum.com`
- D) `netdom join BRANCH-PC1 /domain:adatum.com`

### Hyper-V (Week 5)

**A27.** Which kind of hypervisor is **Hyper-V**, even when you add it as a role on Windows Server?

- A) Type 1. After installation the hypervisor loads beneath Windows, and Windows becomes the parent partition
- B) Type 2, because you install it inside Windows
- C) A container runtime
- D) Type 3

**A28.** Which virtual switch lets VMs reach **the physical network** as well as the host?

- A) Private
- B) Internal
- C) External
- D) Isolated

**A29.** What is the maximum size of a **VHDX** file, compared with a VHD?

- A) VHDX 2 TB; VHD 64 TB
- B) VHDX 64 TB; VHD about 2 TB
- C) Both 2 TB
- D) Both unlimited

**A30.** A **differencing** disk's parent VHDX is modified. What happens to the differencing disk?

- A) Nothing. It updates automatically
- B) It becomes invalid, because it only records changes against the parent as it was
- C) It merges into the parent
- D) It converts into a fixed disk

**A31.** You want to run Hyper-V **inside** a Hyper-V VM (nested virtualization). Which set of steps is right?

- A) Turn on dynamic memory and start the VM
- B) With the VM off, run `Set-VMProcessor -ExposeVirtualizationExtensions $true`, give it static memory (at least 4 GB), and turn on MAC address spoofing for networking
- C) Convert it to a Gen 1 VM
- D) Attach it to a Private switch

### Storage (Week 6)

**A32.** What is the **minimum number of disks** for a **parity** virtual disk in a storage pool?

- A) 1
- B) 2
- C) 3
- D) 5

**A33.** A 60 GB virtual disk in a storage pool uses only 7.56 MB of pool space right after creation. Which provisioning type is it?

- A) Fixed
- B) Thin
- C) Tiered
- D) Simple

**A34.** Why isn't a **NAS** suitable for an Exchange database?

- A) A NAS can't be shared
- B) A NAS provides file-level storage over SMB/NFS, and Exchange supports only block-level storage
- C) A NAS needs Fibre Channel
- D) A NAS is always slower than a USB disk

**A35.** Which `diskpart` command wipes a disk's partition information so the disk can be added to a storage pool?

- A) `format fs=ntfs quick`
- B) `clean`
- C) `active`
- D) `assign letter=Z`

**A36.** Which RAID level stripes data across disks with **no fault tolerance**?

- A) RAID 0
- B) RAID 1
- C) RAID 5
- D) RAID 6

### IP addressing and file sharing (Week 7)

**A37.** A Windows client shows the address `169.254.12.7`. What does that mean?

- A) It received a public address from the ISP
- B) It's an APIPA address. The client couldn't get a lease from a DHCP server
- C) It has a DHCP reservation
- D) It's an IPv6 link-local address

**A38.** How many **usable host addresses** are there in a `/26` subnet (outside of AWS)?

- A) 64
- B) 62
- C) 30
- D) 126

**A39.** Which IPv6 transition technology tunnels IPv6 inside **UDP** so it works behind one or more IPv4 NAT devices?

- A) 6to4
- B) ISATAP
- C) Teredo
- D) Dual stack

**A40.** Which NTFS basic permission lets a user **delete** files but **not** change permissions?

- A) Read & Execute
- B) Write
- C) Modify
- D) Full Control

**A41.** A user has an **inherited Deny Write** on a folder from its parent, and an **explicit Allow Write** set directly on the folder. Can they write?

- A) No. Deny always wins
- B) Yes. An explicit Allow beats an inherited Deny
- C) Only over the network
- D) Only if they are the owner

**A42.** You **move** a file from `D:\Sales` to `D:\Archive` on the **same NTFS volume**. What happens to its permissions?

- A) It inherits the permissions of `D:\Archive`
- B) It keeps its original permissions
- C) All permissions are removed
- D) Everyone gets Full Control

### DNS (Week 9)

**A43.** Which records does a **stub zone** hold?

- A) Every record in the zone, read-only
- B) Only the SOA, NS and glue A records needed to locate the zone's name servers
- C) Only PTR records
- D) Only MX records

**A44.** In `_msdcs.Adatum.com`, which SRV record points clients to port **88**?

- A) `_ldap`
- B) `_gc`
- C) `_kerberos`
- D) `_kpasswd`

**A45.** A site has two DCs, and each one lists only `127.0.0.1` as its DNS server. Replication between them keeps failing. Which of the "9 Windows DNS mistakes" is this?

- A) Forwarding loop
- B) Lonely island. Once a second DC exists, each DC should point at another DC first
- C) No reverse lookup zone
- D) Zone transfers open to everyone

### DHCP (Week 10)

**A46.** You try to authorize a new DHCP server and get **error 20079**, with "use the following user's credentials" greyed out. What is the fix?

- A) Activate the scope
- B) Sign in as the domain administrator (Enterprise Admin), for example `Adatum\Administrator`, and authorize again
- C) Restart the DNS Server service
- D) Raise the forest functional level

**A47.** In a DHCP **failover** relationship, what does the **MCLT** (Maximum Client Lead Time) setting control?

- A) The lease duration given to clients
- B) How long a surviving partner waits before it takes over the whole scope
- C) The firewall port the partners use
- D) The password that checks failover messages

### Group Policy and security (Weeks 11–12)

**A48.** The Lab OU has **Block Inheritance** set. A GPO linked to the domain is **Enforced**. Does the domain GPO apply to users in the Lab OU?

- A) No. Block Inheritance stops every parent GPO
- B) Yes. Enforced GPOs can't be blocked
- C) Only computer settings apply
- D) Only if loopback processing is enabled

**A49.** Adatum has several DCs. You want every admin to see the new Microsoft Office settings in the Group Policy editor. Where should you copy the Office `.admx` and `.adml` files?

- A) `C:\Windows\PolicyDefinitions` on one admin workstation only
- B) The Central Store: `\\adatum.com\SYSVOL\adatum.com\Policies\PolicyDefinitions` (with `.adml` files in `en-US`)
- C) `C:\Windows\System32\GroupPolicy\DataStore`
- D) The NETLOGON share

### Remote access (VPN)

**A50.** Remote users in hotels can't connect, because the hotel firewalls allow only web traffic. Which VPN protocol is the best choice?

- A) PPTP (TCP 1723 + GRE)
- B) L2TP/IPsec (UDP 500/4500/1701)
- C) SSTP (TCP 443)
- D) IKEv2 (UDP 500/4500)

---

## Part B — Multi-Select (choose ALL that apply; 2 marks, all-or-nothing)

**B1.** Which are Hyper-V capabilities introduced in Windows Server 2016 or later?

- A) PowerShell Direct (host → VM)
- B) Nested virtualization
- C) Shielded VMs with the Host Guardian Service
- D) Linux Secure Boot for Generation 2 VMs
- E) PowerShell Direct from one VM to another VM

**B2.** Which tasks need **Enterprise Admin** rights (not just Domain Admin)?

- A) Authorizing a DHCP server in AD
- B) Creating the child domain `bby.adatum.com`
- C) Transferring the Domain Naming Master role
- D) Resetting a user's password in your own domain
- E) Creating an OU in your own domain

**B3.** Which statements about the **global catalog** are true?

- A) It holds a partial attribute set of every object in the forest
- B) Clients query it on TCP port 3268
- C) It holds a full, writable copy of every domain in the forest
- D) The first DC in a new forest is automatically a GC
- E) Only one GC is allowed per forest

**B4.** Which statements about Windows accounts are true?

- A) The built-in Guest account is disabled by default
- B) The built-in Administrator account can't be deleted
- C) A domain controller has local SAM user accounts just like a member server
- D) By default, any authenticated domain user can join up to 10 computers to the domain
- E) Enterprise Admins exists in every domain of the forest

**B5.** Which statements about DHCP are true?

- A) A reservation always gives the same IP to one MAC address
- B) Excluded addresses are never handed out from the scope
- C) A scope hands out addresses as soon as it's created, even if you never activate it
- D) A relay agent forwards the client's broadcast to the DHCP server as unicast
- E) DHCP failover partners talk over TCP 647

**B6.** Which records appear in a **forward** lookup zone?

- A) A
- B) AAAA
- C) PTR
- D) SRV
- E) MX

**B7.** Which tools work with **security templates** (`.inf` files)?

- A) `secedit`
- B) The Security Configuration and Analysis snap-in
- C) GPMC: **Security Settings → Import Policy**
- D) `repadmin`
- E) `djoin`

**B8.** Which statements about **User Rights Assignment** are true?

- A) Defining a user right in a GPO replaces the whole list. It doesn't add to it
- B) On a domain controller, *Allow log on through Remote Desktop Services* defaults to Administrators only
- C) Domain Users can log on locally to a domain controller by default
- D) It is under Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies
- E) It is under User Configuration → Policies → Windows Settings

**B9.** A client on the **same subnet** as the DHCP server gets `169.254.x.x`. Which are possible causes?

- A) The DHCP server isn't authorized in AD
- B) The scope was never activated
- C) The scope ran out of free addresses
- D) The lease duration is 8 days
- E) DNS scavenging is turned off

**B10.** Which statements about **block-level** storage are true?

- A) iSCSI and Fibre Channel provide block-level storage
- B) The server formats the LUN with its own file system (NTFS, ReFS)
- C) SMB and NFS are block-level protocols
- D) It is supported for SQL Server and Exchange databases
- E) It is simpler to manage than a NAS

**B11.** (Week 15 discussion) Which measures help ensure **high availability** in a virtualized infrastructure?

- A) Failover clustering of Hyper-V hosts with shared storage (CSV, SAN or S2D)
- B) Live migration for planned host maintenance
- C) Hyper-V Replica or Azure Site Recovery for disaster recovery
- D) Running both domain controllers on the same host to keep them close together
- E) Using checkpoints instead of backups

**B12.** Which statements about Group Policy and its defaults are true?

- A) Member servers and clients refresh Group Policy every 90 minutes plus a random 0–30 minutes
- B) Domain controllers refresh Group Policy every 5 minutes
- C) Folder redirection and software installation apply only at logon or startup
- D) A password policy in a GPO linked to an OU changes the password rules for domain accounts in that OU
- E) The default Kerberos maximum clock skew is 5 minutes

---

## Part C — Short Answer (5 marks each)

**C1. Upgrade plan.** Adatum has (1) **CA-VAN-SVR1**, a Windows Server 2016 DC holding every FSMO role, and (2) **CA-VAN-SVR6**, a Windows Server 2012 R2 **Standard** file server. Both must move to Windows Server 2025.
(a) Give the steps for the DC, from start to finish (2.5).
(b) Can the file server be upgraded in place to 2025 Standard? To 2025 Datacenter? What else must match (1.5)?
(c) Name one tool or method that moves file shares to a new server instead of upgrading in place (1).

**C2. Edition and licensing.** A Hyper-V host has 16 cores and must run **8 Windows Server VMs**. Later the company wants three of these hosts to pool their local disks into one highly available storage system.
(a) How many Standard licenses would cover 8 VMs on this host? Explain (1.5).
(b) Which edition would you recommend for this host, and why (1.5)?
(c) Which storage feature is the company describing, and which edition does it need (1)?
(d) Name two Windows Server 2022/2025 features related to hybrid cloud or Azure (1).

**C3. RODC at a branch.** The Burnaby branch has an unlocked server room and a slow WAN link.
(a) Give three reasons an RODC suits this branch (1.5).
(b) Describe the **staged (two-step)** RODC deployment (1.5).
(c) Configure the Password Replication Policy so branch staff can log on during a WAN outage. What happens to admin passwords (1)?
(d) The RODC is stolen. What do you do (1)?

**C4. Effective permissions.** The folder `D:\Projects` on CA-VAN-SVR6 is shared as `Projects`.

| Group | Share permission | NTFS permission |
| --- | --- | --- |
| G_Engineers | Change | Modify |
| G_Managers | Full Control | Read |
| G_Interns | Read | Modify |

Ann is in G_Engineers and G_Managers. Cat is in G_Interns only.
(a) What is Ann's effective access over the network, and locally at the server? Show your reasoning (2).
(b) What is Cat's effective access over the network, and locally (1.5)?
(c) Ann needs to be able to **change the folder's permissions**. Which NTFS permission does she need, and what two abilities does it add on top of Modify (1.5)?

**C5. Group Policy (Week 12 lab).** Users test1 (Finance OU) and test2 (Lab OU) sign in to the same client. A GPO **Set Desktop Wallpaper** (User Configuration) is linked only to the Finance OU, and the wallpaper path is `\\CA-VAN-Svr1\Dep_Wallpaper$\Finance.jpg`.
(a) Who gets the wallpaper, and why? What changes if the GPO is also linked to `Adatum.com` (1)?
(b) Explain the processing order LSDOU, and how **Enforced** and **Block Inheritance** change it (1.5).
(c) test1 doesn't get the wallpaper even though the GPO is linked. Give three things to check, with commands (1.5).
(d) In the optional folder-redirection lab, why does `gpupdate /force` ask to log the user off? And why does an administrator get "access denied" when opening a user's redirected Documents folder on the server (1)?

**C6. Troubleshooting.** For each problem, give the most likely cause and the fix (1 mark each).
(a) A secondary DNS zone on CA-VAN-SVR4 shows *"Zone not loaded by DNS server."*
(b) Users get Kerberos errors on a DC VM that was just restored from an old snapshot, and its clock is 12 minutes off.
(c) The Hyper-V role won't install on CA-VAN-SVR6, which is a VMware VM.
(d) In the share lab, student S1 can see student S2's folder in `\\ca-van-svr6\Assignment`.
(e) A new storage pool wizard shows no disks in the Primordial pool, even though five new disks were added.

**C7. Child domain and tree (Lab 2B).** You add **CA-VAN-SVR3** as the child domain `bby.adatum.com` and **CA-VAN-SVR4** as the new tree `indy.com`. You also add **CA-VAN-SVR2** as a second DC in `adatum.com`.
(a) Give three prerequisites for promoting Svr3 as the bby child DC (1.5).
(b) A user account is created on **Svr2**. Is it visible in ADUC on Svr1? On Svr3? Explain (1).
(c) After the tree is built, adatum.com users can't ping `indy.com`. Give the fix (1).
(d) How many FSMO role holders does this three-domain forest have in total, and how many PDC Emulators? Show the calculation (1.5).

---

<details>
<summary><strong>Answer Key — Part A (click to expand)</strong></summary>

| Q | Ans | Topic | Why |
| - | --- | --- | --- |
| A1 | **C** | Wk 1 VMware networking | **Bridged** = on the host's LAN with its own IP (Hyper-V equivalent: External). NAT shares the host's IP. Host-only (VMnet1/VMnet9) is private with the host. |
| A2 | **B** | Wk 1 Lab 1A | Missed "press any key", so the firmware tried PXE. Restart and press a key. |
| A3 | **B** | Wk 1 Lab 1A | A dedicated local folder. OneDrive syncing slows down or corrupts the VMDKs. |
| A4 | **B** | SG upgrade | 2008, 2008 R2 and **2012** have no direct path to 2019/2022. (2025 accepts **2012 R2**, but not 2012.) |
| A5 | **C** | SG upgrade | New DC → replicate → **transfer FSMO** → demote the old DC → raise the functional levels. |
| A6 | **C** | SG features | ReFS: checksums, integrity streams, auto-repair. It can't boot, and it has no EFS, quotas or compression. |
| A7 | **B** | SG features | Arc is the connector. The server **stays where it is**. |
| A8 | **B** | SG features / Wk 5 | Gen 2 + vTPM + BitLocker, attested by **HGS**. A stolen VHDX won't run elsewhere. |
| A9 | **C** | SG editions | Same limits (64 sockets, 48 TB). The differences are VM rights and Datacenter-only features. |
| A10 | **C** | Wk 2 discussion bonus | Essentials: **25 users / 50 devices**, single CPU, no CALs. Over 25 users → Standard + CALs. |
| A11 | **D** | Wk 2 Server Core video | sconfig **8** = network settings (static IP, DNS). 1 = domain, 2 = name, 4 = remote management, 7 = RDP. |
| A12 | **B** | Wk 2 PsTools video | `psgetsid` (Sysinternals) shows the machine SID. `psgetsid <user>` and `whoami /user` show account SIDs. |
| A13 | **B** | SG accounts | krbtgt (RID 502) is the KDC account. Reset it twice after a compromise. |
| A14 | **B** | SG CLI | A DC has no local SAM for ordinary users. Use `/domain`, ADUC or `New-ADUser`. |
| A15 | **A** | SG CLI / repadmin handout | `/replsummary` → `/queue` → `/showrepl` → `/syncall` → `/kcc` → `/replicate`. |
| A16 | **B** | SG CLI | `ntdsutil` → `roles` → `connections` → `connect to server CA-VAN-SVR1` → `quit` → `seize RID master`. Then do metadata cleanup. |
| A17 | **B** | SG deploy AD DS | Install the role, then `Install-ADDSForest`. There's no GUI wizard on Core. |
| A18 | **B** | Wk 3 Lab 2A | **DSRM** = the local admin password for booting the DC into Directory Services Restore Mode (authoritative restore, repair, forced demotion). |
| A19 | **B** | SG trees and forests | A different namespace in the same forest = a **tree**. `bby.adatum.com` = a child. |
| A20 | **A** | SG FSMO | A GC already holds cross-domain data, so the IM would never see anything to update. It's fine if every DC is a GC. |
| A21 | **C** | SG functional levels | **2016** (WinThreshold, version 7) is the highest level for 2016/2019/2022 DCs. There's no 2019 or 2022 level. |
| A22 | **B** | Wk 4 trust video | The computer account password no longer matches AD's copy. Workgroup → restart → rejoin, or `Test-ComputerSecureChannel -Repair -Credential ADATUM\Administrator`. |
| A23 | **B** | Wk 4 AD DS Issues slides | `ms-DS-MachineAccountQuota` = **10** (visible in ADSI Edit). |
| A24 | **A** | SG RODC | Staged install: **pre-create the account**, then the delegated admin promotes the server, and it attaches to that account. |
| A25 | **B** | SG groups | Universal membership is in the **GC**. Keep it static by nesting globals inside it. |
| A26 | **B** | SG djoin | `/requestodj` runs on the target, then reboot. `/provision` runs where a DC is reachable. |
| A27 | **A** | SG Hyper-V | **Type 1**. The original Windows install becomes the parent (root) partition. |
| A28 | **C** | SG switches | External = VMs + host + physical network. |
| A29 | **B** | Wk 5 Hyper-V | **VHDX 64 TB**, 4 KB sectors, log-based corruption protection. VHD 2 TB. The instructor's advice: use VHDX, fixed size in production. |
| A30 | **B** | Wk 5 Hyper-V | A child disk records changes against a read-only parent. If the parent changes, the child is **invalid**. Avoid long chains. |
| A31 | **B** | Wk 5 nested handout | VM off → `ExposeVirtualizationExtensions $true` → **static memory, at least 4 GB** → **MAC spoofing** (or NAT) for the inner VMs. |
| A32 | **C** | SG storage pool | Parity 3. Two-way mirror 2, three-way mirror 5, dual parity 7. |
| A33 | **B** | Wk 6 lab video | **Thin** allocates on write (the lecture demo). Fixed reserves everything. |
| A34 | **B** | SG block vs file | NAS = file-level. Exchange supports **block-level only**, and NAS isn't supported for SQL databases either. |
| A35 | **B** | Wk 6 diskpart handout | `select disk n` → `clean` wipes the partition info, so the disk shows in Primordial. |
| A36 | **A** | SG RAID | RAID 0 = striping, 0 failures tolerated, 100% capacity. |
| A37 | **B** | SG IP | 169.254.0.0/16 = **APIPA**, meaning DHCP failed. |
| A38 | **B** | Wk 7 subnetting | 2^6 − 2 = **62**. |
| A39 | **C** | Wk 7 IPv6 slides | **Teredo** = IPv6 in UDP (port 3544), traverses NAT. **6to4** needs a public IPv4 address. **ISATAP** treats the IPv4 intranet as one IPv6 link. |
| A40 | **C** | SG NTFS | Modify = read, write, execute, **delete**. |
| A41 | **B** | SG NTFS | Explicit Deny > **explicit Allow** > inherited Deny > inherited Allow. |
| A42 | **B** | Wk 7 permissions | A move within the **same volume keeps** the permissions. A copy, or a move to another volume, inherits the destination's permissions. |
| A43 | **B** | SG DNS zones | Stub = SOA, NS, glue A. It isn't authoritative. |
| A44 | **C** | Wk 9 SRV screenshot | `_kerberos` 88 (TCP/UDP), `_kpasswd` 464, `_ldap` 389, `_gc` 3268. |
| A45 | **B** | Wk 9 DNS mistakes article | **Lonely island.** The first DC points at itself, but once a second DC exists, each DC should point at another DC first. |
| A46 | **B** | Wk 10 DHCP lab | Authorization needs **Enterprise Admin**. Sign in as `Adatum\Administrator`. |
| A47 | **B** | Wk 10 failover slide | MCLT = when the partner takes over the scope. The auto state switchover interval = how long before the partner is treated as down. Shared secret = message check. TCP 647 = the port. |
| A48 | **B** | SG GPO | **Enforced beats Block Inheritance.** |
| A49 | **B** | Wk 12 Office ADMX handout | With several DCs, use the **Central Store** in SYSVOL so every admin sees the same templates. With one DC and no Central Store, `C:\Windows\PolicyDefinitions` works. |
| A50 | **C** | SG VPN | **SSTP** uses TCP 443 and passes HTTPS-only firewalls. IKEv2 reconnects automatically when the network changes. Avoid PPTP. |

</details>

<details>
<summary><strong>Answer Key — Part B (click to expand)</strong></summary>

| Q | Ans | Topic | Why |
| - | --- | --- | --- |
| B1 | **A, B, C, D** | Wk 5 Hyper-V | All four are 2016+ features. PowerShell Direct goes **host → VM only**. |
| B2 | **A, B, C** | SG accounts / Lab 2B | Authorizing DHCP (error 20079 otherwise), creating a child domain, and the forest-wide Domain Naming Master. |
| B3 | **A, B, D** | SG GC | A GC is a partial, **read-only** replica. Recommend at least 2, ideally one per site. |
| B4 | **A, B, D** | SG accounts | DCs have **no local SAM** for ordinary users. Enterprise Admins exists **only in the forest root**. |
| B5 | **A, B, D, E** | SG DHCP | A scope does nothing until it is **activated**. |
| B6 | **A, B, D, E** | SG DNS records | **PTR** lives in the reverse zone. |
| B7 | **A, B, C** | SG security templates | `secedit`, Security Configuration and Analysis, and GPO **Import Policy** (plus the Security Templates snap-in for editing). |
| B8 | **A, B, D** | SG user rights | Domain Users **can't** log on locally to DCs by default. User rights are a Computer Configuration setting. |
| B9 | **A, B, C** | SG DHCP troubleshooting | Not authorized, not activated, or pool exhausted. If the client were on another subnet, a missing relay would be the fourth cause. |
| B10 | **A, B, D** | SG block vs file | SMB and NFS are **file-level**. Block storage is **more complex** (LUNs, RAID, MPIO, the iSCSI/FC network). |
| B11 | **A, B, C** | Wk 15 discussion | Also: redundant NICs/paths, anti-affinity so paired VMs (two DCs) run on **different** hosts, and N+1 capacity. **Checkpoints aren't backups.** |
| B12 | **A, B, C, E** | Wk 12 GPO | Domain password, lockout and Kerberos policy come **only from domain-level GPOs**. An OU-linked password policy affects only local accounts (use FGPP instead). |

</details>

<details>
<summary><strong>Answer Key — Part C (click to expand)</strong></summary>

**C1 (5). Upgrade plan.**
- (a) (2.5) Check health (`dcdiag /v`, `repadmin /replsummary`) and back up the system state. Build a new **2025** server with a static IP and DNS pointing at an existing DC. `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`, then promote it as an additional DC with DNS + GC (`Install-ADDSDomainController`; adprep runs automatically). Verify replication. **Transfer all five FSMO roles** (`Move-ADDirectoryServerOperationMasterRole -Identity NEWDC -OperationMasterRole 0,1,2,3,4`). Repoint client and DHCP DNS settings, and move the forest root PDC's NTP configuration. **Demote** Svr1 (`Uninstall-ADDSDomainController`). When every DC runs 2025, raise the DFL/FFL if you need the new features.
- (b) (1.5) **Yes** to both. 2025 accepts in-place upgrades from **2012 R2**, 2016, 2019 and 2022, and Standard → Standard or Datacenter (never down an edition). It must be **x64**, the **language** must match, and the install option stays the same. Mount the ISO → `setup.exe` → "Keep files, settings, and apps."
- (c) (1) **Storage Migration Service** (through Windows Admin Center). Robocopy plus recreating the shares, or the Windows Server Migration Tools, also earn the mark.

**C2 (5). Licensing.**
- (a) (1.5) Each fully licensed 16-core **Standard** set allows **2 VMs**, and licenses stack: 8 ÷ 2 = **4 sets**.
- (b) (1.5) **Datacenter**: **unlimited VMs**, usually cheaper past about 10–12 VMs, and needed for S2D, Shielded VMs and SDN. The scalability limits are identical, so licensing and features decide.
- (c) (1) **Storage Spaces Direct**: the local disks of 2–16 cluster nodes pooled together. Needs **Datacenter** and a failover cluster.
- (d) (1, any two) Azure Arc, hotpatching, pay-as-you-go, Azure Backup, Azure File Sync, Azure Site Recovery, Azure Network Adapter, Windows Admin Center, SMB over QUIC, Entra Connect.

**C3 (5). RODC.**
- (a) (1.5, any three) Read-only database (a stolen RODC can't push changes); one-way inbound replication (less WAN traffic, local logons); the PRP limits which passwords are exposed; administrator role separation (a local tech can manage it without being a Domain Admin).
- (b) (1.5) A Domain Admin opens **ADUC** → right-click **Domain Controllers** → **Pre-create Read-only Domain Controller account** → name, **site**, **delegated administrator**, optionally the PRP. The branch tech installs AD DS and promotes the server, attaching to that account. The tech needs no Domain Admin rights.
- (c) (1) Add branch users and their computers (a group such as `G_Burnaby_Staff`) to the **Allowed RODC Password Replication Group**, or the RODC's PRP tab, and pre-populate their passwords. Admin accounts are in the **Denied** group, so they're never cached. Deny wins.
- (d) (1) Delete the RODC's computer account in ADUC and choose to **reset the passwords of every account cached on it**. Then clean up its metadata. Nothing can be written back into AD from the stolen RODC.

**C4 (5). Effective permissions.**
- (a) (2) Ann's share = Change + Full Control = **Full Control**. Her NTFS = Modify + Read = **Modify** (cumulative). **Network** = the most restrictive of the two = **Modify**. **Locally** (NTFS only) = **Modify**.
- (b) (1.5) Cat's share = Read, NTFS = Modify. **Network = Read**. **Local = Modify**.
- (c) (1.5) **Full Control**. It adds **Change permissions** and **Take ownership** (and Delete subfolders and files). Grant it only to owners or admins.

**C5 (5). Group Policy.**
- (a) (1) **test1 only**, because User Configuration follows the **user's OU** and test2 is in Lab. Linking the GPO to the **domain** puts every user in scope, so **test2 gets it too**.
- (b) (1.5) **LSDOU**: Local → Site → Domain → OU (parent, then child). The last GPO applied wins conflicts. On one container, link order 1 has the highest precedence. **Block Inheritance** on an OU stops parent GPOs, **except Enforced** ones. **Enforced** can't be blocked and wins over conflicting lower GPOs.
- (c) (1.5, any three) `gpupdate /force` then `gpresult /r /scope:user` (or `/v`): is the GPO *Applied*, or *Filtered/Denied* by security or WMI filtering? Is the link enabled, and is test1 really in Finance? Can the client open the share (Everyone needs Read on `Dep_Wallpaper$`, and the file must exist)? Does the client's DNS point at the DC? Has replication finished (GPMC **Status** tab)? The lab's last-resort fixes are rebooting the DC and client and checking the firewall.
- (d) (1) Folder redirection applies **only at logon**, not on the background refresh, so the user has to log off. **"Grant the user exclusive rights"** removes administrators from the folder's ACL. Clear that box before the policy applies, or take ownership afterwards.

**C6 (5). Troubleshooting.**
- (a) (1) The primary doesn't allow the transfer. On Svr1: zone Properties → **Zone Transfers** → *Only to the following servers* → add Svr4's IP, and add it on the **Notify** tab. Then refresh Svr4.
- (b) (1) Clock skew over Kerberos's **5-minute** limit. Resync the time (`w32tm /resync`), and make sure the forest root PDC Emulator uses a reliable NTP source. Don't restore DCs from snapshots.
- (c) (1) VT-x isn't exposed to the guest. Shut down the VM, tick **Virtualize Intel VT-x/EPT or AMD-V/RVI** in VMware's processor settings, and confirm with `systeminfo`. Also make sure the physical host's own Hyper-V, VBS or Memory Integrity isn't holding the hypervisor.
- (d) (1) Access-based enumeration is off, or an inherited `Users: Read & Execute` entry is still on the folder. **Disable inheritance**, remove the inherited entries, grant S1 Modify on Student1 only, and **enable ABE** on the share.
- (e) (1) The disks were initialized or partitioned (or are under 4 GB, or are LUNs). Run `Clear-Disk` or diskpart `clean`, and leave them uninitialized.

**C7 (5). Child domain and tree.**
- (a) (1.5, any three) A **static IP**, with **DNS pointing at the parent DC (Svr1)**. **Enterprise Admin** credentials (`ADATUM\Administrator`). A **DNS delegation** for `bby` in the adatum.com zone (or let the wizard create it). Choose *Add a new domain to an existing forest → Child Domain*, parent `adatum.com`, name `bby`, with DNS + GC and a **DSRM password**. Svr3 doesn't need to be domain-joined first.
- (b) (1) **Visible on Svr1**: Svr1 and Svr2 are in the same domain, and the domain partition replicates multi-master (force it with `repadmin /replicate`). **Not visible in ADUC on Svr3**: bby has its own domain partition. A forest-wide search finds the user through the GC.
- (c) (1) adatum's DNS doesn't know the indy.com zone. Add a **conditional forwarder** for `indy.com` on Svr1 (pointing to Svr4), and one for `adatum.com` on Svr4. A stub zone, or AD-integrated zones replicated forest-wide, also works.
- (d) (1.5) 2 forest-wide roles + 3 per domain × 3 domains = 2 + 9 = **11 role holders**. **3 PDC Emulators**, one per domain. The forest still has exactly one Schema Master and one Domain Naming Master.

</details>
