# Configuring rw01

Log into vSphere, and ensure **rw01** is on the **WAN** network and connected

![image](https://github.com/user-attachments/assets/bb4c333d-58f3-41ed-ad5b-f1d442668da9)

Then power-on, and take an initial snapshot if you wish

Log in with the default credentials, and change the password with ```passwd```

![{CF9B4904-2FB8-452B-9CF8-4B526663AEF5}](https://github.com/user-attachments/assets/1e2d9848-1211-46e2-835f-41745422544d)

Add a new sudouser, with your own name. Use ```sudo adduser (yourname)``` and ```sudo usermod -aG sudo (yourname)```

![image](https://github.com/user-attachments/assets/4e2cb385-c6c7-40fc-8dfc-27324117bdb2)

Change your hostname with ```sudo hostnamectl set-hostname rw01-(yourname)```

![{99B8CBAC-C6D1-4EF6-8ED7-0C5D5AEC4B3F}](https://github.com/user-attachments/assets/b6574980-ca73-4a36-9e2d-5758025d2469)

Then use ```nmtui``` to configure your network settings assigned to you from the spreadsheet

* IPV4 Address: ```10.0.17.xx/24``` (look at the spreadsheet for your assignment)
* Gateway: ```10.0.17.2```
* DNS servers: ```10.0.17.2```

![{CCA845E3-0357-4D95-9C06-8BAAC83789AA}](https://github.com/user-attachments/assets/8ffcac6b-f93b-407c-a4ad-a86e65bebe30)

Then deactivate and reactivate for good measure

![{3AF0233F-B75A-4647-A691-83676A1D9764}](https://github.com/user-attachments/assets/654c66ec-92a8-4c1f-9969-0b760bf44629)

## Deliverable 1:  Using rw01's web browser, go to champlain.edu.  Take a screenshot that shows your vsphere console name and your browser window similar to the following screenshot.

![image](https://github.com/user-attachments/assets/bffb47ea-35ff-41db-968f-8058e7d51235)

# Configuring Basic Routing on fw01

Before turning on, change the interfaces in vcenter02:

* Network adapter 1 should be **WAN**
* Network adapter 2 should be **DMZ**
* Network adapter 3 should be **LAN**

![image](https://github.com/user-attachments/assets/f06a5f5f-4f95-46d9-8988-710652fafc78)

Now you may boot it up and log in with the credentials from the default VM passwords sheet.

![image](https://github.com/user-attachments/assets/cc9a900d-06bb-41a3-8a1a-d402c2ffe458)

Set the hostname with: 

```configure```

```set system host-name fw1-(yourname)```

```commit```

```save```

```exit```

```exit```

![image](https://github.com/user-attachments/assets/919b25ac-eb36-4606-8367-72f7bf8327d4)

![image](https://github.com/user-attachments/assets/53d3bb79-5a81-48bd-a245-ff311eef8ce2)

Now take a look at the interfaces with ```configure``` then ```show interfaces```

![image](https://github.com/user-attachments/assets/0d31423a-544d-4d01-910a-1b58e9da2b5c)

If any are configured with **DHCP**, you will need to first delete them with ```delete interfaces ethernet eth# address dhcp```

Now, set a description to each interface with:

```configure```

```set interfaces ethernet eth0 description SEC350-WAN```

```commit```

```save```

```exit```

repeat for eth1 and eth 2 for YOURNAME-DMZ and YOURNAME-LAN

The ```show interfaces``` command should return results similar to this:

![image](https://github.com/user-attachments/assets/337b5bc0-de99-466a-9ac7-436ca6402687)

Now set the interfaces for eth1 and eth2 with:

```configure```

```set interfaces ethernet eth1 address 172.16.50.2/29```

```set interfaces ethernet eth2 address 172.16.150.2/24```

```commit```

```save```

your ```show interfaces``` should look like this

![image](https://github.com/user-attachments/assets/7c1b11e5-6524-427b-9438-8b9c107dcccf)

Now do the same for your WAN address, but use your assigned address from the spreadsheet

![image](https://github.com/user-attachments/assets/6126a65a-e096-4d45-ab95-f966f2d4669f)

Lastly, we need to set the gateway for the WAN interface, do:

```configure```

```set protocols static route 0.0.0.0/0 next-hop 10.0.17.2```

```set system name-server 10.0.17.2```

```commit```

```save```

![image](https://github.com/user-attachments/assets/159f1376-ff60-4d4e-974c-6e0c4524f8d2)

## Deliverable 2.  Successfully ping google.com and provide a screenshot similar to the one below.

![image](https://github.com/user-attachments/assets/1053e654-32b8-4a47-bb0e-21e68ff5b9d4)

# Configuring web01

Throw it on the DMZ network, and start it up. Log in with default creds from spreadsheet.

Set the network connection information ```nmtui```

![image](https://github.com/user-attachments/assets/a4949344-77d5-46be-ac60-5d3ccae7ed3a)

Then add a new sudoer user, (yourname)

![image](https://github.com/user-attachments/assets/c82bad5f-8613-4922-aeb4-2daed4b15a7d)

Change the hostname to web01-(yourname) with ```hostnamectl set-hostname (yourname)```

Now see if you can ping fw01 at 172.16.50.2

![image](https://github.com/user-attachments/assets/6d9879c6-572f-492f-a46b-3159230f7b66)

Try pinging google.com or 8.8.8.8, it won't work because NAT is not enabled on fw01 yet.

![image](https://github.com/user-attachments/assets/c652706e-aa60-44a5-a89d-45c1f4eab76f)

# Configuring fw01 for NAT and DNS Forwarding on fw01

On fw01, run these commands:

```configure```

```set nat source rule 10 description "NAT FROM DMZ to WAN"```

```set nat source rule 10 outbound-interface eth0```

```set nat source rule 10 source address 172.16.50.0/29```

```set nat source rule 10 translation address masquerade```

```commit```

```save```

![image](https://github.com/user-attachments/assets/e6acd81e-6c71-4020-bbb0-f4cbe6d972c0)

view it with ```show source nat rule 10``` and it should look like this

![image](https://github.com/user-attachments/assets/e1a6341a-f869-49c9-bba2-3412c0ed0513)

web01 should now be able to ping by IP address

## Deliverable 3:  Provide a screenshot of a successful ping from web01 to 8.8.8.8 followed by a failed DNS lookup for google.com

![image](https://github.com/user-attachments/assets/3ac4de18-9041-44fd-ab2d-e52e41b11f03)

# Configuring fw01 for DNS Forwarding

On fw01, run these commands:

* ```set service dns forwarding listen-address 172.16.50.2```
* ```set service dns forwarding allow-from 172.16.50.0/29```
* ```set service dns forwarding system```
* ```commit```
* ```save```

![image](https://github.com/user-attachments/assets/6f9804ac-58b1-4525-a705-1b22ef6c4291)

Now, back on web01, try pinging google.com again (It should work)

## Deliverable 4:  Submit a successful ping to google.com from web01, and make sure your hostname is correct as well.

![image](https://github.com/user-attachments/assets/5d6e0793-a76b-4066-aacc-a65c6d487e2b)

# Configuring log01

Throw it on the DMZ network, start up, and log in

![image](https://github.com/user-attachments/assets/4f102f9b-8ecd-499a-9f03-c2dad10be897)

Then configure the network settings with ```nmtui```

* IP Address: ```172.16.50.5/29```
* Gateway: ```172.16.50.2```
* DNS server: ```172.16.50.2```

deactivate and reactivate for good measure

Set the hostname to ```log01-(yourname)```

![image](https://github.com/user-attachments/assets/097796f4-ef10-4126-92d8-14575db3e14a)

And create a sudo user

![image](https://github.com/user-attachments/assets/c3aa65eb-34fe-4f62-a3b0-daa3b0fd4fad)

## Deliverable 5:  Submit a screenshot of your ifconfig followed by a successful ping to google.com from log01

![image](https://github.com/user-attachments/assets/8e6d78d4-62db-4663-a2cc-ebcb639a201b)

# Configuring httpd on web01

Install httpd with ```sudo yum install httpd```

![image](https://github.com/user-attachments/assets/008aa96c-0910-4c77-b140-a6f19bb6303f)

Create a firewall to allow http/s traffic with ```sudo firewall-cmd --permanent --add-service=http``` and ```sudo firewall-cmd --permanent --add-service=https```

Then restart firewalld and httpd with ```systemctl restart firewalld``` and ```systemctl restart httpd```

![image](https://github.com/user-attachments/assets/00104a7d-9bc5-4549-ae39-80b4f799aa7f)

# Testing httpd on web01 from rw01

For this to work correctly, we need to add a **static route** to route anything addressed to 72.16.50.0/29 through our 10.0.17.1XX router. We can do this easily with the GUI

Make sure you use your own IP from the spreadsheet

![image](https://github.com/user-attachments/assets/fc3b2e9f-65f8-4a5d-b625-88c4d6335863)

Then restart your network by deactivating and reactivating with ```nmtui```

## Deliverable 6:  Submit a screenshot showing rw01 successfully browsing the test page on your httpd server.

![image](https://github.com/user-attachments/assets/fe418284-3a73-4a15-9c49-9a9b85854121)

## Configuring rsyslog services on log01

open TCP/UDP port 514 with:

```sudo firewall-cmd --permanent --add-port=514/tcp```

and

```sudo firewall-cmd --permanent --add-port=514/udp```

![image](https://github.com/user-attachments/assets/1e445690-446f-49f1-8b7b-5463b6c4446b)

Ensure rsyslog is running with ```systemctl status rsyslog```

and

```sudo firewall-cmd --list-all```

![image](https://github.com/user-attachments/assets/5f0c7d95-4406-4a1b-8759-25b57d836713)

![image](https://github.com/user-attachments/assets/722d8ac5-6f8a-4134-9d0b-0a95d37edce9)

Now modify the syslog config file with ```sudo nano /etc/rsyslog.conf``` and uncomment these lines:

![image](https://github.com/user-attachments/assets/8cd66d44-b0ff-4abc-95e1-820cbbb412cc)

Now restart with ```systmctl restart rsyslog``` and make sure it is listening with ```netstat -tupan | grep 514```

![image](https://github.com/user-attachments/assets/668a489c-e73b-4ccb-803d-b07e86d2d047)

# Configuring rsyslog client on web01

Install with ```sudo yum install rsyslog```

![image](https://github.com/user-attachments/assets/956dc1ba-eb67-4e45-ab38-e2cdc543d3e8)

Create a new file /etc/rsyslog.d/sec350.conf with ```nano``` and add the following line:

![image](https://github.com/user-attachments/assets/df354d69-0927-444a-9808-4244eb18af6a)

then save, quit, and restart rsyslog

# Test rsyslog messaging from web01 to log01

send a syslog test message on web01 using ```logger -t test TESTFROMWEB01TOLOG01```

## Deliverable 7:  Take a screenshot that shows the test message arriving in log01’s /var/log/messages file from web01.  It should look like the last line:

![image](https://github.com/user-attachments/assets/5bb76cd1-1933-4c21-b14b-321ea6609604)

# rw01->SSH->web01->SSH->log01

From rw01, use a SSH session to login to web01, from that SSH session login to log01.

## Deliverable 8:  Provide a screenshot that shows this layered ssh session.  It should look similar to this:

![image](https://github.com/user-attachments/assets/18cfe157-ee0a-45b8-97e4-0fdefe9af2c9)

## Deliverable 9.  VYOS Tech Journal Entry.  Create a standalone article on vyos. Make sure you document those commands used during this course of this lab like setting the hostname, interfaces, gateway,dns, nat and dns forwarding Provide a link. 

### [VYOS](https://github.com/jacobwilliams100/sec-350/wiki/VYOS)