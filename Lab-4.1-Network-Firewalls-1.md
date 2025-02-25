# Prerequisites:

rw01 can ping web01 via its static route, rw01 can browse to web01

![{C333635E-E3A0-4002-B866-F6BD73B40F04}](https://github.com/user-attachments/assets/1b47847e-4fed-4ddb-a999-7d29b91f716e)

![{9E4B3191-56AA-47D5-8732-E9D7FAB96E03}](https://github.com/user-attachments/assets/521b8ec9-54fe-4899-aa8e-21ba205efbd2)

wks01 can browse web01

![{0D5D9BFC-2046-4178-BF7D-FB77C70C2773}](https://github.com/user-attachments/assets/6293c9d5-0073-4a37-bd26-4ad60c804f87)

wks01 can browse wazuh

![{06F46080-60A6-4925-ABE4-9CDAE88A5653}](https://github.com/user-attachments/assets/1e744b83-4a41-4637-9954-6c8af7912046)

web01 can ping wazuh

![{95A6AA46-B944-4C50-A776-6066D1FA4DB3}](https://github.com/user-attachments/assets/8045ee90-3db4-404e-b8f3-0b953ae48704)

# Task 1: Configuring fw01

Start by creating and linking firewall zones to interfaces

```configure```

```set zone-policy zone WAN interface eth0```

```set zone-policy zone DMZ interface eth1```

```set zone-policy zone LAN interface eth2```

```commit``` 

```save```

![image](https://github.com/user-attachments/assets/c9651aec-f243-4eac-a23f-fe3d1a13447f)

## Creating default drop and log rules across fw01

### Step 1: WAN and DMZ firewalls

Run these commands to create firewalls between DMZ and WAN with log creation.

```set firewall name WAN-to-DMZ default-action drop```

```set firewall name DMZ-to-WAN default-action drop```

```set firewall name WAN-to-DMZ enable-default-log```

```set firewall name DMZ-to-WAN enable-default-log```

```commit```

```save```

![image](https://github.com/user-attachments/assets/7d35228a-fa72-47e2-ae99-97872dba565c)

Then run these commands to assign firewalls to the zones:

```set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN```

```set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ```
 
```commit```

```save```

![image](https://github.com/user-attachments/assets/0f7b2ae5-b339-4af4-a121-de0496ec7061)

rw01 should now be **unable** to ping web01!

![image](https://github.com/user-attachments/assets/b745975d-b666-4548-a402-ba7cc994dd85)

On fw01, monitor your firewall logs with the following command:

```exit``` (if you are still in config mode)

```tail -f /var/log/messages | grep WAN```

Then try the test ping from rw01 again, and it should generate a failed message like this:

### Deliverable 1:  Provide a screenshot showing a [WAN-TO-DMZ-default-D] log entry

![image](https://github.com/user-attachments/assets/495d0ac1-ee9d-4de5-b8b2-883dedc10213)


### Step 2: Allow http inbound

We will be modifying rule 10 to allow HTTP traffic from WAN to DMZ.

Do these commands:

```configure```

```set firewall name WAN-to-DMZ rule 10 action 'accept'```

```set firewall name WAN-to-DMZ rule 10 description "Allow HTTP from WAN to DMZ"```

```set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.3'```

```set firewall name WAN-to-DMZ rule 10 destination port 80```

```set firewall name WAN-to-DMZ rule 10 protocol tcp```

```commit```

```save```

![image](https://github.com/user-attachments/assets/a2937505-ff15-40c1-a287-fd3071bd2ad3)

![image](https://github.com/user-attachments/assets/50b09ed8-6fac-4248-b48d-0fc30543792a)

However, the connection will still fail. This is because we need to open the return route as well.

![image](https://github.com/user-attachments/assets/5b3ac760-bd98-4663-bfbf-2d0cc1de32cb)

![image](https://github.com/user-attachments/assets/a600854a-0d42-49c1-8408-d4b5012fec6a)

To do this, we will establish a new rule 1 to allow the return traffic. Do:

```configure```

```set firewall name DMZ-to-WAN rule 1 action accept```

```set firewall name DMZ-to-WAN rule 1 state established enable```

```commit```

```save```

![image](https://github.com/user-attachments/assets/6a7d2dff-7556-4f4a-9ecd-1a68e3420378)

### Deliverable 2:  Take a screenshot similar to the one below that shows a failed wget or curl (1) followed by a successful connection to your web server.  Make sure you've deleted the default welcome.conf file, you've restarted httpd and have added a simple index.html banner as shown in 

![image](https://github.com/user-attachments/assets/56dae021-1e01-4c1a-b525-a5cece741ca2)

### Step 4: DMZ and LAN Traffic Firewalls

We will also create default firewalls for LAN and DMZ and link them to zone policies.

We will set up the firewalls with:

```set firewall name LAN-to-DMZ default-action drop```

```set firewall name LAN-to-DMZ enable-default-log```

```set firewall name DMZ-to-LAN default-action drop```

```set firewall name DMZ-to-LAN enable-default-log```

Then the zones with:

```set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN```

```set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ```

Don't forget to ```commit``` and ```save```

![image](https://github.com/user-attachments/assets/5b34bf27-fb6a-4d85-b56e-7ea47027f5af)

![image](https://github.com/user-attachments/assets/38f1899b-293c-4c33-b24c-9d5b9c4cefe9)

### Deliverable 3:  Provide a screenshot similar to the one above of /var/log/messages on fw01 that shows a drop message like the one below, make sure you select the message that indicated PROTO=TCP and DPT=1514 or 1515

![image](https://github.com/user-attachments/assets/6ea69be9-1ccc-4fc9-8696-72d52bbb0b6d)

### Step 6: Allow Wazuh agent communications

We will implement the following firewall rule to allow 1514, 1515 TCP through the DMZ-to-LAN firewall:

```set firewall name DMZ-to-LAN rule 10 action accept```

```set firewall name DMZ-to-LAN rule 10 description "wazuh agent communications with wazuh server"```

```set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10```

```set firewall name DMZ-to-LAN rule 10 destination port 1514,1515```

```set firewall name DMZ-to-LAN rule 10 protocol tcp```

```commit``` and ```save```

![image](https://github.com/user-attachments/assets/bd7693d0-1013-4a0f-a71f-b536441845ea)

![image](https://github.com/user-attachments/assets/c1b5bef9-bc09-4f4c-bd4a-e5a6e01a7847)

### Deliverable 4.  Provide a screenshot of your new LAN-to-DMZ rule 1 that allows established connections back through the LAN-to-DMZ firewall.

![image](https://github.com/user-attachments/assets/ac7f0053-7494-489e-8373-3e0c7ac570c9)

### Step 8: Configure LAN-TO-WAN Firewall

We need to allow clients from LAN to initiate any connection to WAN. To do this, we will create a new firewall rule and associated zone policy.

Do:

```set firewall name LAN-to-WAN name LAN-to-WAN default-action drop```

```set firewall name LAN-to-WAN enable-default-log```

```set firewall name LAN-to-WAN rule 1 action accept```

```set zone-policy zone WAN from LAN firewall name LAN-to-WAN```

Don't forget to ```commit``` and ```save```

![image](https://github.com/user-attachments/assets/adf77b13-5f99-43a7-918d-2cafe75c7d57)

### Step 9: Configure WAN-TO-LAN Firewall

Create the WAN-TO-LAN firewall, link it to the appropriate zones and allow established connections back from WAN to LAN. Do:

```set firewall name WAN-to-LAN default-action drop```

```set firewall name WAN-to-LAN enable-default-log```

```set firewall name WAN-to-LAN rule 10 state established enable```

```set firewall name WAN-to-LAN rule 10 action accept```

```set firewall name WAN-to-LAN rule 10 state related enable```

```set zone-policy zone LAN from WAN firewall name WAN-to-LAN```

...and don't forget to ```commit``` and ```save```

![image](https://github.com/user-attachments/assets/52dc2bab-286c-46b6-a11e-f63f6fac9dbd)

![image](https://github.com/user-attachments/assets/6977d2eb-7771-4423-9cb1-a0e8cbe1478f)

### Deliverable 5:  Submit a screenshot showing a LAN-TO-WAN browsing session between wks01 and champlain.edu

![image](https://github.com/user-attachments/assets/51a43cab-6f2c-4c55-b4c3-91e5468eac87)

### Step 10: Configure LAN to DMZ Firewall

Now we need to create a firewall to allow the approriate traffic between LAN and DMZ: port 80 (web)from LAN to web01 and port 22 from MGMT01 to the DMZ

Do:

```set firewall name LAN-to-DMZ rule 10 action accept```

```set firewall name LAN-to-DMZ rule 10 source address 172.16.150.0/24```

```set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3```

```set firewall name LAN-to-DMZ rule 10 protocol tcp```

```set firewall name LAN-to-DMZ rule 10 destination port 80```

```set firewall name LAN-to-DMZ rule 20 action accept```

```set firewall name LAN-to-DMZ rule 20 source address 172.16.150.10```

```set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.0/29```

```set firewall name LAN-to-DMZ rule 20 destination port 22```

```set firewall name LAN-to-DMZ rule 20 protocol tcp```

```set firewall name DMZ-to-LAN rule 1 action accept```

```set firewall name DMZ-to-LAN rule 1 state established enable```

```set firewall name DMZ-to-LAN rule 1 state related enable```

Don't forget to ```commit``` and ```save```

![image](https://github.com/user-attachments/assets/95bb7174-8803-40a0-8e8b-25a0fa9ed18d)

![image](https://github.com/user-attachments/assets/2599e0b7-5717-426e-8369-9357f87fa4d4)


### Deliverable 6:  Screenshot showing web session between wks01 and web01.

![image](https://github.com/user-attachments/assets/c77cff7e-7d65-4702-96ec-c0bcebe0a56a)

### Deliverable 7.  ssh into web01 from using the username testwazuhafterfirewall.  Attempt this until the session is closed by web01. Provide a screenshot similar to the one below that shows a related security event in wazuh, after fw1 was configured.

![image](https://github.com/user-attachments/assets/a5bfbae4-97f9-4da0-9ce5-62a6a891e4b0)

![image](https://github.com/user-attachments/assets/2ceb4ca8-0de0-4fc1-bef3-5db7ef489397)

## Task 2: Configuring fw-mgmt

Now that we know the basics, we will configure zones on fw-mgmt:

LAN-to-MGMT:

Create a LAN-to-MGMT firewall that:
*Allows 1514,1515/tcp from LAN to wazuh
*Allows 443/tcp from mgmt01 on LAN to wazuh
*Allows 22/tcp from mgmt01 on LAN to wazuh
*Allows established traffic back through the related firewall

MGMT-to-LAN:

Create a MGMT-TO-LAN firewall that:
*Allows MGMT to initiate any connection to the LAN
*Allows MGMT to initiate any connection to the DMZ
*Allows established traffic back again

To do this, we need to create one more firewall rule to fw01 to allow DMZ network hosts to access the DMZ network. The simplest way to implement this is to just tack it on to **LAN-to-DMZ** because MGMT is logically part of LAN, at least according to fw01.

```configure```

```set firewall name LAN-to-DMZ rule 11 action accept```

```set firewall name LAN-to-DMZ rule 11 protocol tcp```

```set firewall name LAN-to-DMZ rule 11 destination address 172.16.50.3```

```set firewall name LAN-to-DMZ rule 11 destination port 80```

```set firewall name LAN-to-DMZ rule 11 source address 172.16.200.0/28```

```commit``` and ```save```

![image](https://github.com/user-attachments/assets/2c6e2f2b-11ce-42ce-87e2-bbd5acde7147)

Now, we can begin on fw-mgmt in earnest. To create the LAN-to-MGMT firewall, do:

```set zone-policy zone LAN interface eth0```

```set zone-policy zone MGMT interface eth1```

```set firewall name LAN-to-MGMT rule 10 action accept```

```set firewall name LAN-to-MGMT rule 10 state established enable```

```set firewall name LAN-to-MGMT rule 20 action accept```

```set firewall name LAN-to-MGMT rule 20 destination address 172.16.200.10```

```set firewall name LAN-to-MGMT rule 20 destination port 1514,1515```

```set firewall name LAN-to-MGMT rule 20 protocol tcp```

```set firewall name LAN-to-MGMT rule 30 action accept```

```set firewall name LAN-to-MGMT rule 30 destination address 172.16.200.10```

```set firewall name LAN-to-MGMT rule 30 destination port 443```

```set firewall name LAN-to-MGMT rule 30 protocol tcp```

```set zone-policy zone MGMT from LAN firewall name LAN-to-MGMT```

Then for MGMT-to-LAN, do:

```set firewall name MGMT-to-LAN default-action drop```

```set firewall name MGMT-to-LAN enable-default-log```

```set firewall name MGMT-to-LAN rule 10 action accept```

```set firewall name MGMT-to-LAN rule 10 established enable```

```set firewall name MGMT-to-LAN rule 20 action accept```

```set firewall name MGMT-to-LAN rule 20 destination address 172.16.150.0/24```

```set firewall name MGMT-to-LAN rule 30 action accept```

```set firewall name MGMT-to-LAN rule 30 destination address 172.16.50.0/29```

```set zone-policy zone LAN from MGMT firewall name MGMT-to-LAN```

Then after all this, don't forget to ```commit``` and ```save```

### Deliverable 8.  Provide a screenshot similar to the one below

![image](https://github.com/user-attachments/assets/1f6ef526-ef99-4c6d-8485-53c8dc17383e)

### Deliverable 9.  Provide the output of: show zone on fw-mgmt

![image](https://github.com/user-attachments/assets/73078b71-ed1d-46a3-bd95-e1462ac53809)

### Deliverable 10.  Provide the output of: show firewall name LAN-TO-MGMT

![image](https://github.com/user-attachments/assets/d06324e1-6d9e-4a2c-82af-f58c69af4c5e)

### Deliverable 11.  Provide the output of: show firewall name MGMT-TO-LAN

![image](https://github.com/user-attachments/assets/da6afed7-9e30-459f-9c8c-cbf4469914be)

### Deliverable 12.  From mgmt01, Run an ssh test on web01 with a tag that indicates that this is a test of fw-mgmt.  Take a screenshot of the resulting log within wazuh.

![image](https://github.com/user-attachments/assets/3ce4993d-ecab-434f-a075-aaefb9ec2153)

# Reflection:

This lab was by far the most challenging yet. The zones were somewhat unintuitive and I had a hard time understanding them at first until I read some documentation and watched some videos. I still greatly prefer using GUI firewalls such as pfSense because in my opinion, they are easier to troubleshoot. But I understand that sometimes, the CLI is all you have. Eventually, I figured everything out. The biggest challenge by far was that I could not figure out why mgmt02 on MGMT could not access the web server web01 on DMZ. I spent hours pouring over my configurations, searching the web, even redoing my configs from the last snapshot. Eventually, I figured out that I needed to add one more rule to fw-mgmt to allow HTTP traffic from the MGMT network. The current configuration only allowed HTTP traffic from the LAN network. After I added an extra rule for this, everything worked as expected.

# Firewall Configurations:

I am currently dealing with an internet issue on my environment that is out of my control, so I cannot export the configuration textfile at the moment. For now, here are screenshots.

## fw-mgmt

![image](https://github.com/user-attachments/assets/694a4245-36c9-4dec-b24d-935becd1d7fb)

![image](https://github.com/user-attachments/assets/19d834be-a3f7-4c7e-bebb-3fd6cf213811)

![image](https://github.com/user-attachments/assets/8be8058b-3e1f-48ef-98bd-1ae8b38b4d12)

![image](https://github.com/user-attachments/assets/5a295bfa-d2d1-4c8e-8026-23991d9f0fc4)

## fw01

![image](https://github.com/user-attachments/assets/cb0b6c83-2e36-46af-8b5d-38ae29d7ed97)

![image](https://github.com/user-attachments/assets/cf280e2a-ffbf-4179-a40d-3d98df69c00a)

![image](https://github.com/user-attachments/assets/59f35fe0-7856-4f03-a545-357be7cb2cf6)

![image](https://github.com/user-attachments/assets/74d68e30-0b9a-4696-bcdd-7fb3e6818f5d)

![image](https://github.com/user-attachments/assets/6a60a0a5-13aa-47be-a4df-51ae5f2c25ea)