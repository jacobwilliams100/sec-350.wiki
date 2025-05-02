# Lab 9.1 - Ad Hoc VPN with SSH

## Enable RDP on mgmt02 if you've not done so already

Go to Start->Settings->Remote Desktop and turn the switch on.

Create a named administrator account if it does not already exist.

![image](https://github.com/user-attachments/assets/80c53247-562c-4e00-881d-59d75c35488c)

## Create the DMZ->LAN and LAN->MGMT rules necessary for RDP to connect to mgmt02

On **edge02**  on DMZ-to-LAN we must open port 3389 to **172.16.150.3** (fw-mgmt). To do this, enter:

```set firewall name DMZ-to-LAN rule 5 action accept```

```set firewall name DMZ-to-LAN rule 5 description "RDP->LAN"```

```set firewall name DMZ-to-LAN rule 5 destination address 172.16.200.11```

```set firewall name DMZ-to-LAN rule 5 destination port 3389,13389```

```set firewall name DMZ-to-LAN rule 5 protocol tcp```

![image](https://github.com/user-attachments/assets/0723eae9-95c9-4292-a36c-7c33feed6245)

Don't forget to ```commit``` and ```save``

Similarly, we must open up LAN-to-MGMT on FW-MGMT. Do:

```set firewall name LAN-to-MGMT rule 5 action accept```

```set firewall name LAN-to-MGMT rule 5 description "RDP->MGMT"```

```set firewall name LAN-to-MGMT rule 5 destination port 3389```

```set firewall name LAN-to-MGMT rule 5 protocol tcp```

![image](https://github.com/user-attachments/assets/460a3a31-6aca-4aa1-84ca-dbeae17ad619)

Don't forget to ```commit``` and ```save```

Then on **traveler02**, open the tunnel with ```ssh -v -N -L 13389:172.16.200.11:3389 jake@10.0.17.127```

Then open Remote Desktop Connection and connect to ```127.0.0.1:13389```

![image](https://github.com/user-attachments/assets/252eabd9-3654-4062-9668-833ab5502ccd)

Log in as the named account from earlier

![image](https://github.com/user-attachments/assets/d337f553-084e-4963-8a67-7550b3a04c1e)

Connection has opened

![image](https://github.com/user-attachments/assets/2ced2aa8-4df5-4883-9295-7d56f92375d0)

