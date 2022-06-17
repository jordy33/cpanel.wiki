### Last installation in Centos 7
#change to root
```
sudo su
```
#Change root password
```
passwd
```
Change login parameters
```
sudo vim /etc/ssh/sshd_config
```
PasswordAuthentication yes
PermitRootLogin yes
```
reboot
```
Updating
```
yum update -y
```
Set Host name
```
hostnamectl set-hostname cpanel.madd.com.mx
```
Update selinux:
```
vim /etc/selinux/config
```
#update this lines remove previous
SELINUX=disabled
SELINUXTYPE=targeted
```
sestatus
```
#SELinux status:    disabled

# Disable the Network Manager service
```
systemctl stop NetworkManager
systemctl disable NetworkManager
```
Change to the /etc/sysconfig/network-scripts directory.

Open the ifcfg-eth0 and ifcfg-lo files with your preferred text editor and, if they exist, set the following keys’ values:

# NM_CONTROLLED=no
# ONBOOT=yes
```
systemctl stop NetworkManager
systemctl disable NetworkManager
```


Install cpanel:
```
curl -o latest -L http://httpupdate.cpanel.net/latest && sh latest
```

Old installation:

### Install cpanel Centos 7

Install cPanel & WHM on AWS EC2 Instance with CentOS 7 and set up Email and Security using Web Host Manager (WHM). This latest version simplifies the WHM setup in just two clicks compared to the installation of old cPanel version.


### Steps to install cPanel and WHM
```
Create an EC2 Instance
Setup Route 53 DNS
Configure Security Group
Set up Hostname on AWS
Install cPanel
Agree to Terms and Conditions
Setup Email in WHM
Activate cPanel
Cpanel and WHM can also be installed on other cloud platforms. You can choose anyone from the below.
```

### Create an EC2 Instance

```
Launch a new EC2 Instance with CentOS 7 Amazon Machine Image.
Choose atleast t2 micro instance type.
Add 40 GB of Storage to your root volume.
```

### Configure Security Group by adding rules for these custom ports.
```
SSH with source anywhere (You can also restrict it)
HTTP with source anywhere
HTTPS with source anywhere
DNS (UDP) with source anywhere
DNS (TCP) with source anywhere
Custom TCP 2077 with source anywhere
Custom TCP 2078 with source anywhere
Custom TCP 2082 with source anywhere
Custom TCP 2083 with source anywhere
Custom TCP 2086 with source anywhere
Custom TCP 2087 with source anywhere
Custom TCP2096 with source anywhere
Custom TCP 3306 with source anywhere
Custom TCP 2525 with source anywhere
```

### Setup Route 53
Create a new DNS Hosted zone for you domain name and update the nameservers of Amazon on your domain name.

In your DNS manger create a new A record with the name cpanel which points to the Public IP Address of the instance.

You can check your DNS records here by entering cpanel.yourdomain.com

Once everything is in place you can go ahead and install cPanel.

Install cPanel
Access your EC2 Instance with the PEM file you just downloaded.

Once you are connected to you instance enter the following commands one by one.
```
sudo -s
yum update
yum install perl
yum install wget
```

Then set the hostname with your domain name. Replace yourdomainname.com with your domain name.

hostname cpanel.yourdomainname.com
Download latest cPanel and install it by running the following command.
```
cd /home && curl -o latest -L https://securedownloads.cpanel.net/latest && sh latest
```

It will take around 30 – 40 min to complete the install. Don’t close the terminal until the setup is completed.

Once the setup is completed, you can set the root password by executing the following command.

passwd
Save your password safely, you will need that to login to your WHM

### Set up Hostname in AWS
AWS Instance won’t preserve the hostname (cpanel.yourdomainname.com) you set and changes it to default hostname automatically, so this may result in a locked cPanel & WHM license. To preserve the hostname follow the below simple steps .
```
cd /etc/dhcp/dhclient-exit-hooks.d/
sudo nano set-hostname.sh
```
Paste the following contents and hit Ctrl+X followed by Y to save the file. Remember to replace yourdomainname.com with your domain name
```
#!/bin/sh
hostname cpanel.yourdomainname.com
/scripts/fixetchosts
```

### Set correct permissions to the file you created
```
chmod 744 set-hostname.sh
```
That’s all now your cPanel is installed and ready to finish the WHM setup

### Setup WHM
Open your browser and navigate to https://cpanel.yourdomainname.com:2087 . At this point, some browsers show a warning message about HTTPS and don’t allow you to visit the WHM page. In this case, you can use your IP Address instead of the domain name (https://PUBLIC_IP_ADDRESS:2087). It will take some time for the SSL certificate to get issued by cPanel.

### Login

Enter username as root

Enter the password you created by running the command passwd

Now you will be logged into your WHM.

Click Agree to All.

Provide your email address.

Click Finish

Now you will be taken to the WHM home page.