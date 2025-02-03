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

Start it up, and set the hostname to **fw-mgmt-yourname**


