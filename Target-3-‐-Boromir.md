***
<div align="center">
░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░<br>
░░░░░░░░██████╗░░█████╗░██████╗░░█████╗░███╗░░░███╗██╗██████╗░<br>
░░░░░░░░██╔══██╗██╔══██╗██╔══██╗██╔══██╗████╗░████║██║██╔══██╗<br>
░░░░░░░░██████╦╝██║░░██║██████╔╝██║░░██║██╔████╔██║██║██████╔╝<br>
░░░░░░░░██╔══██╗██║░░██║██╔══██╗██║░░██║██║╚██╔╝██║██║██╔══██╗<br>
░░░░░░░░██████╦╝╚█████╔╝██║░░██║╚█████╔╝██║░╚═╝░██║██║██║░░██║<br>
░░░░░░░░╚═════╝░░╚════╝░╚═╝░░╚═╝░╚════╝░╚═╝░░░░░╚═╝╚═╝╚═╝░░╚═╝<br>
░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░<br>
░░░░░░░░░██████╗░███████╗██████╗░░█████╗░██████╗░████████╗░░░░<br>
░░░░░░░░░██╔══██╗██╔════╝██╔══██╗██╔══██╗██╔══██╗╚══██╔══╝░░░░<br>
░░░░░░░░░██████╔╝█████╗░░██████╔╝██║░░██║██████╔╝░░░██║░░░░░░░<br>
░░░░░░░░░██╔══██╗██╔══╝░░██╔═══╝░██║░░██║██╔══██╗░░░██║░░░░░░░<br>
░░░░░░░░░██║░░██║███████╗██║░░░░░╚█████╔╝██║░░██║░░░██║░░░░░░░<br>
░░░░░░░░░╚═╝░░╚═╝╚══════╝╚═╝░░░░░░╚════╝░╚═╝░░╚═╝░░░╚═╝░░░░░░░<br>
░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░<br>
<h3>Authors: Isaiah River</h3>
</div>

<div align="center">
<h1>Table of Contents</h1>
</div>

* [System information](#system-information)
* [Introduction](#introduction)
    * [Objectives](#objectives)
    * [Summary](#summary)
    * [Recommendations](#recommendations)
* [Scanning & Service Enumeration](#scanning--service-enumeration)
* [Vulnerability Detection](#vulnerability-detection)
* [Foothold](#foothold)
* [Privilege Escalation](#privilege-escalation)
* [Capturing User Flags](#capturing-user-flags)
* [Clean Up](#clean-up)

## System information
| **Target Name:**      | _boromir.rivendell.org_ |
|-----------------------|-------------------------|
| **Operating System:** | _Ubuntu Linux_          |
| **IP Address:**       | _10.0.6.51_             |
| **Open Ports:**       | _22/tcp, 80/tcp_        |

## Introduction

### Objectives
The primary objectives of this penetration test were to:

* Assess the security posture of the target system (Boromir) within the Rivendell network
* Identify potential vulnerabilities in web applications and network configurations
* Demonstrate remote code execution techniques through WebSVN exploitation
* Evaluate privilege escalation possibilities through credential reuse
* Document the attack path from external access through network pivoting
* Provide actionable recommendations for security improvements

### Summary
This penetration test successfully compromised the target system through a multi-stage attack involving network pivoting and exploitation of multiple vulnerabilities across two systems. The assessment revealed critical security weaknesses that allowed for complete system compromise, including:

* Successful compromise of the Rivendell firewall through WordPress plugin vulnerabilities
* Network pivoting to access the internal Boromir system
* Exploitation of WebSVN remote code execution vulnerability
* Discovery of unprotected credential files containing password hashes
* Password hash cracking using common wordlists
* Privilege escalation through improper root credential configuration
* Complete administrative access to the target system

### Recommendations

Based on the findings of this vulnerability assessment, the following recommendations should be implemented immediately:

#### High Priority:

1. **Update Web Applications** - Upgrade WordPress and all plugins to the latest versions to address known vulnerabilities
2. **Secure Credential Storage** - Remove all plaintext credentials and password hashes from world-readable files and directories
3. **Update WebSVN** - Upgrade WebSVN to the latest version or replace with a more secure alternative to patch remote code execution vulnerabilities
4. **Password Policy Enforcement** - Implement strong password policies and eliminate password reuse across different accounts and systems
5. **Root Access Controls** - Configure proper sudo policies to prevent users from directly accessing root accounts with their own credentials

#### Medium Priority:

1. **Network Segmentation** - Implement proper network segmentation to isolate critical systems from compromised networks
2. **File Permission Auditing** - Conduct comprehensive audits of file permissions to ensure sensitive files are properly protected
3. **Administrative Interface Protection** - Restrict access to administrative interfaces through network-level controls and strong authentication
4. **Monitoring and Logging** - Deploy comprehensive logging and monitoring for administrative actions and authentication attempts
5. **Regular Security Assessments** - Establish routine vulnerability assessments and penetration testing to identify security gaps

#### Low Priority:

1. **Information Disclosure Mitigation** - Remove unnecessary system information from public-facing web interfaces
2. **Account Management** - Implement regular reviews of user accounts and access privileges
3. **Security Awareness Training** - Conduct employee training on secure credential management and password security best practices

## Scanning & Service Enumeration

The enumeration phase began with reconnaissance of the Rivendell network firewall, as the target system (Boromir) was located on an internal network segment requiring pivoting through fw-rivendell.shire.org. Using `nslookup` confirmed the firewall domain resolves to IP address `10.0.5.250` (_Figure 1.1_).

<div align="center">
<img width="465" height="203" alt="image" src="https://github.com/user-attachments/assets/b1f190cf-34cb-4d45-b17d-af6f2fd03c56" />
<br>
<b>Figure 1.1: DNS resolution for fw-rivendell.shire.org</b> 
</div><br>

Initial `nmap` scans of the firewall revealed several open TCP ports (_Figure 1.2_):

* Port 22: OpenSSH 8.9p1 (Ubuntu)
* Port 80: Apache httpd 2.4.52 (WordPress installation)
* Port 2222: OpenSSH 8.4p1

<div align="center">
<img width="970" height="744" alt="image" src="https://github.com/user-attachments/assets/33cd64d3-e23a-4975-bb34-90f7f9ea7de7" />
<br>
<b>Figure 1.2: `nmap` scan results for fw-rivendell showing open ports and services</b>
</div><br>

Web application discovery on port 80 revealed a WordPress-based community news site titled "Rivendell Community News" with the tagline "Middle Earth News with an Elvish touch." Further enumeration identified the site was running WordPress 5.8 with potentially outdated plugins.

After establishing access through the Rivendell firewall, scanning of the internal Boromir target was conducted. The target system revealed standard services on ports 22 (SSH) and 80 (HTTP), with additional web applications requiring authenticated access.

## Vulnerability Detection

Following the enumeration phase, analysis of both the Rivendell firewall and Boromir target system revealed security flaws spanning multiple applications and configurations. The assessment identified an attack chain that could lead to complete system compromise.

**Primary Vulnerabilities Identified:**

1. **WordPress Plugin Vulnerability (Rivendell)**
   * **Location**: fw-rivendell.shire.org WordPress installation
   * **Severity**: Critical
   * **Description**: Outdated WordPress plugins containing known vulnerabilities allowing unauthorized administrative account creation
   * **Impact**: Complete access to WordPress backend, credential harvesting capabilities

2. **Credential Exposure (Rivendell)**
   * **Severity**: High
   * **Description**: Database credentials and user passwords stored in accessible WordPress configuration files
   * **Impact**: Credential reuse enabling lateral movement to other systems

3. **WebSVN Remote Code Execution (Boromir)**
   * **Location**: boromir.rivendell.org WebSVN installation
   * **Severity**: Critical
   * **Description**: WebSVN version contains remote code execution vulnerability allowing malicious payload injection
   * **Impact**: Unprivileged shell access to target system

4. **Insecure Credential Storage (Boromir)**
   * **Location**: `/etc/svn-auth-accounts`
   * **Severity**: Critical
   * **Description**: Password hashes stored in world-readable configuration files without proper access controls
   * **Impact**: Credential extraction and offline password cracking

5. **Improper Privilege Configuration (Boromir)**
   * **Severity**: Critical
   * **Description**: User account password can be used to directly access root account via `su root` command
   * **Impact**: Immediate privilege escalation to administrative access

6. **Password Reuse Across Systems**
   * **Severity**: High
   * **Description**: Same credentials used across multiple accounts and systems
   * **Impact**: Lateral movement and privilege escalation across network

By leveraging these vulnerabilities, complete system compromise was achievable through the following attack chain:
1. Exploit WordPress plugin vulnerability to create administrative account
2. Install web shell plugin to harvest credentials
3. Use harvested credentials to establish SSH access to Rivendell
4. Pivot through Rivendell network to access Boromir web applications
5. Exploit WebSVN remote code execution to establish initial foothold
6. Extract and crack password hashes from unprotected configuration files
7. Use cracked credentials to escalate privileges to root access

## Foothold

The initial system compromise required a multi-stage approach beginning with exploitation of the Rivendell firewall, followed by network pivoting to reach the internal Boromir target. The Rivendell WordPress site was accessed via web browser at `http://10.0.5.250`, revealing the "Rivendell Community News" interface (_Figure 3.1_).

<div align="center">
<img width="1512" height="853" alt="image" src="https://github.com/user-attachments/assets/41cab200-2a4c-450e-b306-768d3b474889" />
<br>
<b>Figure 3.1: Rivendell Community News WordPress site</b>
</div><br>

Initial reconnaissance identified the WordPress installation was running version 5.8 with outdated plugins. Research revealed that specific plugin versions contained vulnerabilities allowing unauthorized administrative account creation without authentication.

An [exploit](https://www.exploit-db.com/exploits/50378) targeting the vulnerable WordPress plugin was executed to create a new administrative user account (_Figure 3.2_):

```bash
# Modify credentials
nano wordpress_plugin_exploit.py

# Execute exploit
python3 wordpress_plugin_exploit.py http://10.0.5.250
```

<div align="center">
<img width="729" height="1222" alt="image" src="https://github.com/user-attachments/assets/51e827b2-bedf-497e-8cbf-0e1314965c64" />
<br>
<b>Figure 3.2: WordPress plugin exploit creating administrative account</b>
</div><br>

With administrative access to the WordPress backend, a malicious plugin providing web shell functionality was uploaded and activated. The WPTerm plugin, which provides a web-based terminal interface, was obtained and installed through the WordPress plugin installation interface (_Figure 3.3_).

The installation process involved the following steps:

1. Navigate to the WordPress admin panel at `http://10.0.5.250/wp-admin/`
2. Authenticate using the previously created administrative credentials
3. Access **Plugins → Add New → Upload Plugin**
4. Upload the WPTerm plugin ZIP file
5. Activate the plugin through the WordPress plugins interface

Once activated, the WPTerm web shell was accessible through the WordPress admin menu under **Tools → WPTerm**. This shell, accessed through the WPTerm plugin interface, provided command execution capabilities on the underlying system (_Figure 3.3_).

<div align="center">
<img width="1290" height="798" alt="image" src="https://github.com/user-attachments/assets/1487335e-6251-4ced-8b5a-7d6877cea962" />
<br>
<b>Figure 3.3: WPTerm web shell interface providing command execution</b>
</div><br>

Through the web shell, the file system was enumerated to locate sensitive configuration files. Commands were executed to explore the WordPress installation directory and examine the `wp-config.php` file (_Figure 3.4_):

```bash
pwd
ls -la
cat wp-config.php
```

Through the web shell, sensitive files were enumerated, revealing WordPress database configuration containing credentials. The `wp-config.php` file exposed database credentials and importantly, revealed that the user `elrond` had SSH access to the system with credentials that matched the database password.

Using the harvested credentials, SSH access was established to the Rivendell system (_Figure 3.4_):

```bash
ssh elrond@10.0.5.250
```

<div align="center">
<img width="1468" height="836" alt="image" src="https://github.com/user-attachments/assets/5b55e4c6-4361-456a-ab90-c001fdd67ff0" />
<br>
<b>Figure 3.4: SSH access established as elrond user</b>
</div><br>

From the compromised Rivendell system, network pivoting was required to access the internal Boromir target. A dynamic SSH tunnel was established to route traffic through the Rivendell system (_Figure 3.5_):

```bash
ssh -L 4321:10.0.6.51:80 elrond@10.0.5.250
```

<div align="center">
<img src="https://github.com/user-attachments/assets/boromir-ssh-tunnel" />
<br>
<b>Figure 3.5: Dynamic SSH tunnel configuration for network pivoting</b>
</div><br>

With the proxy established, the internal Boromir web server at `10.0.6.51` became accessible. Initial reconnaissance through the proxy revealed a directory listing at `http://localhost:4321` when configured through the SOCKS proxy (_Figure 3.6_).

<div align="center">
<img src="https://github.com/user-attachments/assets/boromir-web-index" />
<br>
<b>Figure 3.6: Boromir web server directory listing accessed through SSH tunnel</b>
</div><br>

Navigation to the `websvn` directory revealed a WebSVN installation, which is a web-based subversion repository viewer. Research identified that the installed WebSVN version contained a critical remote code execution vulnerability allowing arbitrary command injection through crafted repository requests.

To exploit the WebSVN vulnerability, a malicious Python script was hosted on the attacking machine containing a reverse shell payload. The WebSVN interface was manipulated to fetch and execute this payload (_Figure 3.7_):

```bash
# Start Python HTTP server on attacking machine
python3 -m http.server 8000

# Craft malicious WebSVN request
curl -x socks5://localhost:8080 "http://10.0.6.51:8080/websvn/[exploit_path]"
```

<div align="center">
<img src="https://github.com/user-attachments/assets/boromir-websvn-exploit" />
<br>
<b>Figure 3.7: WebSVN exploitation delivering reverse shell payload</b>
</div><br>

A `netcat` listener was configured to receive the reverse shell connection:

```bash
nc -nlvp 4444
```

Upon executing the modified WebSVN request, a reverse shell connection was successfully established, providing command-line access to the Boromir system with `bash-4.2$` shell privileges (_Figure 3.8_).

<div align="center">
<img src="https://github.com/user-attachments/assets/boromir-reverse-shell" />
<br>
<b>Figure 3.8: Successful reverse shell establishment on Boromir target</b>
</div><br>

Initial system enumeration revealed the shell was running with limited user privileges. Further reconnaissance was required to identify privilege escalation vectors.

## Privilege Escalation

With initial access established through the WebSVN exploit, privilege escalation was required to achieve root access on the Boromir system. System enumeration focused on identifying misconfigurations and credential storage locations.

Exploration of the `/etc` directory revealed numerous configuration files. Of particular interest was the `svn-auth-accounts` file, which contained authentication credentials for the subversion system (_Figure 4.1_).

<div align="center">
<img src="https://github.com/user-attachments/assets/boromir-svn-auth-file" />
<br>
<b>Figure 4.1: Discovery of svn-auth-accounts file containing password hash</b>
</div><br>

Examination of the file revealed it was world-readable and contained the following entry:

```
boromir:$apr1$dPEVRIP$33jd0o1KAzXVVJaSPDwCV/
```

The hash format was identified as Apache MD5 (APR1), commonly used by Apache httpd for authentication. This hash was extracted and prepared for offline cracking.

The password hash was saved to a file on the attacking machine and subjected to password cracking using `hashcat` with the RockYou wordlist (_Figure 4.2_):

```bash
echo '$apr1$dPEVRIP$33jd0o1KAzXVVJaSPDwCV/' > boromir.txt
hashcat -m 1600 boromir.txt /usr/share/wordlists/rockyou.txt.gz
```

<div align="center">
<img src="https://github.com/user-attachments/assets/boromir-hashcat-cracking" />
<br>
<b>Figure 4.2: Hashcat password cracking process</b>
</div><br>

The password was successfully cracked within minutes, revealing the plaintext credential: `boromir1984`

With the cracked password, an SSH connection was established to the Boromir system using the legitimate `boromir` user account (_Figure 4.3_):

```bash
ssh boromir@10.0.6.51
```

<div align="center">
<img src="https://github.com/user-attachments/assets/boromir-ssh-login" />
<br>
<b>Figure 4.3: SSH authentication as boromir user</b>
</div><br>

Based on observed patterns from the Rivendell compromise where password reuse was prevalent, privilege escalation was attempted using the `su root` command with the same password that was used for the boromir account (_Figure 4.4_):

```bash
su root
# Password: boromir1984
```

<div align="center">
<img src="https://github.com/user-attachments/assets/boromir-su-root" />
<br>
<b>Figure 4.4: Successful privilege escalation to root access</b>
</div><br>

The privilege escalation was immediately successful, indicating a critical misconfiguration where the root account used the same password as the boromir user account. This represents a severe security vulnerability as it completely negates any privilege separation controls.

With root access obtained, the `whoami` command confirmed administrative privileges, and full system access was achieved.

## Capturing User Flags

With root privileges obtained through password reuse exploitation, system flags were accessible throughout the file system. The elevated shell provided full administrative access to the Ubuntu system running on Boromir (_Figure 5.1_).

<div align="center">
<img src="https://github.com/user-attachments/assets/boromir-root-shell" />
<br>
<b>Figure 5.1: Root shell access confirmation</b>
</div><br>

User flag capture was achieved using standard file system navigation. The user-level flag was located in the boromir user's home directory (_Figure 5.2_):

```bash
whoami
cd /home/boromir
ls -la
cat user-flag.txt
```

**User Flag**: `138de8b8-727b-4d84-b617-9db92fe37574`

<div align="center">
<img src="https://github.com/user-attachments/assets/boromir-user-flag" />
<br>
<b>Figure 5.2: User flag capture</b>
</div><br>

Root flag capture followed standard privilege escalation flag retrieval procedures. Navigation to the root home directory and file enumeration revealed the system's root flag (_Figure 5.3_):

```bash
cd /root
ls -la
cat root-flag.txt
```

**Root Flag**: `b5856d7f-17c4-4501-b343-fa58aa4ffc10`

<div align="center">
<img src="https://github.com/user-attachments/assets/boromir-root-flag" />
<br>
<b>Figure 5.3: Root flag capture</b>
</div><br>

Additional reconnaissance of the root directory revealed configuration files including `anaconda-ks.cfg` and `root-flag.txt`, confirming complete administrative access to all system resources.

## Clean Up

Following completion of the penetration test, all traces of compromise were removed from both the Rivendell and Boromir systems. The following cleanup actions were performed:

* All reverse shell sessions were properly terminated
* SSH tunnels and proxy configurations were shut down
* The malicious WordPress plugin (WPTerm) was deactivated and removed from the Rivendell system
* The unauthorized administrative WordPress account was documented for client remediation
* Modified system passwords were documented for client password reset procedures
* No persistent backdoors or unauthorized access methods were left on either system
* All testing tools and payloads were removed from the attacking machine's session logs
* Network configurations were restored to pre-testing state

Both target systems were left in a state requiring only account cleanup and password reset by system administrators to restore normal secure operations. The client was provided with a complete list of created accounts, modified configurations, and recommended remediation steps.