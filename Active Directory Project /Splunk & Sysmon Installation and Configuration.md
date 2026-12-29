# Splunk & Sysmon Installation and Configuration

## Objective
Install and configure **Splunk Enterprise**, **Splunk Universal Forwarder**, and **Sysmon** to collect and monitor Windows security events.

## 1. Configure Ubuntu Server Network

On Ubuntu Server, configure the network settings according to the network diagram created earlier.

Edit the Netplan configuration file:

```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

Apply the network configuration:

```bash
sudo netplan apply
```

![Network Diagram](https://github.com/user-attachments/assets/dc987d59-2398-49f1-9462-49a7f2b03d71)

## 2. Install Splunk Enterprise

### Download Splunk

On the host machine:

1. Visit the [Splunk Enterprise Download Page](https://www.splunk.com/en_us/download/splunk-enterprise.html).
2. Download the Linux package.

### Configure VirtualBox Shared Folder

On Ubuntu Server, install the VirtualBox Guest Utilities:

```bash
sudo apt-get install virtualbox-guest-utils
```

In VirtualBox:

1. Open the VM settings.
2. Navigate to Shared Folders.
3. Add a shared folder.
4. Select the folder containing the Splunk installation package (`AD_project`).
5. Enable Auto-mount if desired.

Reboot the VM:

```bash
sudo reboot
```

Add the Splunk user to the `vboxsf` group:

```bash
sudo adduser splunk vboxsf
```

### Mount the Shared Folder

Create a mount point:

```bash
mkdir share
```

Mount the shared folder:

```bash
sudo mount -t vboxsf -o uid=1000,gid=1000 AD_project share/
```

Navigate to the shared directory and verify its contents:

```bash
cd share
ls -al
```

### Install Splunk

Install the downloaded Splunk package:

```bash
sudo dpkg -i splunk-*.deb
```

![Splunk Installation](https://github.com/user-attachments/assets/542806e1-9cef-4a65-a8b3-646bdadb3ca3)

### Start Splunk

Navigate to the Splunk installation directory:

```bash
cd /opt/splunk/
```

Switch to the Splunk user:

```bash
sudo -u splunk bash
```

Navigate to the `bin` directory:

```bash
cd bin
```

Start Splunk:

```bash
./splunk start
```

Follow the initial setup instructions.

![Splunk Startup](https://github.com/user-attachments/assets/10c26ae0-6196-4ea0-b862-280ae228a624)

## 3. Install Splunk Universal Forwarder on Windows 10

On the Windows 10 target machine:

1. Rename the machine to identify it as the target.
2. Configure its IP address to `192.168.1.23`.
3. Open a browser and access the Splunk Enterprise web interface:

   `http://192.168.1.21:8000`

4. Download the [Splunk Universal Forwarder](https://www.splunk.com/en_us/download/universal-forwarder.html).

## 4. Configure Splunk Universal Forwarder

During the Universal Forwarder installation:

1. Select **An on-premises Splunk Enterprise instance**.
2. Skip the Deployment Server configuration.
3. Configure the Receiving Indexer:

   - **Host/IP Address:** `192.168.1.21`
   - **Receiving Port:** `9997`

   The Splunk server IP is `192.168.1.21`.

## 5. Install and Configure Sysmon

On the Windows 10 target machine, install Sysmon.

For the installation and configuration steps, refer to:

[Sysmon Installation Guide](https://github.com/noor-nas24/SOC-project-/blob/dd7428f7eb8d4cefd2144cb62a73d27340da90e0/Wazuh%20SIEM%20/Sysmon.md)

### Configure Inputs.conf

Navigate to the Splunk Universal Forwarder configuration directory.

<img width="831" height="26" alt="image" src="https://github.com/user-attachments/assets/6192eea9-a098-4d8a-b3ba-09a344d6a439" />


Create an `inputs.conf` file inside the `local` folder.

The configuration file will define which Windows event logs Splunk Universal Forwarder collects.

For additional configuration guidance, refer to:

[Active Directory Project – MyDFIR](https://github.com/MyDFIR/Active-Directory-Project)

Restart the Splunk Universal Forwarder service after applying the configuration changes.

![Universal Forwarder Configuration](https://github.com/user-attachments/assets/f5915d9a-c918-42df-8d85-29f98ee53545)

## 6. Configure Splunk Enterprise

### Create a New Index

On the Splunk Web interface:

1. Navigate to **Settings**.
2. Select **Indexes**.
3. Click **New Index**.
4. Enter the index name and save the configuration.

![Create Splunk Index](https://github.com/user-attachments/assets/49585a0d-1f71-4b5f-bc44-f122a53fda66)

### Enable Receiving Data

To allow Splunk Enterprise to receive data from the Universal Forwarder:

1. Navigate to **Settings**.
2. Select **Forwarding and Receiving**.
3. Under **Receive Data**, click **Configure Receiving**.
4. Add the receiving port:

   `9997`

5. Save the configuration.

---

## 7. Verify Data Collection

After completing the configuration, verify that:

- Splunk Universal Forwarder is running on Windows 10.
- Sysmon is installed and generating events.
- Splunk Enterprise is listening on port `9997`.
- The Windows event logs are being forwarded to Splunk.
- Events are searchable in the configured index.

