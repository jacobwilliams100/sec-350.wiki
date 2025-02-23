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
