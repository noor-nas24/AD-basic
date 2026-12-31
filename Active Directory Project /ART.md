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
index=endpoint jon EventId=4625
```
You can see that the same event happened multiple times in the same time, which means we have Brut force attck 

<img width="721" height="637" alt="Screenshot 2026-12-31 145736" src="https://github.com/user-attachments/assets/27dc71cc-574d-446f-b278-df1463502c5d" />

```
index=endpoint jon EventId=4624
```
<img width="600" height="376" alt="Screenshot 2026-12-31 150149" src="https://github.com/user-attachments/assets/c4e653ef-2414-4a66-bc6f-6e1944b6a2a1" />




on Windows 10 
1. excluse the c:/ folder from protection [go to windows security-->viruse & threat protection--exclusion-->add exclution-->chose c folder ]
2. On PowerShell:
``` 
IEX (IWR 'https://raw.githubusercontent.com/redcanaryco/invoke-atomicredteam/master/install-atomicredteam.ps1' -UseBasicParsing)
   Install-AtomicRedTeam -getAtomics 
  ```

  3. Go to the folder to see the techniques there
<img width="585" height="32" alt="image" src="https://github.com/user-attachments/assets/8a454bf4-d40d-4859-bca7-165f7c8c74e9" />

4. to use it

   ```
   Invoke-AtomicTest T1136.001

   ```

   <img width="687" height="696" alt="image" src="https://github.com/user-attachments/assets/f6a693fb-e89a-4365-8efc-536c95c88c77" />
