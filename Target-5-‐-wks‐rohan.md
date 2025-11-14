***

<div align="center">
░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░<br>
░░░░░░░░░░░░░░░░██████╗░░██████╗░██╗░░██╗░█████╗░███╗░░░██╗░░░░░░░░░░░░░░░<br>
░░░░░░░░░░░░░░░░██╔══██╗██╔═══██╗██║░░██║██╔══██╗████╗░░██║░░░░░░░░░░░░░░░<br>
░░░░░░░░░░░░░░░░██████╔╝██║░░░██║███████║███████║██╔██╗░██║░░░░░░░░░░░░░░░<br>
░░░░░░░░░░░░░░░░██╔══██╗██║░░░██║██╔══██║██╔══██║██║╚██╗██║░░░░░░░░░░░░░░░<br>
░░░░░░░░░░░░░░░░██║░░██║╚██████╔╝██║░░██║██║░░██║██║░╚████║░░░░░░░░░░░░░░░<br>
░░░░░░░░░░░░░░░░╚═╝░░╚═╝░╚═════╝░╚═╝░░╚═╝╚═╝░░╚═╝╚═╝░░╚═══╝░░░░░░░░░░░░░░░<br>
░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░<br>
░░░░░░░░░░░░██████╗░███████╗██████╗░░██████╗░██████╗░████████╗░░░░░░░░░░░░<br>
░░░░░░░░░░░░██╔══██╗██╔════╝██╔══██╗██╔═══██╗██╔══██╗╚══██╔══╝░░░░░░░░░░░░<br>
░░░░░░░░░░░░██████╔╝█████╗░░██████╔╝██║░░░██║██████╔╝░░░██║░░░░░░░░░░░░░░░<br>
░░░░░░░░░░░░██╔══██╗██╔══╝░░██╔═══╝░██║░░░██║██╔══██╗░░░██║░░░░░░░░░░░░░░░<br>
░░░░░░░░░░░░██║░░██║███████╗██║░░░░░╚██████╔╝██║░░██║░░░██║░░░░░░░░░░░░░░░<br>
░░░░░░░░░░░░╚═╝░░╚═╝╚══════╝╚═╝░░░░░░╚═════╝░╚═╝░░╚═╝░░░╚═╝░░░░░░░░░░░░░░░<br>
░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░<br>
<h3> <b>Author:</b> <i>Isaiah River</i> </h3>
</div>

***




<div align="center">
<h1>Table of Contents</h1>
</div>

* [System information](#system-information)
* [Introduction](#introduction)
    * [Objectives](#objectives)
    * [Summary](#summary)
    * [Recommendations](#recommendations)
* [Prerequisites - Shadowfax Compromise](#prerequisites---shadowfax-compromise)
* [Password Hash Extraction](#password-hash-extraction)
* [Password Cracking](#password-cracking)
* [Network Reconnaissance](#network-reconnaissance)
* [Initial Access via SSH](#initial-access-via-ssh)
* [Capturing User Flags](#capturing-user-flags)
* [Clean Up](#clean-up)

## System information
| **Target Name:**      | _wks-rohan.rivendell.org_ |
|-----------------------|---------------------------|
| **Operating System:** | _Microsoft Windows_       |
| **IP Address:**       | _10.0.6.205_              |
| **Network Gateway:**  | _fw-rivendell (10.0.5.250)_ |
| **Open Ports:**       | _22/tcp, 135/tcp, 139/tcp, 445/tcp, 3389/tcp, 5040/tcp, 49664-49671/tcp_ |

## Introduction

### Objectives
The primary objectives of this penetration test were to:

* Assess the security posture of the target system (Rohan) located on the RIVENDELL network
* Leverage credentials obtained from a previously compromised system (Shadowfax)
* Demonstrate lateral movement techniques across network boundaries
* Identify password reuse vulnerabilities across different systems
* Provide actionable recommendations for security improvements

### Summary
This penetration test successfully compromised the target system through lateral movement from a previously exploited host. The assessment revealed critical security weaknesses that allowed for complete system compromise, including:

* Successful credential harvesting from Shadowfax system
* Password hash extraction and offline cracking
* Discovery of password reuse across multiple systems
* Exploitation of Active Directory naming conventions to identify valid accounts
* Successful SSH authentication to Windows-based target
* Capture of both user and root flags

The attack chain demonstrates how a single compromised system can lead to widespread network penetration when proper security controls are not in place.

### Recommendations

Based on the findings of this vulnerability assessment, the following recommendations should be implemented immediately:

#### High Priority:

1. **Enforce Strong Password Policies** - Implement organization-wide password policies that prevent password reuse across systems
2. **Implement Multi-Factor Authentication** - Deploy MFA for all remote access services, especially SSH and RDP
3. **Credential Rotation** - Establish mandatory password rotation schedules, especially after security incidents
4. **Privilege Separation** - Use different passwords for standard user accounts and administrative accounts

#### Medium Priority:

1. **Network Segmentation** - Implement proper network segmentation to limit lateral movement between systems
2. **Disable Root SSH Login** - Configure SSH to disallow direct root login, requiring users to authenticate first then escalate
3. **Account Naming Standards Review** - Avoid predictable naming conventions for administrative accounts (e.g., username-adm, username-admin)
4. **Monitoring and Logging** - Implement comprehensive logging for authentication attempts and lateral movement indicators

#### Low Priority:

1. **Regular Security Audits** - Conduct periodic reviews of user accounts and password policies
2. **Security Awareness Training** - Educate users about password security and the risks of password reuse
3. **SSH Hardening** - Implement SSH key-based authentication and disable password authentication where possible

## Prerequisites - Shadowfax Compromise

Access to the Rohan target required prior compromise of the Shadowfax system. This section briefly documents the prerequisite exploitation chain that enabled credential harvesting.

**Shadowfax Compromise Overview:**

Shadowfax (shadowfax.shire.org) was compromised through exploitation of an AnyDesk vulnerability, enabling remote code execution via a buffer overflow attack on UDP port 50001. This initial access provided the `theoden` user account, which was then escalated to root privileges using the GameOverlay kernel exploit in Ubuntu.

**Exploitation Chain:**
1. AnyDesk buffer overflow (UDP 50001) → Initial shell as `theoden`
2. GameOverlay privilege escalation → Root access
3. Access to `/etc/shadow` → Password hash extraction

This compromise of Shadowfax provided the foundation for lateral movement to Rohan through credential reuse.

## Password Hash Extraction

With root access achieved on Shadowfax, password hash extraction was performed to gather credentials for potential reuse across the network. Two critical system files were accessed (_Figure 1.1_):

* `/etc/passwd` - Contains user account information
* `/etc/shadow` - Contains password hashes

<div align="center">
<img src="https://github.com/user-attachments/assets/password-files-shadowfax" />
<br>
<b>Figure 1.1: Accessing password files on Shadowfax</b>
</div><br>

The relevant password hashes for the `root` and `theoden` accounts were extracted (_Figure 1.2_):

```
root:$6$xTnm7s43IcmvPd2N$omxZ/pK9qLXTDz9lwihy1O5cTINRTDL60GNVloXDVtQgGBw5UkjkCCb3pIFtPaWhN7PdIfVcvdhVtKMDVP45x1:18269:0:99999:7:::

theoden:$6$Nxnlv6l1tdFv3pQh$sLn2UBp.y0nQjx0bQ9mQkLj5ZkSjGfM2QpdnvRT9t26YVm/sZg/Iwdy6xGxG6HHXJ3Fpdy7r1UO5Kpw6w0LDu0:19269:0:99999:7:::
```

<div align="center">
<img src="https://github.com/user-attachments/assets/shadow-file-hashes" />
<br>
<b>Figure 1.2: Extracted password hashes from /etc/shadow</b>
</div><br>

The contents of both files were exported to the attacking machine for offline processing (_Figure 1.3_):

```bash
# On Shadowfax (as root)
cat /etc/passwd > passwd.txt
cat /etc/shadow > shadow.txt

# Transfer to attacking machine
# (via copy/paste or file transfer)
```

<div align="center">
<img src="https://github.com/user-attachments/assets/file-export-shadowfax" />
<br>
<b>Figure 1.3: Exporting password files from Shadowfax</b>
</div><br>

## Password Cracking

With the password files extracted, the next step was to prepare them for cracking using HashCat. The `unshadow` utility was used to combine the `/etc/passwd` and `/etc/shadow` files into a format suitable for password cracking tools (_Figure 2.1_):

```bash
unshadow passwd.txt shadow.txt > unshadowed.txt
```

<div align="center">
<img src="https://github.com/user-attachments/assets/unshadow-command" />
<br>
<b>Figure 2.1: Creating unshadowed password file</b>
</div><br>

The resulting unshadowed file contained the combined user and hash information:

```
root:$6$xTnm7s43IcmvPd2N$omxZ/pK9qLXTDz9lwihy1O5cTINRTDL60GNVloXDVtQgGBw5UkjkCCb3pIFtPaWhN7PdIfVcvdhVtKMDVP45x1:0:0:root:/root:/bin/bash

theoden:$6$Nxnlv6l1tdFv3pQh$sLn2UBp.y0nQjx0bQ9mQkLj5ZkSjGfM2QpdnvRT9t26YVm/sZg/Iwdy6xGxG6HHXJ3Fpdy7r1UO5Kpw6w0LDu0:1001:1001::/home/theoden:/bin/bash
```

HashCat was then utilized to perform offline password cracking against the extracted hashes (_Figure 2.2_):

```bash
hashcat -m 1800 unshadowed.txt /usr/share/wordlists/rockyou.txt
```

The hash mode 1800 corresponds to sha512crypt $6$, which is the format used in `/etc/shadow` files.

<div align="center">
<img src="https://github.com/user-attachments/assets/hashcat-cracking-process" />
<br>
<b>Figure 2.2: HashCat password cracking in progress</b>
</div><br>

After approximately 2-30 minutes of processing time, HashCat successfully cracked the `theoden` account password (_Figure 2.3_):

**Cracked Credentials:**
- Username: `theoden`
- Password: `eowyn_rohan`

<div align="center">
<img src="https://github.com/user-attachments/assets/hashcat-success" />
<br>
<b>Figure 2.3: Successfully cracked theoden password</b>
</div><br>

The cracked password revealed a naming pattern that suggested a relationship to the Rohan system, providing a strong indicator that credential reuse might be successful for lateral movement.

## Network Reconnaissance

With valid credentials obtained, reconnaissance of the Rohan target was performed to identify potential access vectors. Network scanning revealed the target's accessible ports (_Figure 3.1_):

```bash
nc -vz 10.0.6.205 1-65000 2>&1 | grep succeeded
```

<div align="center">
<img src="https://github.com/user-attachments/assets/rohan-port-scan" />
<br>
<b>Figure 3.1: Port scan results for Rohan target</b>
</div><br>

**Key Findings from Port Scan:**

* **Port 22 (SSH)** - OpenSSH service available
* **Port 135 (EPMAP)** - Microsoft RPC endpoint mapper
* **Port 139 (NetBIOS-SSN)** - NetBIOS Session Service  
* **Port 445 (Microsoft-DS)** - Active Directory/SMB service
* **Port 3389 (MS-WBT-Server)** - Remote Desktop Protocol
* **Port 5040** - Unknown service
* **Ports 49664-49671** - Dynamic RPC ports

The presence of port 445 (Microsoft Active Directory) indicated that Rohan was a Windows-based system integrated with Active Directory, which typically uses administrative account naming conventions.

## Initial Access via SSH

Initial attempts to authenticate directly as the `theoden` user via SSH were unsuccessful (_Figure 4.1_):

```bash
ssh theoden@10.0.6.205
```

The connection was denied, indicating that the standard user account did not have SSH access configured.

<div align="center">
<img src="https://github.com/user-attachments/assets/ssh-theoden-failed" />
<br>
<b>Figure 4.1: Failed SSH attempt as theoden user</b>
</div><br>

**Analysis and Pivot:**

Given the Windows Active Directory environment (port 445) and the failed direct authentication, common Active Directory administrative account naming conventions were explored:

* `username-adm`
* `username-admin`
* `username-administrator`
* `admin-username`

An authentication attempt was made using the administrative account naming pattern `theoden-adm` with the same password discovered from Shadowfax (_Figure 4.2_):

```bash
ssh theoden-adm@10.0.6.205
# Password: eowyn_rohan
```

<div align="center">
<img src="https://github.com/user-attachments/assets/ssh-theoden-adm-attempt" />
<br>
<b>Figure 4.2: SSH authentication attempt as theoden-adm</b>
</div><br>

This authentication was successful, demonstrating:
1. Password reuse between Shadowfax and Rohan systems
2. Predictable administrative account naming conventions
3. SSH access enabled for administrative accounts

The successful authentication provided full access to the Windows system via SSH with administrative privileges (_Figure 4.3_).

<div align="center">
<img src="https://github.com/user-attachments/assets/ssh-success-rohan" />
<br>
<b>Figure 4.3: Successful SSH session established as theoden-adm</b>
</div><br>

## Capturing User Flags

With administrative access established through SSH, system flags were immediately accessible. The Windows PowerShell environment provided the necessary commands to navigate and capture flags (_Figure 5.1_):

```powershell
whoami
# Output: wks-rohan\theoden-adm
```

<div align="center">
<img src="https://github.com/user-attachments/assets/whoami-rohan" />
<br>
<b>Figure 5.1: User verification on Rohan</b>
</div><br>

### Root Flag Capture

The root (administrator) flag was located in the standard administrator directory (_Figure 5.2_):

```powershell
cd C:\Users\theoden-adm
cat .\root-flag.txt
```

**Root Flag**: `57b7679d-f1bb-4e73-99b8-f604ca66f56d`

<div align="center">
<img src="https://github.com/user-attachments/assets/root-flag-rohan" />
<br>
<b>Figure 5.2: Root flag capture</b>
</div><br>

### User Flag Capture

The user flag was located in the theoden user's home directory (_Figure 5.3_):

```powershell
cd C:\Users
cat .\theoden\user-flag.txt
```

**User Flag**: `7bdaccea-74d9-417e-8efb-ffc1494d3604`

<div align="center">
<img src="https://github.com/user-attachments/assets/user-flag-rohan" />
<br>
<b>Figure 5.3: User flag capture</b>
</div><br>

Both flags were successfully captured, demonstrating complete compromise of the Rohan system through lateral movement and credential reuse.

## Clean Up

Following completion of the penetration test, proper cleanup procedures were followed:

* SSH session was cleanly terminated with `exit` command
* No persistent backdoors or modifications were made to the system
* All testing activities were documented for the security team
* Credentials used during testing were reported to system administrators for immediate rotation

**Recommended Immediate Actions for System Administrators:**

1. **Reset Compromised Passwords** - Immediately change passwords for:
   - `theoden` account on Shadowfax
   - `theoden-adm` account on Rohan
   - Any other accounts using similar passwords

2. **Review SSH Access** - Audit which accounts have SSH access enabled and restrict to only necessary accounts

3. **Audit Password Reuse** - Conduct organization-wide audit to identify and remediate password reuse

4. **Review Active Directory Accounts** - Examine all administrative accounts for predictable naming patterns

---

## Conclusion

This penetration test successfully demonstrated how a single compromised system with weak password practices can lead to widespread network compromise through lateral movement. The attack chain from Shadowfax to Rohan required no additional exploitation beyond credential harvesting and password cracking.

**Critical Success Factors:**

1. Root access on Shadowfax enabled password hash extraction
2. Weak password allowed offline cracking with common wordlist
3. Password reuse across systems enabled lateral movement
4. Predictable administrative account naming conventions enabled account discovery
5. SSH access to Windows system with administrative credentials provided full access

**Key Security Failures Identified:**

* Password reuse between Linux and Windows systems
* Weak password susceptible to dictionary attack
* Predictable administrative account naming (username-adm)
* Lack of multi-factor authentication on remote access services
* SSH enabled for administrative accounts without additional controls

The target organization must implement the recommendations outlined in this report to prevent similar attacks in the future. The ease with which lateral movement was achieved demonstrates the critical importance of proper password management and network segmentation.

---

## Attack Chain Summary

```
Shadowfax Compromise (AnyDesk RCE)
         ↓
GameOverlay Privilege Escalation → Root Access
         ↓
Password Hash Extraction (/etc/shadow)
         ↓
Offline Password Cracking (HashCat)
         ↓
Credential Harvesting (theoden:eowyn_rohan)
         ↓
Account Enumeration (theoden-adm)
         ↓
SSH Authentication (Password Reuse)
         ↓
Administrative Access to Rohan
         ↓
Flag Capture (Complete Compromise)
```

This attack demonstrates a realistic scenario where poor password hygiene and lack of proper security controls enable attackers to move laterally across an organization's network infrastructure.