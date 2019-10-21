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
Configure Security Group by adding rules for these custom ports.
```

```
Custom TCP Rule
TCP
2078
0.0.0.0/0
Custom TCP Rule
TCP
2086
0.0.0.0/0
Custom TCP Rule
TCP
2083
0.0.0.0/0
Custom TCP Rule
TCP
2525
0.0.0.0/0
Custom TCP Rule
TCP
2085
0.0.0.0/0
DNS (UDP)
UDP
53
0.0.0.0/0
Custom TCP Rule
TCP
2096
0.0.0.0/0
Custom TCP Rule
TCP
0
0.0.0.0/0
HTTPS
TCP
443
0.0.0.0/0
Custom TCP Rule
TCP
2077
0.0.0.0/0
SSH
TCP
22
0.0.0.0/0
Custom TCP Rule
TCP
2082
0.0.0.0/0
DNS (TCP)
TCP
53
0.0.0.0/0
MYSQL/Aurora
TCP
3306
0.0.0.0/0
Custom TCP Rule
TCP
2084
0.0.0.0/0
Custom TCP Rule
TCP
2087
0.0.0.0/0
```