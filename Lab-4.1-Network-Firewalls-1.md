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

```set firewall name DMZ-to-WAN rule 1 state establish 'enable'```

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

![image](https://github.com/user-attachments/assets/c16b4ef0-440e-479b-8384-d723719aae7d)

### Step 8: Configure LAN-TO-WAN Firewall

