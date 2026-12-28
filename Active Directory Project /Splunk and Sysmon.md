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


