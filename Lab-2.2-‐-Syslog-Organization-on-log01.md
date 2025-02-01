We will spend considerable time both implementing security controls and the means to monitor these controls. An understanding of logging and logging architecture is critical for continuous monitoring.  We will start with traditional syslog servers and later we will leverage host based agents to report events of interest.

# I. Set up mgmt01

### 1. Mgmt01 should be placed on your LAN (update VMware adapter)

![image](https://github.com/user-attachments/assets/4bf052bb-14ab-42f3-bae3-93be4ec10cc8)

### 2. Give it the appropriate IP address

easiest way is ```nmtui```

Correct address from spreadsheet is ```192.16.50.10/24```

Gateway and DNS are both ```172.16.150.2```

![image](https://github.com/user-attachments/assets/65ac0b91-041f-4989-9d28-882daa8b5309)

### 3. Change the default password and create a named administrative user.

To change the default password, simply enter ```passwd```

![image](https://github.com/user-attachments/assets/befd08a1-e025-48d0-bc03-ce51cd7781b1)

To create a new user, do ```sudo adduser (username)``` and add it to to the sudo group with ```sudo usermod -aG sudo (username)```

![image](https://github.com/user-attachments/assets/aa5d4e30-b693-447d-813b-708417c4d512)

and then switch to the new user with ```su (username)```

![image](https://github.com/user-attachments/assets/49698399-8725-47eb-8537-92fb18d6be5a)

### 4. NAT source rule for LAN

Switch over to **fw01**

Do these commands to set up NAT for the LAN interface:

```configure```

```set nat source rule 20 description "NAT FROM LAN TO WAN"```

```set nat source rule 20 outbound-interface eth0```

```set nat source rule 20 source address 172.16.150.0/24```

```set nat source rule 20 translation address masquerade```

```commit```

```save```

![image](https://github.com/user-attachments/assets/af1ee0d0-2ae5-473f-8118-347b40091f5a)

![image](https://github.com/user-attachments/assets/5c488543-b8aa-48dd-b282-a8bf6f5dc28e)

Then run these commands to set up DNS forwarding for the LAN interface:

```set service dns forwarding listen-address 172.16.150.2```

```set service dns forwarding allow-from 172.16.150.0/24```

```commit```

```save```

![image](https://github.com/user-attachments/assets/bd366bc6-b37e-47fe-bd88-3e78ff519691)

Now make sure mgmt has connection, try pinging google.com. If it doesn't immediately work, do a quick deactivate/reactivate with ```nmtui```

![image](https://github.com/user-attachments/assets/e5566ddc-8641-48ff-b401-c2d177751aa2)

### 5. Install Chrome Remote Desktop on mgmt01.

Open Google chrome, turn on Sync, and log in

![image](https://github.com/user-attachments/assets/39e37efb-6bb1-44a0-95ab-ae6cbb6d5024)

![image](https://github.com/user-attachments/assets/c4d4afed-7bb5-4dc0-a81d-127ddfef3f05)

Go to remotedesktop.google.com and run through the headless setup

Notes:

* You may need to resolve missing dependencies for CRD with ```sudo apt-get install -f```

* After installing CRD, You must **log out** before using the session, otherwise it will kick you out as soon as you enter

## Deliverable 1.  Using a chrome remote desktop session on mgmt01, ssh into your log01's named user account similar to the screenshot below. (Note, the session below uses ssh key authentication which you are welcome to configure).  Provide a screenshot that shows your CRD session as well as your SSH login.

![image](https://github.com/user-attachments/assets/4c6ed701-1c4e-4d4b-a3a8-c817cd521f50)

# II. log01: Log Organization

Having all of our remote logs stuffed into log01's  /var/log/messages or /var/log/secure is not helpful. Remote logs should be segregated and ideally stored on reliable and redundant storage in a manner that supports dealing with discrete event types. We are going to store logs in a directory hierarchy in order to provide this organization.

We are going to back out our changes from Lab 1 to the main /etc/rsyslog.conf file on log01 and make a custom "drop-in" configuration file for sec350.

Within the ssh session to log01, change to root with ```sudo -i```

Then modify /etc/rsyslog.conf with ```nano /etc/rsyslog.conf``` and comment out these lines:

![image](https://github.com/user-attachments/assets/199ebac6-f353-4dae-94e4-d06d03b8668f)

Then ```cd /etc/rsyslog.d```

Then download the syslog configuration file with ```wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf```

![image](https://github.com/user-attachments/assets/2fa8e0a9-e7cd-4b48-8cb3-e5f5543bd855)

![image](https://github.com/user-attachments/assets/20facd26-993d-4aa1-b7b1-c902209c7033)

### Restart rsyslog and test

Restart rsyslog with ```systemctl restart rsyslog```

![image](https://github.com/user-attachments/assets/6ac869b4-d385-4c74-a036-5fb381bfd34f)

Then switch to web01 and enter ```logger -t SEC350 Testing web01>log01 custom rsyslog configuration```

![image](https://github.com/user-attachments/assets/a50a51b9-105a-45bf-ae71-630664ec2265)

Switch back to log01 and enter ```ls -lR --color /var/log/remote-syslog/``` to show the name of the syslog, and then

```cat /var/log/remote-syslog/web01/(name of syslog)``` to display it. The results should look something like this:

## Deliverable 2.  Provide a screenshot that shows steps 3 and 4 from above.

![image](https://github.com/user-attachments/assets/716e9746-cd14-447a-b74d-281450cae6e3)

# web01: Logging Authorization Events

Switch to **web01**

Modify the rsyslog client configuration on web01 so that authentication events are forwarded to our log server. Do ```sudo nano /etc/rsyslog.d/sec350.conf``` and add the highlighted line:

![image](https://github.com/user-attachments/assets/da1eafcf-c458-44ef-9335-917e073c37a0)

save and exit, and restart rsyslog with ```systemctl restart rsyslog```

![image](https://github.com/user-attachments/assets/b4a009ef-51c9-4a77-881c-fc46061903e0)

### rw01->ssh->web01

Switch to rw01, and SSH into web01 with the command: ```ssh (username)@10.16.50.3```

**Try the wrong password once to ensure authentication is working properly!!**

![image](https://github.com/user-attachments/assets/89e669bd-9156-4cdb-b133-56eb0d82c658)

## Deliverable 3.  Login to log01 via mgmt01, Take a screenshot showing the failed login from your mgmt01 linux system.

![image](https://github.com/user-attachments/assets/3e8b9f68-fa08-4ed8-95ea-517183d8399f)

# fw01: Logging Authorization Events

We are going to adjust the vyos configuration to send authentication messages from fw01 to log01.  Note, vyos does produce a ton of useless authentication messages which we are going to have to deal with at some point.

Switch to fw01, and enter ```set system syslog host 172.16.50.5 facility auth priv level info```

then ```commit``` and ```save```

then exit until you are back on the login screen

![image](https://github.com/user-attachments/assets/634c1985-90ff-47f0-92a4-3346d3f806bc)

Then send in a couple intentionally invalid logins, then do the real login.

![image](https://github.com/user-attachments/assets/0698f2a2-a60f-4119-86ed-423a55b4fc66)

![image](https://github.com/user-attachments/assets/756eb10c-f88f-4411-8706-247bce2d74a9)

Lastly, install tree. This is very difficult because the repos on this version of CentOS are not up to date. This is how I did it:

* ```nano /etc/yum.repos.d/CentOS-Base.repo``` and replace the contents with this:

```
[base]
name=CentOS-7 - Base
baseurl=http://vault.centos.org/centos/7/os/$basearch/
gpgcheck=1
enabled=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

[updates]
name=CentOS-7 - Updates
baseurl=http://vault.centos.org/centos/7/updates/$basearch/
gpgcheck=1
enabled=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

[extras]
name=CentOS-7 - Extras
baseurl=http://vault.centos.org/centos/7/extras/$basearch/
gpgcheck=1
enabled=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
```

* ```sudo yum clean all```

* ```sudo yum makecache```

* ```sudo yum update```

* ```sudo yum install tree```

## Deliverable 4.  Submit  a screenshot showing the tree structure of log01 /var/log/remote-syslog directory as well as the contents of a failed login message from fw01. It should look like the following screenshot.  If tree is missing, install it.

![image](https://github.com/user-attachments/assets/afd4a901-e02c-4c6f-984a-83cdcdee4d1a)

## Deliverable 5. Tech Journal Entry

I covered everything except changing the VyOS password so far, so here is how to do that:

Simply log in and enter ```sudo passwd```

![image](https://github.com/user-attachments/assets/12541237-3199-44bb-be07-af46def82e74)

### Reflection

This lab was medium difficulty in my opinion. Most of the steps were pretty easy to follow, but I got caught up a couple times. The first mistake I made was forgetting to restart rsyslog, which was keeping the logs from sending. The other difficult part was installing tree on the deprecated CENTOS 7. That involved manually updating the repositories to newer ones, but I am glad that I learned how to do that. I had no idea that rSyslog was so granular in how it collects logs, and that I could configure it to send its logs to another computer. I can see how this would be very useful for a network administrator or security professional. I wonder if there are any GUI tools for viewing these logs, perhaps even in real time?

## Reflection