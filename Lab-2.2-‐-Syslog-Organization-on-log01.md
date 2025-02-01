We will spend considerable time both implementing security controls and the means to monitor these controls. An understanding of logging and logging architecture is critical for continuous monitoring.  We will start with traditional syslog servers and later we will leverage host based agents to report events of interest.

# Set up mgmt01

## 1. Mgmt01 should be placed on your LAN (update VMware adapter)

![image](https://github.com/user-attachments/assets/4bf052bb-14ab-42f3-bae3-93be4ec10cc8)

## 2. Give it the appropriate IP address

Correct address from spreadsheet is ```192.16.50.10/24```

![image](https://github.com/user-attachments/assets/65ac0b91-041f-4989-9d28-882daa8b5309)

## 3. Change the default password and create a named administrative user.

To change the default password, simply enter ```passwd```

![image](https://github.com/user-attachments/assets/befd08a1-e025-48d0-bc03-ce51cd7781b1)

To create a new user, do ```sudo adduser (username)``` and add it to to the sudo group with ```sudo usermod -aG sudo (username)```

![image](https://github.com/user-attachments/assets/aa5d4e30-b693-447d-813b-708417c4d512)

and then switch to the new user with ```su (username)```

![image](https://github.com/user-attachments/assets/49698399-8725-47eb-8537-92fb18d6be5a)

## 4. NAT source rule for LAN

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

![image](https://github.com/user-attachments/assets/bd366bc6-b37e-47fe-bd88-3e78ff519691)
