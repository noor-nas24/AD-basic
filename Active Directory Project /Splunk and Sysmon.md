# Objective
Install & configure Splunk and Sysmon

On Ubuntu Server, configure the network settings  according to the diagram you made before running this command 
```
sudo nano /etc/netplan/00-installer-config.yaml
```


<img width="631" height="347" alt="image" src="https://github.com/user-attachments/assets/dc987d59-2398-49f1-9462-49a7f2b03d71" />


```
sudo netplan apply
```


## Install Splunk 
On the host machine,  go to https://www.splunk.com/en_us/download/splunk-enterprise.html  and download Splunk for Linux  

On Ubuntu Server 

```
sudo apt-get install virtualbox-guest-additions.iso

sudo apt-get install virtualbox-guest-utils
```
In the VM settings, add a shared folder from the device icon and select the folder where Splunk is saved  [AD_project]


On Ubuntu Server 
```
sudo reboot
```

Add the user to the vboxsf group

```
sudo adduser [splunk] vboxsf
```
# mount share directory 
```
mkdir share
```
```
sudo mount -t vboxsf -o uid=1000,gid=1000 AD_project share/
```

```
cd share
ls -al 
```

# install splunk 

```
sudo dpkg -i splunk.......

```

<img width="785" height="60" alt="image" src="https://github.com/user-attachments/assets/542806e1-9cef-4a65-a8b3-646bdadb3ca3" />




```
ch /opt/splunk/

```
```
sudo -u splunk bash 
cd bin 
./splunk start 
```

<img width="572" height="47" alt="image" src="https://github.com/user-attachments/assets/10c26ae0-6196-4ea0-b862-280ae228a624" />


# Install Sysmon on the target and server 
## Install Splunk forwarder 
On Windows 10 
1. Change the name to the target
2. Change the IP to 192.168.1.23
3. In a browser, go to 192.168.1.21:8000 [Splunk IP]
4. And go to [https://www.splunk.com/en_us/download.html]and download Universal Forwarder


# Set up Forwarder
Choose an on-premises Splunk Enterprise instance
### deployment server[Skip]
### Receiving indexer 
Host/IP address --> IP of Splunk server 192.168.1.21:9997 [Splunk IP]



