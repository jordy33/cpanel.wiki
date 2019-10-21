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