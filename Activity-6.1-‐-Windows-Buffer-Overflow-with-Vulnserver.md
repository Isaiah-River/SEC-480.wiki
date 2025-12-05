# Navigation
## Overview
## Objectives
## Completing the lab
### Part 01 - 
```bash
ping 
```
Deliverable 01 -
<img width="455" height="412" alt="{BB032723-75E4-42C8-9615-77AA90FDE835}" src="https://github.com/user-attachments/assets/3225eef7-f881-44d2-89fc-dcbe02bbcb74" />



Turn off firewall on `win-10`

```shell
Set-MPPreference -DisableRealtimeMonitoring $true
bcdedit /set "{current}" nx AlwaysOff
Restart-Computer
```

<img width="559" height="121" alt="{9BCCA843-4C44-4A28-89E8-6E4F5D6134BF}" src="https://github.com/user-attachments/assets/9a29cbfa-8db1-4deb-8f37-2fbcf4d3bd44" />


Download and install immunity debugger

<img width="416" height="284" alt="{A9BC59B7-F1F0-4102-939A-52FE91679B5F}" src="https://github.com/user-attachments/assets/257f5e05-4a07-483e-a430-4a62da4f5271" />

Run Vuln server

```shell
ipconfig
```

<img width="536" height="285" alt="{2F6D5B05-5DA6-47CF-89E7-749949DC437B}" src="https://github.com/user-attachments/assets/7cb4179c-0187-45b3-82fb-a8a8466beedf" />

```bash
sudo nmap -sT -p 9999 10.0.17.74
sudo nmap -sT -sV -p 9999 10.0.17.74
```

<img width="773" height="454" alt="{8CE1F5B9-9EC4-4BF1-8A72-B03EE8845A25}" src="https://github.com/user-attachments/assets/b5ea3083-bfab-4eed-bac8-979a31790529" />


```shell
wget https://raw.githubusercontent.com/corelan/mona/master/mona.py
cp .\mona.py 'C:\Program Files (x86)\Immunity Inc\Immunity Debugger\PyCommands\'
```

<img width="806" height="231" alt="{0AC6D959-933C-4AA5-87FA-88049B821588}" src="https://github.com/user-attachments/assets/89ac476a-6bfd-4aae-b83d-ade04c9ce397" />

```bash
nc -nv 10.0.17.74

# Within Vulnerability Server
HELP
TRUN 123
```
<img width="425" height="389" alt="{54C7BCFA-D4BA-400D-987B-F51FD4BDB570}" src="https://github.com/user-attachments/assets/7b7c4895-ea48-4004-8644-f2c1cea9bffd" />

Open Immunity Debugger `File > Open > vulnserver.exe`

<img width="1027" height="726" alt="{B5793FEE-08FC-47F3-A27B-7FD89EB71750}" src="https://github.com/user-attachments/assets/fd6a6100-a906-401b-940f-c11f59fe1817" />

If it keeps terminating `File > Attach > vulnserver.exe` 

Within the bar at the bottom:

```
!mona modules
```

<img width="1013" height="563" alt="{7AE9FC98-9AFB-472A-B43F-EA697BABEDD9}" src="https://github.com/user-attachments/assets/27128e89-1118-4dba-af8a-b540859c2aec" />


Create fuzzer1.py

```bash
python2 fuzzer1.py
```

<img width="364" height="535" alt="{A945DA0A-07AA-4352-A071-6A1D4FB17387}" src="https://github.com/user-attachments/assets/8d422b43-1d98-444c-95dd-5ae34c7d2180" />

<img width="649" height="314" alt="{DFBBC472-AA7C-40A5-9680-7CAF64289EC9}" src="https://github.com/user-attachments/assets/884353a9-387d-48ee-866f-b8c197dbb8fd" />

