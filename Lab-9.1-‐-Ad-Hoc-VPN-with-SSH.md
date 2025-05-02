# Lab 9.1 - Ad Hoc VPN with SSH

## Enable RDP on mgmt02 if you've not done so already

Go to Start->Settings->Remote Desktop and turn the switch on.

Create a named administrator account if it does not already exist.

![image](https://github.com/user-attachments/assets/80c53247-562c-4e00-881d-59d75c35488c)

## Create the DMZ->LAN and LAN->MGMT rules necessary for RDP to connect to mgmt02

On **edge02**  on DMZ-to-LAN we must open port 3389 to **172.16.150.3** (fw-mgmt). To do this, enter:

```set firewall name DMZ-to-LAN rule 5 action accept```

```set firewall name DMZ-to-LAN rule 5 description "RDP->LAN"```

```set firewall name DMZ-to-LAN rule 5 destination address 172.16.150.3```

```set firewall name DMZ-to-LAN rule 5 destination port 3389```

```set firewall name DMZ-to-LAN rule 5 protocol tcp```

![image](https://github.com/user-attachments/assets/d7e60d7b-c7cb-4c88-9cf8-6009b20db9bc)

Then NAT must be adjusted to allow the traffic through. Do:

```set nat destination rule 30 inbound-interface eth0```

```set nat destination rule 30 translation address 172.16.150.3```

```set nat destination rule 30 protocol tcp```

```set nat destination rule 30 translation port 3389```

```set nat destination rule 30 destination port 3389```

![image](https://github.com/user-attachments/assets/e9dc416d-a3ad-4ba2-b885-4fef75085a5c)

Don't forget to ```commit``` and ```save``

Similarly, we must open up LAN-to-MGMT on FW-MGMT. Do:

```set firewall name LAN-to-MGMT rule 15 action accept```

```set firewall name LAN-to-MGMT rule 15 description "RDP->MGMT"```

```set firewall name LAN-to-MGMT rule 15 protocol tcp```

```set firewall name LAN-to-MGMT rule 15 destination port 3389```

```set firewall name LAN-to-MGMT rule 15 source address 172.16.150.0/24```

```set firewall name LAN-to-MGMT rule 1 destination address 172.16.200.11```

![image](https://github.com/user-attachments/assets/352673b4-3144-4515-85fc-7f6f567d7551)

Then set up the NAT with:

```set nat destination rule 10 inbound-interface eth0```

```set nat destination rule 10 translation address 172.16.200.11```

```set nat destination rule 10 protocol tcp```

```set nat destination rule 10 translation port 3389```

```set nat destination rule 10 destination port 3389```

![image](https://github.com/user-attachments/assets/cc3d1021-9091-4278-a473-12dbc5a629ff)





Don't forget to ```commit``` and ```save```
