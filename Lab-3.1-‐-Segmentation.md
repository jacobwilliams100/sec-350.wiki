In this lab, we are going to segment our network by adding a new firewall and a new network (MGMT). We will retire our log01 server and replace it with a new server on the MGMT network.

![{5DA8000D-0B9D-4D4A-8E1A-F5BE712D20D3}](https://github.com/user-attachments/assets/3d877053-0ac5-41b3-8fb1-05c97a738f65)

# Step 1: Configure WKS01

This system will be a Windows 10 VM that represents a typical client in our internal LAN (SEC-350-LAN).  You should have set the LAN interface on FW1 last week.

Create a named user and add them to the local administrators group.  Change the hostname to wks01-yourname.  Reboot as necessary.

Start by putting it on your LAN network

![{530196EC-F314-4216-9378-7C568D9E9DBE}](https://github.com/user-attachments/assets/59df8251-c14d-4781-a221-d172ff5e478e)

Start it up, log in with default creds, and go to **Settings->Add someone else to this PC**

![{918B3B57-B8F8-4106-A22A-DC0D0C0B0739}](https://github.com/user-attachments/assets/e1263d17-d49c-4192-9bc6-d5dad630f531)

![image](https://github.com/user-attachments/assets/1e94f9d1-0fbc-44c0-8a68-5828e48f8a28)

After you create the account, click **Change Account Type* and choose **Administrator**

![{C1DEBE41-0FF3-4D0F-80B9-5D5FC5A60096}](https://github.com/user-attachments/assets/0a14d48d-0bc6-4d94-bbad-69d095bdb11a)

To confirm that it worked properly, Go to **Start, type lusrmgr.msc, and check the local Administrators group**

![{E15A2E91-4DE3-47A1-93E9-D2A0670C7A5B}](https://github.com/user-attachments/assets/07b1a73d-ff97-4f4c-b313-65775c54432a)

Then, to change the hostname, go to **Control Panel->System and Security->System->Change Settings** and click Change, change the name to **wks01-(yourname)** and click OK.

![{58AD529B-D9BE-4A15-819C-69F87FE036F8}](https://github.com/user-attachments/assets/d8259057-7f59-4a0b-a809-e8f329601c74)

It will prompt you to restart, go ahead and do it.

![{9A1C1554-12BE-4227-AA7C-BDBC6797D461}](https://github.com/user-attachments/assets/0f2d2a7a-e773-4b41-977a-16f71e0c31d5)

Then, after rebooting, go to **Control Panel->Network and Internet->Network and Sharing Center->Ethernet0->Properties->IPV4->Properties** and give it the following settings:

* IP Address:  172.16.150.50
* Netmask:  255.255.255.0
* Gateway:  172.16.150.2
* DNS:  172.16.150.2

![{667D350B-FC6A-4D7D-BC30-029B1CB7E02E}](https://github.com/user-attachments/assets/565115b2-1afb-45b7-b546-cf70d5414fdb)

# Step 2: Update fw01 - LAN Configuration

In week 1 you created a NAT source rule 10 for the DMZ. In week 2, you created a new NAT source rule 20 for the LAN. In this lab, create a source rule 30 for NAT FROM MGMT to WAN.

The correct sequence is:

```configure```

```set nat source rule 30 description "NAT FROM MGMT TO WAN"```

```set nat source rule 30 outbound-interface eth0```

```set nat source rule 30 source address 172.16.200.0/28```

```set nat source rule 30 translation address masquerade```

```commit```

```save```

## Deliverable 1:  Validate LAN access (you will test MGMT later) Provide a screenshot similar (change the IP address) to the one below.

From WKS01:
* show results of the whoami command
* hostname command
* ping champlain.edu

![{231EB8EC-D9C9-4A8B-AC76-C2193EF9A189}](https://github.com/user-attachments/assets/b05307f8-308d-4612-b978-f0cdb6d305ea)

## Deliverable 2:  You should also be able to get to your DMZ based web server from WKS01.  Provide a screenshot from WKS01 similar to the one below:

![{24710DE0-8776-42DF-8FD2-99BF7A3D1D23}](https://github.com/user-attachments/assets/d6d2c504-7eed-4410-9083-62fcdaff5c1c)

# Step 3: Configure fw-mgmt

The Management Firewall is going to separate the main LAN production network from the systems used by administrators to manage this network (MGMT). You will configure the two interfaces as shown below.

![image](https://github.com/user-attachments/assets/e7b355c5-5dc6-4bd0-9342-43a3e2d4f515)

Start it up, and set the hostname to **fw-mgmt-yourname** with ```set system host-name fw-mgmt-(yourname)```

![image](https://github.com/user-attachments/assets/bfd69056-a42f-4d7e-a143-d7b4284aa663)

Then set the eth0 interface IP to **172.16.150.3/24** and eth1 to **172.16.200.2/28**

![image](https://github.com/user-attachments/assets/9ffa738c-a11d-48ef-9929-51a9935e64c8)

Then set the LAN gateway **(172.16.150.2)** which is **fw01**

As well as DNS **(Also fw01)**

and also DNS forwarding

![image](https://github.com/user-attachments/assets/6cc4e94c-dbbf-4550-8dfa-acf711953a61)

# Step 4: Configure mgmt02

Place it on the MGMT network and boot up

![image](https://github.com/user-attachments/assets/f6328b88-b949-4644-abf0-faf60bc6d630)

Give it these IP Settings:

* IP Address:  172.16.200.11
* Netmask:  255.255.255.240 (yes this is a /28)
* Gateway:  172.16.200.2
* DNS:  172.16.200.2

![image](https://github.com/user-attachments/assets/8e03d621-60e4-4622-93b6-647b5a2f4c89)

Then create a named local admin in **lusrmgr**

![image](https://github.com/user-attachments/assets/8f74b652-3569-473d-a3b5-4733775af7eb)

![image](https://github.com/user-attachments/assets/bc6d1dc6-9490-4f85-9838-e39e17193a1a)

Finally, change the hostname to **mgmt02-yourname** using **Command Prompt->sconfig**

![image](https://github.com/user-attachments/assets/512cb87b-1756-4e40-be5e-4b0908028408)

It will ask you to restart, this is ok.

# Step 5: RIP on FW1 and FW-MGMT

Rather than double NAT from MGMT to LAN and LAN to WAN we will implement RIP which will greatly simplify the routing from MGMT to LAN.  It will also increase our visibility for sensors outside of the MGMT network.

We are going to configure fw1 and fw-mgmt in such a way that they know of each other's attached networks.  This should be a refresher from NET150 and NET215 however we will be using vyos and not packet tracer.

On fw01, enable RIP on eth2(LAN) and advertise the DMZ Network

Do:

```configure```

```set protocols rip interface eth2```

```set protocols rip network 172.16.50.0/29```

```commit```

```save```

![image](https://github.com/user-attachments/assets/fef22dee-0d61-4e36-8080-538fd3ba048e)

Switch to fw-mgmt, Enable RIP on eth0(LAN) and advertise the MGMT network

Do:

```configure```

```set protocols rip interface eth0```

```set protocols rip network '172.16.200.0/28'```

```commit```

```save```

![image](https://github.com/user-attachments/assets/2145d2da-cf45-4399-a996-b1d20c64feb6)

![image](https://github.com/user-attachments/assets/f7ac07da-6d8a-4cc5-a97f-3ed85d80c4b3)

On fw01, you should have already allowed NAT traffic from the MGMT network (rule 30).

## Deliverable 3.  On mgmt02, provide a screenshot similar to the following one

![image](https://github.com/user-attachments/assets/14576113-3a7b-4a30-b0e6-097bc47409a0)

# Step 6: Shutdown log01

Say goodbye to your syslog server, if you are done with all previous labs, feel free to turn it off.  We are going to configure a new box called wazuh that will capture security relevant logs from configured systems.

![image](https://github.com/user-attachments/assets/51b69c22-c55b-4f07-ab43-ba806ff4dd63)

# Step7: Configure server wazuh

jump is a new ubuntu server for logging. Start by throwing it on MGMT network, power on, log in

![image](https://github.com/user-attachments/assets/2ba11b51-fc88-426d-a212-d87d2dd458ea)

To configure IP, do ```sudo nano /etc/netplan/00-installer-config.yaml```

Make it look like this:

![image](https://github.com/user-attachments/assets/e82ac787-0e65-4e4e-a118-582b7aceaba6)

* IP: 172.16.200.10/28
* Gateway:  172.16.200.2
* DNS: 172.16.200.2	

Save and exit with ```ctrl + x```

then apply the settings with ```sudo netplan apply```

And change the hostname with ```sudo hostnamectl set-hostname wazuh-jake```

And create a named sudo user with ```sudo adduser (yourname)``` and ```sudo usermod -aG sudo (yourname)```

## Deliverable 4.  On Wazuh, provide a screenshot similar to the one below that shows your correct hostname, named administrative (sudo) user logged in and able to ping google.com and curl your web server.

![image](https://github.com/user-attachments/assets/fbe4d80f-a7b4-4541-a838-b7d604d2dd9b)

# Step 8: Update client logging configurations

fw01 and web01 have stale syslog configurations because we have decommissioned log01.  Remove those log forwarding messages from the vyos syslog configuration and the web01 client configuration.  In the near future, our wazuh agents will forward specific messages (instead of all of them)

On web01, remove your rsyslog dropin configuration from /etc/rsyslog.d

Do ```nano /etc/rsyslog.d``` and comment out both lines, save and quit

![image](https://github.com/user-attachments/assets/aecaff15-22e1-4e2a-b713-d31e733eeb7d)

On fw1, remove syslog host 172.16.50.5 setting from configuration

do:

```configure```

```delete system syslog host 172.16.50.5 facility authpriv level info```

```commit```

```save```

![image](https://github.com/user-attachments/assets/5f61d9b3-426f-43d1-b912-e0a2d92a5f6a)

## Deliverable 5.  On mgmt1, provide a screenshot similar to the one below showing:
* ssh from mgmt1 on LAN to wazuh on MGMT
* another ping to google
* traceroute to champlain.edu with 4 hops

![image](https://github.com/user-attachments/assets/82a2f17e-cd36-4007-b7e1-9f01d1ce12d1)

![image](https://github.com/user-attachments/assets/5f93ec4d-8075-4c03-a825-adabce358618)

# Deliverable 6.  A screenshot similar to the one below that shows a ping from web01 to wazuh.

![image](https://github.com/user-attachments/assets/ff00c921-8ece-4897-80d5-cd0a499e69bc)

# Deliverable 7.  export the firewall configurations at the end of week 3 for fw-mgmt and fw1.  The following command line will provide the most usable format.  Provide screenshots or links to your firewall configurations in github.

### fw1

![image](https://github.com/user-attachments/assets/b0fce82a-3a3b-4a63-9921-f9f898553b34)

![image](https://github.com/user-attachments/assets/9c1c114f-18ff-4e0e-b0fb-08f6e0d69b7d)

### fw-mgmt

![image](https://github.com/user-attachments/assets/c7a1cca0-3eff-46d9-bca7-8e5998a9bb8b)

## Reflection

This part was a bit laborious with all the VyOS configurations and manually configuring netplan (normally I use NMTUI but that isn't on ubuntu server by default). However, I did not encounter and significant difficulties with any part. The one thing I am curious about is increasing the screen size/resolution on CENTOS because the limited view size made it difficult to display the VyOS config for deliverable 7.