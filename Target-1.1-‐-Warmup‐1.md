# Navigation
## Overview
In this lab, we worked to pull login information from a target box.
## Objectives
## Completing the lab
### Part 01 -
To start the lab I pulled information from the target IP `10.0.5.21`
```
dirb http://10.0.5.21 -r
```

Open the bios 

<img width="1270" height="751" alt="{1CE83F78-BC45-437A-98F6-B9A771E16768}" src="https://github.com/user-attachments/assets/c958232c-779a-4ae5-a8d9-fb20b2f6cbac" />


# Pull actual words from the pippin file
```
cewl http://10.0.5.21/bios/pippin/ -d 1 | grep `[A-Z]' > pippin.txt
```