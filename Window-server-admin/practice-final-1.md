# ACIT 3420 — Windows Server Administration — Practice Final Exam 1

**Suggested time:** 2 hours.
**Format:** Part A — 50 multiple choice (1 mark each). Part B — 12 multi-select (2 marks each, all-or-nothing). Part C — 7 short answer / scenario (5 marks each). **Total: 109 marks.**
**Scope:** the whole course, Weeks 1–15: lectures, labs, handouts, lab videos and discussion questions, not only the *Final Exam Study Guide*. Lab environment: `Adatum.com`, DC **CA-VAN-SVR1** (`192.168.239.1`), second DC **CA-VAN-SVR2**, child domain `bby.adatum.com`, tree `indy.com`, file server **CA-VAN-SVR6**, storage server **CA-VAN-SVR7**, client **CA-VAN-CLIENT1** (`192.168.239.20`).

The format is a guess, since the course doesn't describe the real exam. Do it closed-book. The answer keys are at the bottom, hidden, and each answer is tagged with its course topic so you can find your weak areas.

---

## Part A — Multiple Choice (choose ONE)

### Platform, installation and accounts (Weeks 1–2)

**A1.** Which of these is a **Type 2** (hosted) hypervisor?

- A) Microsoft Hyper-V
- B) VMware ESXi
- C) VMware Workstation
- D) Hyper-V Server 2019

**A2.** The lab domain runs on the VMware host-only network **VMnet9**. Why does the lab tell you to untick *Use local DHCP service* in the Virtual Network Editor?

- A) Host-only networks can't use DHCP
- B) The lab's own Windows DHCP server will hand out addresses on that network, and VMware's DHCP would compete with it
- C) It gives the VMs Internet access
- D) It's required for bridged networking

**A3.** You install a new Windows Server VM, give it a static IP, and can't ping it from another VM on the same VMnet. What is the most likely cause?

- A) The VM needs a DHCP reservation
- B) Windows Firewall blocks inbound ICMPv4 echo requests by default
- C) Ping only works between domain-joined computers
- D) IPv6 must be disabled first

**A4.** You installed Windows Server 2022 as **Server Core**. Management now wants the full GUI on that server. What do you do?

- A) `Install-WindowsFeature Server-Gui-Shell` and reboot
- B) Run `sconfig` and pick option 13
- C) Reinstall the server with the Desktop Experience option
- D) Do an in-place upgrade to the same version and choose Desktop Experience

**A5.** You want to upgrade a server in place to Windows Server 2025. Which upgrade is **not** supported?

- A) Windows Server 2022 Standard → Windows Server 2025 Standard
- B) Windows Server 2019 Standard → Windows Server 2025 Datacenter
- C) Windows Server 2022 Datacenter → Windows Server 2025 Standard
- D) Windows Server 2016 Datacenter → Windows Server 2025 Datacenter

**A6.** Which statement about **PowerShell Direct** is true?

- A) It needs WinRM and a firewall rule for TCP 5985 on the VM
- B) It runs commands in a VM from its Hyper-V host over the VMBus, with no network connection needed
- C) It lets one VM run commands on another VM on the same host
- D) It only works with Generation 1 VMs

**A7.** On Windows Server 2025, what does an **on-premises** Standard or Datacenter server need before it can use **hotpatching**?

- A) It must be converted to an Azure VM
- B) It must be enabled through Azure Arc
- C) Nothing. Every server receives hotpatches through Windows Update
- D) It must be running Server Core with no roles installed

**A8.** How many virtual OS environments (VMs) does **one** Windows Server Standard license allow on a fully licensed host?

- A) 1
- B) 2
- C) 4
- D) Unlimited

**A9.** The Intro module says servers use **ECC RAM**. Why?

- A) It's cheaper than desktop RAM
- B) It detects and corrects single-bit memory errors
- C) It allows more than 4 GB of RAM on a 32-bit OS
- D) It's required for Secure Boot

**A10.** Your evaluation copy of Windows Server is about to expire in the lab. Which command resets the 180-day evaluation clock?

- A) `slmgr -dlv`
- B) `slmgr -rearm`
- C) `sysprep /oobe`
- D) `SLUI 4`

**A11.** In the SID `S-1-5-21-986110594-2717085484-131591559-500`, what does the final `500` identify?

- A) The domain
- B) The revision level
- C) The RID of the built-in Administrator account
- D) The number of users on the computer

**A12.** You cloned a Windows Server VM. The clone has the same machine SID as the original and won't join the domain properly. What should you have done on the template before you cloned it?

- A) `dcdiag /fix`
- B) `sysprep /generalize /oobe /shutdown`
- C) `ntdsutil` → `metadata cleanup`
- D) `repadmin /kcc`

**A13.** On a member server, which command adds the existing local user `student1` to the local Administrators group?

- A) `net user Administrators student1 /add`
- B) `net localgroup Administrators student1 /add`
- C) `net group "Domain Admins" student1 /add`
- D) `Add-ADGroupMember Administrators student1`

### Active Directory Domain Services (Weeks 3–4)

**A14.** A forest has three domains: `adatum.com`, `bby.adatum.com` and `indy.com`. How many **PDC Emulators** does it have?

- A) 1
- B) 2
- C) 3
- D) One per domain controller

**A15.** Which AD DS partition replicates to **every DC in the forest** and holds sites, subnets and site links?

- A) Domain
- B) Configuration
- C) Application (DomainDnsZones)
- D) SYSVOL

**A16.** What is the course's recommendation for **global catalog** servers?

- A) Exactly one GC per forest, on the Schema Master
- B) At least two GCs for fault tolerance, ideally one in every site
- C) No GC is needed in a single-domain forest
- D) One GC per domain, on the PDC Emulator

**A17.** Which FSMO role hands out **pools of relative IDs** so each DC can create unique SIDs?

- A) PDC Emulator
- B) Infrastructure Master
- C) RID Master
- D) Domain Naming Master

**A18.** You need to **transfer the Schema Master**. Which console do you use, and what do you have to run first?

- A) Active Directory Users and Computers; nothing
- B) Active Directory Domains and Trusts; `adprep /forestprep`
- C) Active Directory Schema snap-in; `regsvr32 schmmgmt.dll`
- D) Active Directory Sites and Services; `repadmin /kcc`

**A19.** When can you raise the **domain functional level** to Windows Server 2016?

- A) As soon as one DC runs Windows Server 2016
- B) Only after every DC in that domain runs Windows Server 2016 or later
- C) Only after every member server and client runs Windows Server 2016 or Windows 10
- D) Only after the forest functional level is raised to 2016

**A20.** True or false, as the study guide puts it: *"When you add attributes to an Active Directory object, you change the schema of the domain database."*

- A) True. Adding a new attribute is a schema extension
- B) False. The schema can't be changed after the forest is created
- C) False. Attributes are stored in SYSVOL, not in the schema
- D) True, but only for the domain partition of the domain where you made the change

**A21.** In Lab 2B, promoting **CA-VAN-SVR3** as the child domain `bby.adatum.com` fails with a DNS error. What is missing?

- A) A reverse lookup zone on Svr3
- B) A delegation for `bby` in the parent `adatum.com` zone on Svr1, with Svr3's DNS pointing at Svr1 during promotion
- C) A conditional forwarder for `indy.com`
- D) A DHCP reservation for Svr3

**A22.** After Lab 2B, can **bby\administrator** log on locally to **CA-VAN-SVR1** (the parent domain's DC)?

- A) Yes. The two-way transitive trust lets every administrator log on everywhere
- B) No. It's only a Domain Admin of bby and isn't in the parent DC's *Allow log on locally* list
- C) Yes, but only after `gpupdate /force`
- D) No, because child domains don't trust their parent

**A23.** By default, whose passwords does a newly deployed **RODC** cache?

- A) Every user in the domain
- B) Members of Domain Admins only
- C) Members of the Allowed RODC Password Replication Group, which is empty by default, so effectively none
- D) Only the passwords of users who logged on at the branch in the last 30 days

**A24.** Which group nesting is **allowed**?

- A) A Domain Local group into a Global group
- B) A Universal group into a Global group
- C) A Global group from `bby.adatum.com` into a Global group in `adatum.com`
- D) A Global group into a Universal group

**A25.** On a bby DC, you try to add a Universal group that was just created in `adatum.com` to a Domain Local group. You get *"The following object was not found… it may take 15 minutes or more to replicate to the global catalog."* What is going on?

- A) Universal groups can't be members of Domain Local groups
- B) The new group hasn't replicated to the global catalog yet. Wait, or force replication with `repadmin /syncall`
- C) The forest functional level is too low
- D) The bby domain has no PDC Emulator

**A26.** In which scenario do you need **offline domain join** (`djoin.exe`)?

- A) The computer is already joined and you want to rename it
- B) The computer can't contact a domain controller at the time it is joined, for example when it is being deployed to a remote site
- C) You want to join a Linux server to the domain
- D) You want to move a computer from one OU to another

### Hyper-V (Week 5)

**A27.** What is the main difference between a Hyper-V **VM** and a **Windows Server container**?

- A) A container has its own kernel; a VM shares the host kernel
- B) A VM has its own virtual hardware and its own kernel; a Windows Server container shares the host's kernel
- C) A VM can't run a different OS from the host
- D) Containers need the Datacenter edition

**A28.** You need VMs on a Hyper-V host to talk **only to each other**, not to the host and not to the physical network. Which virtual switch type do you create?

- A) External
- B) Internal
- C) Private
- D) NAT

**A29.** In the Hyper-V lecture demo, the instructor typed text into Notepad without saving, took a checkpoint, then restored it. The unsaved text was still there. Which checkpoint type was it?

- A) Production checkpoint, because it uses VSS
- B) Standard checkpoint, because it captures disk, memory and device state
- C) A VSS shadow copy
- D) Any checkpoint type would keep unsaved text

**A30.** Which statement about Hyper-V **generations** is true?

- A) You can convert a Gen 1 VM to Gen 2 from its settings at any time
- B) Gen 2 uses UEFI and boots from SCSI, supports Secure Boot and vTPM, and the generation can't be changed after the VM is created
- C) Gen 2 supports 32-bit guest operating systems
- D) Gen 1 is needed for shielded VMs

**A31.** In the Hyper-V lab, the Hyper-V role refuses to install on CA-VAN-SVR6, which is itself a VMware VM. What fixes it?

- A) Switch the VM to NAT networking
- B) Tick *Virtualize Intel VT-x/EPT or AMD-V/RVI* in the VMware VM's processor settings
- C) Install the Containers feature first
- D) Convert the disk to VHDX

### Storage (Week 6)

**A32.** Which disk **can** be added to a Storage Spaces storage pool?

- A) A 10 GB SCSI disk that is blank (not initialized or partitioned)
- B) An iSCSI LUN
- C) A volume presented by a hardware RAID controller
- D) A 2 GB SATA disk

**A33.** According to the lecture, what is the **minimum number of disks** for a **three-way mirror** in a standalone storage pool?

- A) 2
- B) 3
- C) 5
- D) 7

**A34.** In the iSCSI lab, which statement is correct?

- A) Client1 is the iSCSI **target**; it offers LUNs over TCP 445
- B) Svr7 runs the iSCSI **Target Server** and offers the LUN; Client1 runs the **initiator** and connects over **TCP 3260**
- C) iSCSI is file-level storage, so the client sees a shared folder
- D) The initiator is identified by its WWN

**A35.** You build a **RAID 5** array from four 2 TB disks. How much usable capacity do you get?

- A) 2 TB
- B) 4 TB
- C) 6 TB
- D) 8 TB

**A36.** Which limit applies to an **MBR** disk but not to a GPT disk?

- A) A maximum of 128 partitions
- B) A maximum disk size of 2 TB and 4 primary partitions
- C) It needs UEFI to boot
- D) It keeps a backup copy of the partition table

### IP addressing and file sharing (Week 7)

**A37.** Which address is a **private** IPv4 address?

- A) 172.32.10.5
- B) 172.20.10.5
- C) 192.169.1.10
- D) 11.0.0.1

**A38.** The lab's CIDR task asks: is `192.168.1.55/26` a usable host address?

- A) No. It's the network address
- B) No. It's the broadcast address
- C) Yes. It's in the block 192.168.1.0–63, whose usable range is .1–.62
- D) Yes, but only if the gateway is 192.168.1.64

**A39.** Which IPv6 address type is the equivalent of IPv4's **169.254.x.x (APIPA)**, exists on every IPv6 interface, and isn't routable?

- A) Global unicast (2000::/3)
- B) Link-local (FE80::/10)
- C) Unique local (FC00::/7)
- D) Multicast (FF00::/8)

**A40.** What does NTFS **Full Control** allow that **Modify** does not?

- A) Delete files
- B) Write to files
- C) Change permissions and take ownership
- D) Run programs

**A41.** A user's combined **share** permission is Full Control and combined **NTFS** permission is Read. What is the user's effective access when connecting **over the network**?

- A) Full Control
- B) Modify
- C) Read
- D) No access

**A42.** In the share-permission lab, the instructor turned on **access-based enumeration** for the Assignment share. What does it do?

- A) Encrypts SMB traffic
- B) Shows users only the folders they have permission to open, so students don't see each other's folders
- C) Limits the number of simultaneous users
- D) Lets users email the folder owner when access is denied

### DNS (Week 9)

**A43.** You create a secondary zone for `adatum.com` on **CA-VAN-SVR4**. It shows *"Zone not loaded by DNS server."* What is the fix?

- A) Make the zone AD-integrated on Svr4
- B) On the primary (Svr1), allow zone transfers only to Svr4's IP, and add Svr4 on the Notify tab
- C) Restart the DHCP Server service
- D) Add a PTR record for Svr4

**A44.** After building the `indy.com` tree, users in `adatum.com` can't ping or resolve `indy.com`. What is the course's fix?

- A) A root hint for indy.com
- B) A conditional forwarder for indy.com on Svr1 (and one for adatum.com on Svr4), or a stub zone
- C) A CNAME record called indy in the adatum.com zone
- D) Raise the forest functional level

### DHCP (Week 10)

**A45.** A DHCP client has an 8-day lease. When does it **first** try to renew?

- A) After 1 day
- B) After 4 days (50%)
- C) After 7 days (87.5%)
- D) When the lease expires

**A46.** What is a DHCP **superscope** for?

- A) Sharing one scope between two DHCP servers
- B) Grouping several scopes so one DHCP server can serve more than one IP subnet on the same physical network (a multinet)
- C) Assigning multicast addresses
- D) Reserving one address for one MAC

### Group Policy and security (Weeks 11–12)

**A47.** Two GPOs set the same setting with conflicting values. One is linked to the **domain**, the other to the **Finance OU** where the user's account lives. Neither is Enforced, and nothing is blocked. Which value applies?

- A) The domain GPO's, because it's higher in the hierarchy
- B) The Finance OU GPO's, because it's processed last
- C) Neither. Conflicting settings cancel each other out
- D) Whichever GPO was created first

**A48.** In the **Default Domain Policy**, what is the default **Account lockout threshold**?

- A) 0 invalid attempts (accounts never lock)
- B) 3 invalid attempts
- C) 5 invalid attempts
- D) 10 invalid attempts

**A49.** You want a GPO to apply **only to Windows 10 client computers** in a flat OU that also holds servers. Which WMI filter does that?

- A) `Select * from Win32_OperatingSystem where Version like "10.%" and ProductType="1"`
- B) `Select * from Win32_OperatingSystem where ProductType > 1`
- C) `Select * from Win32_Battery where BatteryStatus <> 0`
- D) `Select * from Win32_Processor where AddressWidth = "64"`

### Hybrid cloud and maintenance (Week 15)

**A50.** Which is an example of **PaaS**?

- A) An Azure VM where you install and patch Windows Server yourself
- B) Azure App Service, where you deploy your code and the provider runs the OS and runtime
- C) Microsoft 365
- D) A Hyper-V host in your own server room

---

## Part B — Multi-Select (choose ALL that apply; 2 marks, all-or-nothing)

**B1.** Which of these are features of Windows Server 2022 or 2025?

- A) Hotpatching for Azure Arc-enabled Standard and Datacenter servers (2025)
- B) Pay-as-you-go licensing through Azure Arc (2025)
- C) Nano Server as a full VM install option for AD DS and DHCP
- D) SMB over QUIC
- E) Switching between Server Core and Desktop Experience after installation

**B2.** Which features are available **only in Datacenter**, not in Standard?

- A) Storage Spaces Direct
- B) Shielded VMs and the Host Guardian Service
- C) Software-Defined Networking
- D) The Hyper-V role
- E) Running as a domain controller

**B3.** Which FSMO roles are **domain-wide** (one per domain)?

- A) Schema Master
- B) RID Master
- C) PDC Emulator
- D) Domain Naming Master
- E) Infrastructure Master

**B4.** Which are good reasons to deploy an **RODC** at a branch office?

- A) The branch has poor physical security
- B) The WAN link is slow, and the RODC only replicates inbound
- C) A local branch employee can administer the RODC without being a Domain Admin
- D) The RODC can hold the RID Master role for the branch
- E) Users can change their passwords on the RODC while the WAN is down

**B5.** In the share-permission lab (Assignment share with Student1 and Student2 folders), which steps keep S1 and S2 out of each other's folders?

- A) Disable inheritance and remove the inherited entries, including `Users: Read & Execute` from the D: drive
- B) Enable access-based enumeration on the share
- C) Grant S1 Modify on `Student1` only, and S2 Modify on `Student2` only
- D) Give the Students group Full Control on the Assignment folder
- E) Leave the inherited permissions in place and add a Deny entry for each student

**B6.** A DHCP scope **must** contain which of these?

- A) A range of IP addresses (start and end)
- B) A subnet mask
- C) A lease duration
- D) An exclusion range
- E) At least one reservation

**B7.** Which actions help **protect a DNS server**?

- A) DNSSEC
- B) Cache locking
- C) Allowing zone transfers to any server
- D) Socket pool (randomized source ports)
- E) Turning off secure dynamic updates on AD-integrated zones

**B8.** You put an **L2TP/IPsec** VPN server behind a firewall. Which ports does the firewall need to allow?

- A) UDP 500
- B) UDP 4500
- C) UDP 1701
- D) TCP 1723
- E) TCP 443

**B9.** Which are the **default** values in the Default Domain Policy?

- A) Enforce password history: 24 passwords remembered
- B) Minimum password length: 7 characters
- C) Account lockout threshold: 5 invalid attempts
- D) Maximum password age: 42 days
- E) Store passwords using reversible encryption: Enabled

**B10.** You must record who **deletes files** in `D:\Finance` on a file server. Which steps are required?

- A) Enable **Audit object access** (or Audit File System) in a GPO that applies to the server
- B) Add an auditing entry (SACL) on the folder: Properties → Security → Advanced → Auditing
- C) Enable **Audit process tracking**
- D) Read the events in the **Security** log in Event Viewer
- E) Read the events in the **Application** log in Event Viewer

**B11.** A domain-joined client shows *"An Active Directory Domain Controller for the domain could not be contacted."* Which are sensible first checks?

- A) The client's DNS server setting points at the DC (192.168.239.1), not a public DNS server
- B) The client's clock is within 5 minutes of the DC's
- C) Run `dcdiag` on the DC
- D) Change the client's DNS server to 8.8.8.8
- E) Raise the forest functional level

**B12.** Which are **hardware requirements** for the Hyper-V role?

- A) A 64-bit CPU with Second Level Address Translation (SLAT)
- B) Intel VT-x or AMD-V turned on in BIOS/UEFI
- C) Hardware Data Execution Prevention (Intel XD / AMD NX)
- D) A 32-bit CPU
- E) The Datacenter edition

---

## Part C — Short Answer (5 marks each)

**C1. FSMO roles.** (a) Name all five FSMO roles and say whether each is forest-wide or domain-wide (2.5). (b) CA-VAN-SVR1 holds every role. Describe how to **transfer** the PDC Emulator to CA-VAN-SVR2, in the GUI or in PowerShell (1.5). (c) Explain the difference between **transferring** and **seizing** a role, and say when you'd seize (1).

**C2. Permissions with IGDLA.** A folder `D:\Sales` on file server **CA-VAN-SVR6** must be shared as `Sales`. The Sales staff (Ann, Bob) need to create, edit and delete files. The Auditors (Cat) need read-only access. Nobody but administrators should be able to change permissions.
(a) Design the groups using IGDLA. Name each group and give its scope (2).
(b) Give the share permissions and NTFS permissions you'd set, and explain why you chose Modify instead of Full Control (2).
(c) Ann is later added to the Auditors group as well. What is her effective access over the network, and why (1)?

**C3. Storage pool and iSCSI (Week 6 lab).** Server **CA-VAN-SVR7** has five new 10 GB SCSI disks.
(a) What must the disks look like before they appear in the **Primordial** pool, and how do you fix a disk that doesn't appear (1)?
(b) For a **two-way mirror**, a **three-way mirror** and **parity**, give the minimum number of disks and how many disk failures each tolerates (1.5).
(c) You now want Client1 to use a 10 GB volume from Svr7 as if it were a local disk. List the main steps on the **target** and on the **initiator** (1.5).
(d) Which port does iSCSI use, what is an IQN, and which CHAP option is more secure (1)?

**C4. DHCP across a router.** The DHCP server CA-VAN-SVR1 (192.168.239.1) works for local clients. A new Houston subnet, `172.16.30.0/24`, is behind a router. Houston clients come up with `169.254.x.x` addresses.
(a) Describe the four DHCP messages a client uses to get an address and how they are sent (1.5).
(b) Explain why Houston clients don't get an address (1).
(c) Give the fix, including what must exist on the DHCP server for Houston (1.5).
(d) The scope uses an 8-day lease. When does a Houston client try to renew, and what happens if that fails (1)?

**C5. DNS.** Adatum wants internal users to resolve internal servers, and Internet users to see only `www` and mail.
(a) Explain **split DNS** and how it meets this requirement (1.5).
(b) Name the record type for each of these: `www` → 203.0.113.10; the mail server for `adatum.com`; how a client finds a domain controller; `192.168.239.1` → `ca-van-svr1.adatum.com` (2).
(c) What port does DNS use, and when is TCP used (0.5)?
(d) Write an `nslookup` command that checks whether clients can find the domain controllers for `adatum.com` (1).

**C6. Security policies.** Using Group Policy, describe **where** and **how** you'd configure each of the following on the domain's member servers. Give the GPMC path for each.
(a) The service account `svc-backup` must not be able to log on locally (1).
(b) Show a legal notice before anyone logs on, and rename the built-in Administrator account (1).
(c) Record successful and failed logon attempts (1).
(d) Apply a company baseline stored in `baseline.inf` to many servers at once, and check a single server against it first (1).
(e) Your manager links a GPO with a 12-character minimum password length to the **IT OU**. Domain users in IT are still allowed 7-character passwords. Explain why, and how to give IT different password rules (1).

**C7. Hyper-V lab and Week 5 discussion.** You add the Hyper-V role to **CA-VAN-SVR6** (a VMware VM) and create a VM called **CA-Van-Vm1**.
(a) Give three things Svr6 needs before the Hyper-V role will install, and the command that checks them (1).
(b) You create an **External** virtual switch. Afterwards the physical NIC shows IPv4 unticked, and a new **vEthernet** adapter holds the host's IP. Is something broken? Explain (1).
(c) Compare **production** and **standard** checkpoints, and say why a checkpoint isn't a backup (1.5).
(d) What is **live migration**, and how does it differ from Hyper-V Replica (1.5)?

---

<details>
<summary><strong>Answer Key — Part A (click to expand)</strong></summary>

| Q | Ans | Topic | Why |
| - | --- | --- | --- |
| A1 | **C** | Wk 1 virtualization | VMware Workstation, VirtualBox and Parallels run on a host OS (Type 2). Hyper-V and ESXi are **Type 1**. |
| A2 | **B** | Wk 1 VMware lab | The lab's Windows DHCP server (Svr1) serves VMnet9. VMware's built-in DHCP would hand out conflicting leases. |
| A3 | **B** | Wk 2 install / Core lab | Windows Firewall blocks ICMPv4 echo by default. Allow *File and Printer Sharing (Echo Request – ICMPv4-In)* or add the `netsh advfirewall` ICMP rule. |
| A4 | **C** | Wk 2 Lab 1B | Since 2016 you **can't switch** between Server Core and Desktop Experience. Reinstall. |
| A5 | **C** | SG upgrade | You can't move to a lower edition. 2025 accepts 2012 R2, 2016, 2019 and 2022, and Standard → Datacenter is allowed. |
| A6 | **B** | SG features | Host → VM over the VMBus: `Enter-PSSession -VMName VM1`. No network or WinRM is needed. It can't go VM → VM. |
| A7 | **B** | SG features | 2025 hotpatch on-prem needs **Azure Arc**. In 2022 it was Datacenter: Azure Edition only. Baseline months still reboot. |
| A8 | **B** | SG editions | Standard = **2 VMs**. Datacenter = unlimited. |
| A9 | **B** | Wk 1 Intro | ECC (Error-Correcting Code) RAM detects and corrects single-bit errors, which keeps servers stable. |
| A10 | **B** | Wk 2 eval handout | `slmgr -rearm` resets the 180-day clock (limited number of times), then restart. `-dlv` shows license details. `SLUI 4` is telephone activation. |
| A11 | **C** | Wk 2 SID discussion | S = SID, 1 = revision, 5 = NT Authority, 21 = non-unique sub-authority, then the machine/domain ID, then the **RID**. 500 = Administrator, 501 = Guest, your own accounts 1000+. |
| A12 | **B** | SG CLI | **Sysprep /generalize** gives each clone a new machine SID on first boot. Run it once on the template. |
| A13 | **B** | SG CLI | `net localgroup <group> <user> /add`. `net group` is for domain groups. |
| A14 | **C** | SG PDC | **One PDC Emulator per domain**. |
| A15 | **B** | SG partitions | **Configuration** is forest-wide (sites, subnets, site links). **Schema** is forest-wide too. **Domain** stays within its domain. |
| A16 | **B** | SG GC | **At least 2**, ideally one per site. The first DC in a forest is automatically a GC. |
| A17 | **C** | SG FSMO | The RID Master issues RID pools (500 at a time). |
| A18 | **C** | SG FSMO | `regsvr32 schmmgmt.dll` → AD Schema snap-in → Operations Master → Change. Needs Schema Admins. |
| A19 | **B** | SG functional levels | The DFL can't be higher than the oldest DC OS in that domain. Members and clients don't count. |
| A20 | **A** | SG schema | A new attribute is a forest-wide, permanent schema extension. Filling in a value of an existing attribute isn't. |
| A21 | **B** | Wk 4 Lab 2B | On Svr1: DNS → adatum.com → **New Delegation** → `bby` → Svr3's IP. Svr3's DNS must point at the parent DC during promotion, and you need **Enterprise Admin** credentials. |
| A22 | **B** | Wk 4 Lab 2B | adatum\administrator (an Enterprise Admin) can log on to the child DC, but **bby\administrator can't** log on to the parent's DC. |
| A23 | **C** | SG RODC | The PRP caches **no** passwords by default. Admins are in the Denied group. |
| A24 | **D** | SG groups | Global → Universal is allowed. DL → Global, Universal → Global and cross-domain Global → Global aren't. |
| A25 | **B** | Wk 4 nesting slide | Universal group objects and membership live in the **GC**. A new group takes time to replicate there. Wait, or run `repadmin /syncall`. |
| A26 | **B** | SG djoin | `djoin /provision` on a connected machine, then `djoin /requestodj` on the target with no DC reachable. |
| A27 | **B** | SG Hyper-V vs containers | VM = own kernel. Windows Server container = shares the host kernel. Hyper-V container = lightweight VM per container. |
| A28 | **C** | SG switches | Private = VMs only. Internal = VMs + host. External = everyone. |
| A29 | **B** | Wk 5 lecture video | **Standard** = disk + memory + device state, so the VM resumes running with unsaved data. **Production** (the default) = VSS, disk only; the VM boots as if after a clean shutdown. |
| A30 | **B** | Wk 5 Hyper-V | Gen 2 = UEFI, SCSI boot, 64-bit only, Secure Boot, vTPM, needed for shielded VMs. **The generation can't be changed later.** |
| A31 | **B** | Wk 5 lab troubleshooting | Hyper-V needs VT-x/EPT exposed to the guest (nested virtualization). Check with `systeminfo` (*Hyper-V Requirements*). |
| A32 | **A** | SG storage pool | Pool disks must be **blank**, at least 4 GB, SAS/SATA/SCSI/NVMe. iSCSI/FC LUNs and hardware-RAID volumes aren't supported. |
| A33 | **C** | SG storage pool | Lecture: two-way mirror **2**, three-way mirror **5**, parity **3**, dual parity **7**. |
| A34 | **B** | Wk 6 iSCSI lab | Target = offers LUNs (VHDX-backed). Initiator = consumes them. iSCSI = block storage on **TCP 3260**. Initiators are identified by **IQN** (WWN is Fibre Channel). |
| A35 | **C** | SG RAID | (4 − 1) × 2 TB = **6 TB**. |
| A36 | **B** | Wk 6 storage slides | MBR: **2 TB**, **4 primary** partitions (or 3 + 1 extended), one boot record. GPT: 128 partitions, 18 EB, backup table, UEFI. |
| A37 | **B** | SG IP | Private: 10/8, **172.16–172.31**, 192.168/16. |
| A38 | **C** | Wk 7 IP lab | /26 = blocks of 64. .55 is in .0–.63: network .0, broadcast .63, usable .1–.62. |
| A39 | **B** | Wk 7 IPv6 slides | **Link-local FE80::/10** is on every IPv6 interface and is never routed. Unique local (FC00::/7) is the private-address equivalent. |
| A40 | **C** | SG NTFS | Full Control = Modify + **change permissions** + **take ownership** (+ delete subfolders and files). |
| A41 | **C** | SG NTFS | Over the network, the **most restrictive** of combined share and combined NTFS wins. |
| A42 | **B** | Wk 7 share lab | Instructor: "Users only see the folders they have permission to … fewer help-desk calls." `Set-SmbShare -FolderEnumerationMode AccessBased`. |
| A43 | **B** | Wk 9 DNS lab | The primary must allow transfers **only to** the secondary's IP and notify it. Then refresh the secondary. |
| A44 | **B** | Wk 4 tree video / Wk 9 | A separate tree has its own DNS namespace. Add a **conditional forwarder** in each direction (or a stub zone, or forest-wide AD-integrated zones). |
| A45 | **B** | SG DHCP renewal | 50% (T1) renew by unicast; 87.5% (T2) rebind with any server; 100% start over with DISCOVER. |
| A46 | **B** | Wk 10 superscope handout | Superscope = member scopes on one physical network carrying several IP subnets (a **multinet**). For example, the pool is nearly empty and you add a second subnet. |
| A47 | **B** | SG GPO | **LSDOU**: the last GPO processed (deepest OU) wins. |
| A48 | **A** | SG security defaults | Threshold **0** = never lock. "24-42-1-7, complexity on, lockout 0." |
| A49 | **A** | Wk 12 WMI filter handout | Version `10.%` = Windows 10 / Server 2016+. **ProductType 1 = workstation**, 2 = DC, 3 = server. |
| A50 | **B** | Wk 15 discussion | **IaaS** = you manage the OS and up (Azure VM). **PaaS** = you deploy code and data (App Service, Azure SQL). **SaaS** = a finished app (Microsoft 365). |

</details>

<details>
<summary><strong>Answer Key — Part B (click to expand)</strong></summary>

| Q | Ans | Topic | Why |
| - | --- | --- | --- |
| B1 | **A, B, D** | SG features | Nano Server is only a **container image** in 2019+. You can't switch install options after 2016. SMB over QUIC: 2022 Azure Edition, all 2025 editions. |
| B2 | **A, B, C** | SG editions | Both editions can be Hyper-V hosts and DCs. The differences are **virtualization rights** and S2D, Shielded VMs/HGS and SDN. |
| B3 | **B, C, E** | SG FSMO | Domain: **RID, PDC, Infrastructure**. Forest: **Schema, Domain Naming** ("SD-RPI"). |
| B4 | **A, B, C** | SG RODC | An RODC can't hold FSMO roles, and it forwards writes (including password changes) to a writable DC. |
| B5 | **A, B, C** | Wk 7 share lab | Inherited `Users` entries from D: would let every domain user in. ABE hides folders you can't open. Each student gets Modify on their own folder only. Full Control for Students would let them change the ACL. Piling Deny entries on top of inherited access is the wrong design. |
| B6 | **A, B, C** | SG DHCP scope | Range, mask and lease duration (default 8 days) are required. Exclusions, reservations, delay and options are optional. |
| B7 | **A, B, D** | SG DNS security | DNSSEC, cache locking, socket pool, secure cache against pollution, restricted zone transfers, secure dynamic updates, least privilege, split DNS. |
| B8 | **A, B, C** | SG VPN | L2TP/IPsec = **UDP 500, 4500, 1701 + ESP (IP 50)**. TCP 1723 (+GRE 47) is PPTP. TCP 443 is SSTP. |
| B9 | **A, B, D** | SG security defaults | History 24, max age 42, min age 1, length 7, complexity Enabled, reversible encryption **Disabled**, lockout **0**. |
| B10 | **A, B, D** | SG audit | You need **both** the audit policy and a SACL. Events go to the **Security** log (4663 = object access attempt). |
| B11 | **A, B, C** | SG troubleshooting | **DNS first, then time (5-minute Kerberos skew), then `dcdiag`, then `repadmin`.** |
| B12 | **A, B, C** | Wk 5 Hyper-V requirements | 64-bit CPU with SLAT, VT-x/AMD-V enabled, hardware DEP, at least 4 GB RAM. `systeminfo` shows *Hyper-V Requirements: Yes*. Standard can run Hyper-V. |

</details>

<details>
<summary><strong>Answer Key — Part C (click to expand)</strong></summary>

**C1 (5). FSMO.**
- (a) (2.5, 0.5 each) **Schema Master**, forest: the only DC that can write schema changes. **Domain Naming Master**, forest: adds and removes domains. **RID Master**, domain: issues RID pools. **PDC Emulator**, domain: time source, password changes, lockout. **Infrastructure Master**, domain: updates references to objects in other domains.
- (b) (1.5) **ADUC** (connected to Svr2) → right-click the domain → **Operations Masters** → **PDC** tab → **Change** → Yes. Check with `netdom query fsmo`. PowerShell: `Move-ADDirectoryServerOperationMasterRole -Identity CA-VAN-SVR2 -OperationMasterRole PDCEmulator`.
- (c) (1) **Transfer** = graceful; the holder is online and hands the role over. **Seize** = forced (`ntdsutil` → `roles` → `seize ...`, or `-Force`). Seize only when the holder is permanently gone, and never bring that DC back online afterwards.

**C2 (5). IGDLA.**
- (a) (2) Identities Ann, Bob → **Global** `G_Sales`. Cat → **Global** `G_Auditors`. **Domain Local** `DL_Sales_Modify` (contains G_Sales) and `DL_Sales_Read` (contains G_Auditors). Permissions go on the DL groups.
- (b) (2) **Share**: either Authenticated Users = Full Control or Change with NTFS doing the work, or `DL_Sales_Modify` = Change and `DL_Sales_Read` = Read. **NTFS**: `DL_Sales_Modify` = **Modify**, `DL_Sales_Read` = **Read & Execute**, Administrators and SYSTEM = Full Control. **Disable inheritance** and remove the inherited `Users` entry. Modify, not Full Control, because Full Control adds **Change permissions** and **Take ownership** (least privilege).
- (c) (1) NTFS is cumulative: Modify + Read & Execute = **Modify**. The share still allows it, so her effective access is **Modify**. A group with fewer rights takes nothing away unless it has an explicit Deny.

**C3 (5). Storage pool and iSCSI.**
- (a) (1) **Blank**: not initialized, not partitioned, and offline is fine. At least **4 GB**, SAS/SATA/SCSI/NVMe. If a disk was initialized, run `Clear-Disk` or diskpart `select disk n` → `clean`.
- (b) (1.5) **Two-way mirror**: 2 disks, tolerates 1 failure (~50% usable). **Three-way mirror**: **5** disks (lecture number), tolerates 2 failures (~33%). **Parity**: 3 disks, tolerates 1 failure (~(n−1)/n).
- (c) (1.5) **Target (Svr7):** install **iSCSI Target Server** → File and Storage Services → iSCSI → **New iSCSI Virtual Disk** (VHDX, size) → **New iSCSI target** → *Access servers*: add Client1 by **IQN** (or IP/DNS name) → optional CHAP. **Initiator (Client1):** open **iSCSI Initiator** (start the MSiSCSI service) → Targets → **Quick Connect** to Svr7's IP → Disk Management → **Online → Initialize (GPT) → New Simple Volume → format**.
- (d) (1) **TCP 3260**. An **IQN** is the unique iSCSI name, such as `iqn.1991-05.com.microsoft:ca-van-client1.adatum.com`, shown on the initiator's Configuration tab. **Mutual (reverse) CHAP** is more secure because both sides authenticate each other.

**C4 (5). DHCP relay.**
- (a) (1.5) **D**ISCOVER, **O**FFER, **R**EQUEST, **A**CK. The course treats all four as **broadcasts**.
- (b) (1) Routers don't forward broadcasts, so DISCOVER never reaches 192.168.239.1. Clients fall back to **APIPA**.
- (c) (1.5) A **DHCP relay agent** (the *DHCP proxy*) on the Houston subnet: **Remote Access → Routing** → RRAS as a LAN router → IPv4 → New Routing Protocol → **DHCP Relay Agent** → server 192.168.239.1 → add the client-facing interface. It forwards requests by **unicast**. On the server, an **authorized** DHCP server with an **activated** scope for **172.16.30.0/24**, including the router (gateway) and DNS options.
- (d) (1) **Day 4 (50%)**: unicast renew to its own server. If that fails, **day 7 (87.5%)**: rebind with any server. At **100%**: lose the address and start over with DISCOVER.

**C5 (5). DNS.**
- (a) (1.5) Separate internal and external DNS for the same name. Internal clients query only the **AD-integrated DNS on the DCs** (internal addresses). A separate DNS server in the perimeter network holds only the public records (`www`, mail). Internal names never reach the Internet.
- (b) (2) **A**, **MX**, **SRV** (`_ldap._tcp.dc._msdcs.adatum.com`, port 389), **PTR** (in `239.168.192.in-addr.arpa`).
- (c) (0.5) **53**. **UDP** for normal queries. **TCP** for zone transfers and large responses.
- (d) (1) `nslookup -type=SRV _ldap._tcp.dc._msdcs.adatum.com` (or `set type=srv` inside nslookup).

**C6 (5). Security policies.** Every path starts at: GPMC → GPO linked to the Servers OU → Computer Configuration → Policies → Windows Settings → **Security Settings**.
- (a) (1) **Local Policies → User Rights Assignment → Deny log on locally** → add `svc-backup`. A defined setting **replaces** the whole list.
- (b) (1) **Local Policies → Security Options** → *Interactive logon: Message title / text for users attempting to log on*, and *Accounts: Rename administrator account*.
- (c) (1) **Local Policies → Audit Policy → Audit logon events**: Success + Failure (plus *Audit account logon events* on DCs). Events **4624** and **4625** in the Security log. Don't mix basic and advanced audit policy.
- (d) (1) Test with the **Security Configuration and Analysis** snap-in (Import Template → **Analyze Computer Now**) or `secedit /analyze`. Deploy by right-clicking **Security Settings → Import Policy** → `baseline.inf` in the GPO.
- (e) (1) **Domain password, lockout and Kerberos policies come only from domain-level GPOs.** An OU-linked password policy only affects local SAM accounts. Use a **Fine-Grained Password Policy (PSO)** on a global group (DFL 2008+, ADAC or `New-ADFineGrainedPasswordPolicy`).

**C7 (5). Hyper-V.**
- (a) (1, any three) 64-bit CPU with **SLAT**; **VT-x/AMD-V** exposed (VMware: *Virtualize Intel VT-x/EPT*); **hardware DEP**; at least **4 GB RAM**. Check with **`systeminfo`** (*Hyper-V Requirements* all *Yes*).
- (b) (1) **Not broken.** An External switch binds the physical NIC as a switch uplink (only *Hyper-V Extensible Virtual Switch* stays ticked). The host's IP moves to the **vEthernet (External)** adapter, which shares the switch with the VMs.
- (c) (1.5) **Production** (the default): **VSS** inside the guest, **disk only**, data-consistent; on restore the VM boots as if after a clean shutdown; supported for DCs, SQL and Exchange. **Standard**: disk + **memory** + device state; the VM resumes running exactly where it was (unsaved Notepad text survives), which risks inconsistency for DCs and databases. **Not a backup:** it lives on the same storage as the VM, depends on the parent VHDX, and long `.AVHDX` chains hurt performance. Delete it once the change is verified.
- (d) (1.5) **Live migration** moves a **running** VM to another Hyper-V host with **no noticeable downtime**. Memory pages are copied in rounds, then a brief switchover. It can be clustered (CSV) or shared-nothing (it moves storage too). Use it for planned maintenance. **Hyper-V Replica** keeps an **asynchronous copy** of a VM on another host for **disaster recovery**. Failing over to the copy is a restart, not a seamless move.

</details>
