The project focuses on three main objectives:

1. Simulate and investigate suspicious RDP authentication activity.
2. Monitor and analyze Windows security events using Splunk.
3. Use Atomic Red Team (ART) to simulate MITRE ATT&CK techniques and evaluate security detection capabilities.

## 1. Lab Environment Setup

### Windows Server – Domain Controller

- Installed Windows Server.
- Installed and configured Active Directory Domain Services (AD DS).
- Created an Active Directory domain.
- Created two Organizational Units (OUs).
- Created two domain user accounts.

### Windows 10 – Domain Client

- Joined Windows 10 to the Active Directory domain.
- Enabled Remote Desktop.
- Added the two domain users to the Remote Desktop Users group.

**Active Directory setup documentation:** [View AD Configuration PDF](https://github.com/noor-nas24/AD-basic/blob/3e426b31a23d1e4c90d5f21dfd1bd672fbf23e2c/AD..pdf)

## 2. RDP Authentication Testing from Kali Linux

### Kali Linux Preparation

Updated the system:

```bash
sudo apt-get update && sudo apt-get upgrade -y
```

Created a project directory:

```bash
mkdir ad-project
```

Installed Crowbar for controlled authentication testing in the isolated lab:

```bash
sudo apt-get install -y crowbar
```

### Authentication Monitoring

Performed an authorized RDP authentication test against the Windows 10 lab machine.

The objective was to generate authentication events and investigate them in Splunk.

<details>
<summary>Screenshot – RDP testing</summary>

![RDP testing](https://github.com/user-attachments/assets/b3596ce2-6d95-4182-a9a1-b025bb6faaff)

</details>

## 3. Monitoring Windows Events with Splunk

After generating authentication events, I moved to Splunk to investigate the collected Windows telemetry.

### Initial Search

```spl
index=endpoint jon
```

This search helps identify events associated with the user account `jon`.

![Initial Splunk search](https://github.com/user-attachments/assets/7a0720f6-75bc-4d8a-a9b0-227ade5f226e)

### Investigating Failed Logon Attempts

Windows Event ID **4625** represents a failed logon attempt.

```spl
index=endpoint jon EventCode=4625
```

The search returned multiple failed authentication events.

Repeated failures within a short period can indicate a possible brute-force attempt.

![Failed logon events](https://github.com/user-attachments/assets/27dc71cc-574d-446f-b278-df1463502c5d)

### Investigating Successful Logons

Windows Event ID **4624** represents a successful logon.

```spl
index=endpoint jon EventCode=4624
```

This search helps identify successful authentication activity.

![Successful logon events](https://github.com/user-attachments/assets/c4e653ef-2414-4a66-bc6f-6e1944b6a2a1)

### What Did I Learn?

By investigating these events, I learned how to:

- Identify failed authentication attempts.
- Detect repeated login failures.
- Investigate successful logons.
- Correlate authentication events in Splunk.
- Recognize patterns that may indicate suspicious authentication activity.

**Important Windows Event IDs:**

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |

Reference: [Ultimate Windows Security – Windows Event ID Database](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/)

## 4. Atomic Red Team (ART)

### What Is Atomic Red Team?

[Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) is an open-source testing framework that allows security professionals to simulate activities associated with MITRE ATT&CK techniques.

It helps evaluate whether security monitoring tools can detect specific suspicious activities.

### Why Use Atomic Red Team?

Imagine working as a SOC Analyst in an organization that uses:

- Microsoft Defender
- Splunk SIEM
- Wazuh
- EDR solutions

You want to answer an important question:

**Can our security tools detect suspicious activities performed on our systems?**

Instead of waiting for a real security incident, Atomic Red Team allows defenders to perform controlled tests and investigate the resulting telemetry.

### How Does It Work?

Atomic Red Team organizes tests according to the MITRE ATT&CK framework.

Each test represents a specific technique or sub-technique that can be simulated in an authorized testing environment.

### Installation and Configuration

On the Windows 10 lab machine:

1. Review the official Atomic Red Team installation instructions.
2. Prepare an isolated testing environment.
3. Ensure Windows Defender and other security controls remain enabled. Do not exclude the entire C:\ drive.
4. Install the Invoke-AtomicRedTeam framework and download the Atomic tests using the official documentation.

Official repository: [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team)

### Exploring the Atomic Tests

After installation, navigate to the Atomic Red Team folder to explore the available technique folders and test files.

![Atomic Red Team files](https://github.com/user-attachments/assets/8a454bf4-d40d-4859-bca7-165f7c8c74e9)

## 5. Simulating MITRE ATT&CK Techniques

### Test 1 – T1136.001: Create Account – Local Account

**MITRE ATT&CK Technique:** T1136.001

This technique describes the creation of a local account on a compromised or targeted system.

For this lab, I used the Atomic Red Team test to simulate local account creation.

The test created a local account named:

`NewLocalUser`

![Local account creation test](https://github.com/user-attachments/assets/f6a693fb-e89a-4365-8efc-536c95c88c77)

### Monitoring the Activity in Splunk

After running the test, I searched Splunk for the new username:

```spl
index=endpoint NewLocalUser
```
<img width="577" height="292" alt="image" src="https://github.com/user-attachments/assets/6beac8b0-347e-44fa-963f-f65478407c75" />


### What Did I Learn?

This test demonstrated how account creation activity can be monitored through Windows telemetry.

From a SOC perspective, unexpected account creation may indicate suspicious activity, especially when performed by an unexpected user or outside normal administrative procedures.

### Test 2 – T1059.001: Command and Scripting Interpreter – PowerShell

**MITRE ATT&CK Technique:** T1059.001

PowerShell is a legitimate Windows administration tool. However, attackers can also abuse it to execute commands and perform suspicious activities.

This technique covers the use of PowerShell as a command execution and scripting interpreter.

Examples of activities associated with this technique include:

- Executing commands through PowerShell.
- Running PowerShell scripts.
- Using PowerShell to interact with system resources.

I used Atomic Red Team to explore this technique in my lab.

![PowerShell Atomic test](https://github.com/user-attachments/assets/43f92467-ed12-4b9f-bad5-3a07ff4e1f13)

![PowerShell test result](https://github.com/user-attachments/assets/dfce2d21-df31-4141-b8c3-37ce55c7e236)

## 6. Project Learning Outcomes

Through this project, I gained practical experience with:

- Installing and configuring Active Directory Domain Services.
- Creating Organizational Units and domain users.
- Joining Windows clients to an Active Directory domain.
- Understanding RDP authentication events.
- Investigating Windows Event IDs 4624 and 4625.
- Using Splunk to search and investigate Windows telemetry.
- Understanding the MITRE ATT&CK framework.
- Using Atomic Red Team to simulate attacker techniques.
- Investigating account creation and PowerShell activity.

