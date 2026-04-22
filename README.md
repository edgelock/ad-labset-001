# Lab 1 — Active Directory on Windows Server 2025

![Lab Status](https://img.shields.io/badge/Status-Complete-brightgreen)
![Platform](https://img.shields.io/badge/Platform-Azure%20%7C%20VirtualBox-blue)
![Cost](https://img.shields.io/badge/Cost-%240-green)
![Duration](https://img.shields.io/badge/Duration-3--5%20Hours-orange)
![OS](https://img.shields.io/badge/OS-Windows%20Server%202025-0078D4?logo=windows)

> **Certification Alignment:** CompTIA Network+ · CompTIA Security+ · Azure Administrator (AZ-104)

---

## Overview

This lab builds a fully functional Active Directory environment from scratch using Windows Server 2025. You will promote a server to a Domain Controller, design an organisational structure with OUs and security groups, enforce security policy with Group Policy Objects, and practice the most common help desk tasks that drive real-world ticket queues.

Active Directory is the identity backbone of the majority of enterprise Windows environments. Understanding how to build and manage it is foundational knowledge for IT Support, Sysadmin, Cloud Engineer, and Security Analyst roles alike — and it maps directly to Microsoft Entra ID (formerly Azure AD) in the cloud.

---

## Career Relevance

| Role | How this lab applies |
|---|---|
| **IT Support / Help Desk** | Password resets, account unlocks, group membership changes — the top three ticket types in any enterprise |
| **Sysadmin** | Designing OU structure, deploying GPOs, managing domain-joined machines at scale |
| **Cloud Engineer** | Entra ID uses the same concepts: users, groups, roles, conditional access. On-prem AD knowledge transfers directly |
| **Security Analyst** | AD is the most targeted system in ransomware attacks. Understanding how it works is the foundation of defending it |

---

## Lab Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Forest: lab.local                        │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                   Domain: lab.local                      │   │
│  │                                                          │   │
│  │   ┌───────────┐  ┌──────────┐  ┌──────┐  ┌───────┐     │   │
│  │   │     IT    │  │ Finance  │  │  HR  │  │ Sales │     │   │
│  │   │    OU     │  │    OU    │  │  OU  │  │  OU   │     │   │
│  │   │           │  │          │  │      │  │       │     │   │
│  │   │IT_Admins  │  │ Finance_ │  │ HR_  │  │Sales_ │     │   │
│  │   │(Group)    │  │  Users   │  │Users │  │ Users │     │   │
│  │   │           │  │          │  │      │  │       │     │   │
│  │   │alice.chen │  │bob.patel │  │carol │  │david  │     │   │
│  │   └───────────┘  └──────────┘  └──────┘  └───────┘     │   │
│  │                                                          │   │
│  │   ┌──────────────────────────────────────────────────┐  │   │
│  │   │              Computers OU                        │  │   │
│  │   │      (Domain-joined workstations land here)      │  │   │
│  │   └──────────────────────────────────────────────────┘  │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
│   Domain Controller (DC01)                                       │
│   ├── Active Directory Domain Services (AD DS)                   │
│   ├── DNS Server                                                 │
│   ├── Group Policy Management Console (GPMC)                     │
│   └── DSRM (Directory Services Restore Mode)                     │
└─────────────────────────────────────────────────────────────────┘

  GPO Applied: IT Security Policy → IT OU
  ├── Min password length: 12 characters
  ├── Password complexity: Enabled
  ├── Screen lock timeout: 900 seconds (15 min)
  └── USB storage: Deny all access
```

---

## Prerequisites

| Requirement | Option A (Azure) | Option B (VirtualBox) |
|---|---|---|
| Account | [Azure Free Account](https://azure.microsoft.com/free) | No account required |
| Hardware | Any modern laptop/desktop | 8 GB RAM minimum, quad-core CPU |
| Software | Remote Desktop Client | [VirtualBox](https://virtualbox.org) (free) |
| OS Image | Included in Azure (free) | [Windows Server 2025 Evaluation ISO](https://www.microsoft.com/en-us/evalcenter/) |
| Cost | $0 (within free tier) | $0 |

---

## What You Will Build

| Deliverable | Details |
|---|---|
| Domain Controller | Windows Server 2025 promoted to DC for `lab.local` |
| Organisational Units | IT, Finance, HR, Sales, Computers |
| Security Groups | IT_Admins, Finance_Users, HR_Users, Sales_Users |
| User Accounts | alice.chen, bob.patel, carol.jones, david.smith |
| Group Policy Object | IT Security Policy — password, screen lock, USB restriction |
| Help Desk Tasks | Password reset, account unlock, offboarding, audit queries |

---

## Step-by-Step Instructions

### Step 1 — Provision the VM

#### Option A — Azure (Recommended)

1. Go to [azure.microsoft.com/free](https://azure.microsoft.com/free) and create a free account
2. Sign in to [portal.azure.com](https://portal.azure.com)
3. Search for **Virtual machines** → click **Create**
4. Use the settings below, then click **Review + Create → Create**

| Setting | Value | Why |
|---|---|---|
| Region | East US | Cheapest region, most available VM sizes under free tier |
| Image | Windows Server 2025 Datacenter — Gen2 | Latest server OS, includes 180-day evaluation licence |
| Size | Standard_B2s (2 vCPU, 4 GB RAM) | Smallest size that runs AD comfortably. Covered by free tier credits |
| Authentication | Password | Set a strong password — you will use this to RDP in |
| Public inbound ports | Allow RDP (3389) | Required to connect from your local machine |
| OS disk | Standard SSD | Good performance, included in free tier storage |

> **💡 Cost tip:** Stop the VM (do not delete it) at the end of every session. A B2s VM costs ~$0.05/hour. Stopping pauses compute billing and preserves your $200 free credit.

**Fix clipboard before connecting (RDP):**
1. Open Remote Desktop on your local machine
2. Enter the VM's public IP address
3. Click **Show Options → Local Resources tab**
4. Check **Clipboard** under Local devices and resources
5. Click **Connect**

> Prefer downloading the `.rdp` file from the Azure portal (**Connect → Download RDP File**) over the browser-based console — clipboard sharing is significantly more reliable with the native RDP client.

#### Option B — VirtualBox (Local)

1. Download [VirtualBox](https://virtualbox.org) — free, no account required
2. Download the [Windows Server 2025 Evaluation ISO](https://www.microsoft.com/en-us/evalcenter/)
3. Create a new VM: 4 GB RAM, 60 GB disk, Windows Server 2019/2022 type
4. Mount the ISO and follow the installation wizard
5. Select **Windows Server 2025 Datacenter with Desktop Experience**

> **Minimum host hardware:** 8 GB RAM, 60 GB free disk, quad-core CPU with virtualisation enabled in BIOS. If your machine has less than 8 GB RAM, use the Azure option.

---

### Step 2 — Install Active Directory Domain Services

RDP into your VM. Open **Server Manager** — it launches automatically on login.

> **What is a Domain Controller?**
> A Domain Controller (DC) is the brain of your identity system. Every login request, every group membership check, and every policy application flows through it. When you create a user or group, you create it here. Everything on the network trusts this server to make authentication decisions.

**Via Server Manager GUI:**
1. Click **Manage → Add Roles and Features**
2. Click Next until you reach **Server Roles**
3. Check **Active Directory Domain Services** → click **Add Features** when prompted
4. Click Next through the remaining pages → **Install**
5. Wait 2–3 minutes for installation to complete → click **Close** (do not restart yet)

**Via PowerShell:**
```powershell
# Install AD DS role with management tools
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

# Install Group Policy Management Console (required for Step 5)
Install-WindowsFeature -Name GPMC
```

> **Install GPMC now.** Without it, Group Policy Management will not appear in Server Manager and you will hit a wall in Step 5. It is a completely separate tool from Active Directory Users and Computers (ADUC).

---

### Step 3 — Promote the Server to a Domain Controller

> **What is a Forest and Domain?**
> A **Forest** is the top-level container of your entire Active Directory structure — think of it as the organisation itself. A **Domain** is a named boundary inside the forest (`lab.local` in our case). Everything inside it shares the same identity system and is managed together.

**Via Server Manager GUI:**
1. Click the **yellow warning flag** at the top right of Server Manager
2. Click **Promote this server to a domain controller**
3. Select **Add a new forest**
4. Set Root domain name to: `lab.local`
5. Click Next → set a **DSRM password** (write this down — it is only needed for disaster recovery)
6. Accept defaults on the DNS Options and NetBIOS pages
7. Click **Install** — the server will restart automatically when complete

**Via PowerShell:**
```powershell
Import-Module ADDSDeployment
Install-ADDSForest `
  -DomainName 'lab.local' `
  -DomainNetBiosName 'LAB' `
  -InstallDns:$true `
  -SafeModeAdministratorPassword (ConvertTo-SecureString 'YourDSRMPassword!' -AsPlainText -Force) `
  -Force:$true
```

> After promotion, this server is the root Domain Controller — it runs DNS for `lab.local` and is the authoritative source for all identity and authentication decisions on the domain.

---

### Step 4 — Build the Organisational Structure

Open **Active Directory Users and Computers (ADUC)** from the Tools menu in Server Manager.

#### Create Organisational Units

> **What is an OU?**
> An Organisational Unit is a folder inside Active Directory. OUs let you organise users, computers, and groups by department or function. Their real power is Group Policy: link a GPO to an OU and every object inside it automatically receives those settings.

```powershell
# Create all 5 OUs in one shot
New-ADOrganizationalUnit -Name "IT"        -Path "DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Finance"   -Path "DC=lab,DC=local"
New-ADOrganizationalUnit -Name "HR"        -Path "DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Sales"     -Path "DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Computers" -Path "DC=lab,DC=local"
```

#### Create Security Groups

> **What is a Security Group?**
> A Security Group holds user accounts and is the foundation of role-based access control. Instead of granting access to a resource for 50 individual users, you grant access to the group once, then add users to it. When someone joins a department, add them to the group — they instantly inherit all access. When they leave, remove them — all access is revoked simultaneously.

```powershell
New-ADGroup -Name "IT_Admins"     -GroupScope Global -GroupCategory Security -Path "OU=IT,DC=lab,DC=local"
New-ADGroup -Name "Finance_Users" -GroupScope Global -GroupCategory Security -Path "OU=Finance,DC=lab,DC=local"
New-ADGroup -Name "HR_Users"      -GroupScope Global -GroupCategory Security -Path "OU=HR,DC=lab,DC=local"
New-ADGroup -Name "Sales_Users"   -GroupScope Global -GroupCategory Security -Path "OU=Sales,DC=lab,DC=local"
```

#### Create User Accounts and Assign Group Memberships

> **Important:** Run the entire block below at once — do not run it line by line. The `$password` variable must be defined before the `New-ADUser` commands execute. Select all, then press **F8** in PowerShell ISE, or paste the full block into a standard PowerShell window and press Enter.

```powershell
# IMPORTANT: Run this entire block together — not line by line

# Step 1 — define the password variable first
$password = ConvertTo-SecureString "Welcome@2026!" -AsPlainText -Force

# Step 2 — create all 4 users
New-ADUser -Name "alice.chen" -GivenName "Alice" -Surname "Chen" `
  -SamAccountName "alice.chen" -UserPrincipalName "alice.chen@lab.local" `
  -Path "OU=IT,DC=lab,DC=local" -AccountPassword $password -Enabled $true

New-ADUser -Name "bob.patel" -GivenName "Bob" -Surname "Patel" `
  -SamAccountName "bob.patel" -UserPrincipalName "bob.patel@lab.local" `
  -Path "OU=Finance,DC=lab,DC=local" -AccountPassword $password -Enabled $true

New-ADUser -Name "carol.jones" -GivenName "Carol" -Surname "Jones" `
  -SamAccountName "carol.jones" -UserPrincipalName "carol.jones@lab.local" `
  -Path "OU=HR,DC=lab,DC=local" -AccountPassword $password -Enabled $true

New-ADUser -Name "david.smith" -GivenName "David" -Surname "Smith" `
  -SamAccountName "david.smith" -UserPrincipalName "david.smith@lab.local" `
  -Path "OU=Sales,DC=lab,DC=local" -AccountPassword $password -Enabled $true

# Step 3 — add each user to their department group
Add-ADGroupMember -Identity "IT_Admins"     -Members "alice.chen"
Add-ADGroupMember -Identity "Finance_Users" -Members "bob.patel"
Add-ADGroupMember -Identity "HR_Users"      -Members "carol.jones"
Add-ADGroupMember -Identity "Sales_Users"   -Members "david.smith"
```

---

### Step 5 — Configure Group Policy

Open **Group Policy Management** from the Tools menu in Server Manager.

> **What is a GPO?**
> A Group Policy Object is a rulebook that Windows enforces automatically. You create it once, link it to an OU, and every machine and user in that OU receives those settings on their next login or `gpupdate`. No touching each machine individually. Password complexity, screen lock timers, USB restrictions — all managed from one central place.

**Create the GPO:**
1. Expand **Forest: lab.local → Domains → lab.local**
2. Right-click the **IT OU** → **Create a GPO in this domain and link it here**
3. Name it: `IT Security Policy`
4. Right-click the new GPO → **Edit**
5. Configure the settings below

| Policy path | Setting | Value |
|---|---|---|
| Computer Config → Windows Settings → Security → Account Policies → Password Policy | Minimum password length | 12 |
| Computer Config → Windows Settings → Security → Account Policies → Password Policy | Password must meet complexity requirements | Enabled |
| Computer Config → Windows Settings → Security → Local Policies → Security Options | Interactive logon: Machine inactivity limit | 900 seconds |
| Computer Config → Administrative Templates → System → Removable Storage Access | All removable storage classes: Deny all access | Enabled |

**Test the GPO:**
Join a second VM to `lab.local`, move its computer account into the IT OU, run `gpupdate /force`, log in as `alice.chen`, and verify the screen lock policy takes effect.

---

### Step 6 — Common Help Desk Tasks

Practice each task on your test accounts. These are the operations every IT support role expects on day one.

#### Reset a password
```powershell
# Reset password and force change at next login
Set-ADAccountPassword -Identity "bob.patel" -Reset `
  -NewPassword (ConvertTo-SecureString "NewPass@2026!" -AsPlainText -Force)
Set-ADUser -Identity "bob.patel" -ChangePasswordAtLogon $true
```

#### Unlock a locked account
```powershell
# Accounts lock after repeated failed login attempts
Unlock-ADAccount -Identity "carol.jones"
```

#### Disable an account (offboarding)
```powershell
# Disable rather than delete — preserves audit history and group memberships
Disable-ADAccount -Identity "david.smith"

# Find all currently disabled accounts
Search-ADAccount -AccountDisabled | Select-Object Name, SamAccountName
```

#### Audit and reporting
```powershell
# Find accounts that haven't logged in for 90 days
$cutoff = (Get-Date).AddDays(-90)
Get-ADUser -Filter {LastLogonDate -lt $cutoff -and Enabled -eq $true} `
  -Properties LastLogonDate | Select-Object Name, LastLogonDate

# Check group membership for a specific user
Get-ADPrincipalGroupMembership -Identity "alice.chen" | Select-Object Name
```

---

## Verification

Run these checks to confirm everything is working correctly.

| Check | Command | Expected result |
|---|---|---|
| Domain controller is running | `Get-ADDomainController` | Returns DC info including forest `lab.local` |
| OUs exist | `Get-ADOrganizationalUnit -Filter *` | Lists all 5 OUs |
| Users exist and are enabled | `Get-ADUser -Filter {Enabled -eq $true}` | Lists your 4 test accounts |
| Group memberships correct | `Get-ADGroupMember -Identity IT_Admins` | Returns `alice.chen` |
| GPO is linked | `Get-GPInheritance -Target 'OU=IT,DC=lab,DC=local'` | Shows `IT Security Policy` as linked |

---

## Troubleshooting

| Problem | Fix |
|---|---|
| PowerShell prompts for `Name:` when creating users | You ran `New-ADUser` before defining `$password`. Run the entire script block at once — the `$password` line must execute first. |
| Cannot copy and paste into the VM | Open RDP client → **Show Options → Local Resources → check Clipboard**. Or download the `.rdp` file from the Azure portal and use the native Remote Desktop app instead of the browser console. |
| Promotion fails: DNS conflict | Set the NIC's preferred DNS to `127.0.0.1` before promoting, or use the VM's static IP |
| Cannot RDP after domain join | Log in as `LAB\Administrator` (domain admin format), not just `Administrator` |
| GPO not applying | Run `gpupdate /force` on the target machine, then `gpresult /r` to see applied policies |
| User cannot log in after creation | Confirm the account is Enabled and `ChangePasswordAtLogon` is not blocking the login |
| AD Users and Computers not showing | Run `dsa.msc` from the Run dialog, or run: `Add-WindowsFeature RSAT-ADDS` |

---

## Skills Demonstrated

- Promoting a Windows Server to a Domain Controller
- Designing and implementing an OU hierarchy
- Creating and managing security groups (role-based access control)
- Creating user accounts with consistent naming conventions
- Configuring and linking Group Policy Objects
- Performing core help desk operations: password reset, account unlock, offboarding
- Writing PowerShell for AD administration and audit reporting

---

## Tools and Resources

| Resource | Link |
|---|---|
| Azure Free Account | https://azure.microsoft.com/free |
| Windows Server 2025 Evaluation | https://www.microsoft.com/en-us/evalcenter/ |
| VirtualBox | https://virtualbox.org |
| Microsoft AD Documentation | https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview |

---

## Lab Series

| Lab | Topic | Status |
|---|---|---|
| Lab 1 | Active Directory — Identity & Access Management | ✅ Complete |
| Lab 2 | Coming soon | 🔜 |

---

*Built as part of a hands-on cybersecurity and cloud infrastructure portfolio. All environments use free-tier resources and evaluation licences.*
