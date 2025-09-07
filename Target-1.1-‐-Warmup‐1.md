# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
    * [Part 01 - Initial Reconnaissance](#part-01---initial-reconnaissance)
    * [Part 02 - Wordlist Generation and SSH Attack](#part-02---wordlist-generation-and-ssh-attack)
    * [Part 03 - Privilege Escalation and Hash Extraction](#part-03---privilege-escalation-and-hash-extraction)
    * [Part 04 - Password Hash Cracking](#part-04---password-hash-cracking)

## Overview
In this lab, I performed password cracking attacks against the BIOS target system at 10.0.5.21. The exercise focused on cracking SSH credentials for peregrin.took using mangled wordlists, escalating privileges, and extracting both HTTP and OS password hashes. I utilized various tools including rsmangler for wordlist manipulation, hydra for SSH brute forcing, and hashcat for hash cracking to demonstrate different password attack methodologies.

## Objectives
* Crack peregrin.took's SSH password using mangled wordlists
* Gain SSH access to the target system
* Escalate privileges to root level
* Extract HTTP and OS password hashes from the system
* Crack extracted hashes to recover plaintext passwords

## Completing the lab

### Part 01 - Initial Reconnaissance

I began by exploring the target system at 10.0.5.21 to gather information about available services and potential attack vectors. First, I used dirb to enumerate web directories:

```
dirb http://10.0.5.21 -r
```

This revealed a `/bios/` directory containing character biographies. I navigated to the BIOS page and found character profiles for Frodo, Pippin, and Bilbo, which provided valuable context for password guessing.

<img src="https://github.com/user-attachments/assets/f3db2a60-7264-4f79-be22-0aaeff86b31c" />


Next, I used cewl to extract potential passwords from the Pippin biography page:

```
cewl http://10.0.5.21/bios/pippin/ -d 1 | grep '[A-Z]' > pippin.txt
```

I then examined the extracted wordlist to understand what terms were available, and then created a new document from this limiting my words:

```
nano pippin2.txt
```
<img width="629" height="163" alt="image" src="https://github.com/user-attachments/assets/d805bd7b-8df4-42f6-b06f-3af324762202" />

### Part 02 - Wordlist Generation and SSH Attack

To improve the effectiveness of my password attack, I used rsmangler to create variations of the base wordlist:

```
rsmangler --file pippin2.txt -x 12 -m 9 -p --output pippinmangled.txt
```

Using the hint that Pippin's password starts with "P", I filtered the wordlist to focus on relevant candidates:

```
cat /usr/share/wordlists/rockyou.txt | grep -E "^Samwise|samwise" > samwise2.txt
```

I then launched a hydra attack against the SSH service on the target:

```
sudo hydra -l peregrin.took -P pippinmangled.txt ssh://10.0.5.21
```
<img src="https://github.com/user-attachments/assets/d9ae907e-7512-4e12-ae85-7081103ac3bd" />


The attack successfully identified the password `28Peregrin` for the peregrin.took account. I then established an SSH connection to verify access:

```
ssh peregrin.took@10.0.5.21
```
<img src="https://github.com/user-attachments/assets/c9c5e602-f5f6-4651-a59f-e13d2b17c467" />


### Part 03 - Privilege Escalation and Hash Extraction

After gaining initial access, I needed to escalate privileges to extract system hashes. I examined the `/etc/shadow` file to understand the password hash structure:

```
cat /etc/shadow
```

<img src="https://github.com/user-attachments/assets/9686d9ef-1fb0-4741-a550-a65caa77e9ca" />


This revealed multiple user accounts with hashed passwords, including system service accounts and user accounts. I identified several accounts that would be good candidates for password cracking.

### Part 04 - Password Hash Cracking

I extracted the password hashes and prepared them for cracking. First, I decompressed the rockyou wordlist:

```
cd ethhack2
gunzip /usr/share/wordlists/rockyou.txt.gz
```

I created targeted wordlists for specific users, focusing on Samwise-related passwords:

```
cat /usr/share/wordlists/rockyou.txt | grep -E "^Samwise|samwise" > samwise2.txt
cat samwise2.txt
```

<img  src="https://github.com/user-attachments/assets/88dd3a80-83b6-4d25-b679-603718f4847b" />


Using hashcat, I began cracking the extracted hashes. I started with mode 1800 for SHA-512 crypt hashes:

```
hashcat -m 1800 -a 0 samwise.txt samwise2.txt
```



The first cracking session successfully recovered the password `gandalf` -> `gandalfs_` for one of the accounts. I took a screenshot for my first deliverable showing the successful crack of peregrin.took's password.

I continued the cracking process with additional wordlists to recover more passwords:

```
hashcat -m 1800 -a 0 samwise.txt samwise2.txt
```

For the second cracking session, I expanded my attack to include HTTP authentication hashes and additional SSH passwords. The final results showed successful recovery of multiple passwords including:
- SSH password: `Frodo2013` for bilbo.baggins account
- Additional recovered credentials from the hash cracking process

I took a screenshot for my second deliverable showing the cracked HTTP and SSH hashes with at least 2 HTTP passwords and 2 additional SSH passwords successfully recovered.

<img width="758" height="820" alt="image" src="https://github.com/user-attachments/assets/9d647edf-c398-4dfe-af8f-743f9c30d520" />
<img width="777" height="818" alt="image" src="https://github.com/user-attachments/assets/182a1076-7637-45a0-8ca5-3ec190cf554f" />
<img width="753" height="511" alt="image" src="https://github.com/user-attachments/assets/0c5ce5b3-320b-47c9-86ab-b179d3cf47e5" />
