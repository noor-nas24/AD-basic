### After installing Windows Server and installing AD domain service on it and creating 2 ou's and 2 users and joining Windows 10 to the domain  
View this PDF file https://github.com/noor-nas24/AD-basic/blob/3e426b31a23d1e4c90d5f21dfd1bd672fbf23e2c/AD..pdf 

# Objective 
1. Brute-force attack with Kali
2. View telemetry with Splunk
3. Set up and install ART [Automatic red team]


# On Windows10 [target] enable remote desktop
1. Go to advanced settings & log in with administrator credentials
2. Remote tab -->allow mode ....-->select users-->add the 2 users who created befor

# On Kali, configure the network and ensure updates 

```
sudo apt-get update && sudo  apt-get upgrade -y
```

Creat new directory 
```
mkdir ad-project 
```
Install crowbar [Brute-force tool]

```
sudo apt-get install -y crowbar
```
I will use the rockyou file that is in Kali 

```
 cp rockyou.txt ~/Desktop/ad-project/
```
Will use the first 20 passwords

```
 head -n 20 rockyou.txt > password 

 crowbar -b rdp - u [user]  -C password.txt -s [ip target/32]  -n 1

```

<img width="917" height="102" alt="image" src="https://github.com/user-attachments/assets/b3596ce2-6d95-4182-a9a1-b025bb6faaff" />

go to Splunk and search for and look for Eventid 

```
index=endpoint jon 
```

<img width="577" height="286" alt="Screenshot 2026-12-31 145312" src="https://github.com/user-attachments/assets/7a0720f6-75bc-4d8a-a9b0-227ade5f226e" />


Search for every event on :https://www.ultimatewindowssecurity.com/


```
index=endpoint jon EventCode=4625
```
You can see that the same event happened multiple times at the same time, which means we have Brut force attck 

<img width="721" height="637" alt="Screenshot 2026-12-31 145736" src="https://github.com/user-attachments/assets/27dc71cc-574d-446f-b278-df1463502c5d" />

```
index=endpoint jon EvattCode=4624
```
<img width="600" height="376" alt="Screenshot 2026-12-31 150149" src="https://github.com/user-attachments/assets/c4e653ef-2414-4a66-bc6f-6e1944b6a2a1" />


# Install ART
Atomic Red Team is an open-source project used to test security controls by safely simulating real-world attacker techniques.

We use Atomic Red Team to check whether our security tools can detect attacker activities.
1. Why do we use it?
Imagine you are working as a SOC Analyst.

Your company uses:
- Microsoft Defender
- Splunk SIEM
- Wazuh
- EDR solutions
You want to know:

Can my security tools detect suspicious activities performed by an attacker?

Instead of waiting for a real attack, you can use Atomic Red Team to simulate specific techniques and observe how your security tools respond.
2. How does it work?
Atomic Red Team organizes tests based on MITRE ATT&CK techniques.


on Windows 10 
1. excluse the c:/ folder from protection [go to windows security-->viruse & threat protection--exclusion-->add exclution-->chose c folder ]
2. On PowerShell:
``` 
IEX (IWR 'https://raw.githubusercontent.com/redcanaryco/invoke-atomicredteam/master/install-atomicredteam.ps1' -UseBasicParsing)
   Install-AtomicRedTeam -getAtomics 
  ```

  3. Go to the folder to see the techniques there
<img width="585" height="32" alt="image" src="https://github.com/user-attachments/assets/8a454bf4-d40d-4859-bca7-165f7c8c74e9" />

4. To use it

   ```
   Invoke-AtomicTest T1136.001

   ```
   
ID: T1136.001 -->Create Account: Local Account as you see in the image; username: NewLocalUser 


   <img width="687" height="696" alt="image" src="https://github.com/user-attachments/assets/f6a693fb-e89a-4365-8efc-536c95c88c77" />
5. on Splunk 
```
index=endpoint NewLocalUser
```

<img width="577" height="292" alt="image" src="https://github.com/user-attachments/assets/6beac8b0-347e-44fa-963f-f65478407c75" />


That means ..... 


```
Invoke-AtomicTest  T1059.001

```

T1059.001 -->Command and Scripting Interpreter: PowerShell
It tests ways that PowerShell itself can be abused to run commands, which is one of the most common techniques attackers use.
This technique typically has several numbered sub-tests, such as:

Running a PowerShell command with an encoded (Base64) argument — mimics how attackers hide commands from casual inspection.
Downloading and executing a script or payload directly in memory (similar to the IEX (IWR ...) pattern you've been using yourself).
Using PowerShell to bypass execution policy or disable logging/AMSI.
Running a script from an unusual location, like a temp folder.


<img width="1115" height="52" alt="image" src="https://github.com/user-attachments/assets/43f92467-ed12-4b9f-bad5-3a07ff4e1f13" />


<img width="570" height="92" alt="image" src="https://github.com/user-attachments/assets/dfce2d21-df31-4141-b8c3-37ce55c7e236" />


