# Install Active Directory Domain Services on mgmt02. Join wks1 to your new domain. Provide a screenshot showing a whoami and an ipconfig /all on wsk1 that indicates you are logged in as a domain user yourname-user@yourdomain.local

Start by installing ADDS

![image](https://github.com/user-attachments/assets/20d9069a-113c-4349-854a-72e313f6a5cd)

Then on FW-MGMT we must open many ports to allow active directory to join and function

```set firewall name LAN-to-MGMT rule 40 action accept```

```set firewall name LAN-to-MGMT rule 40 description 'AD->MGMT02'```

```set firewall name LAN-to-MGMT rule 40 destination address 172.16.200.11```

```set firewall name LAN-to-MGMT rule 40 protocol tcp_udp```

```set firewall name LAN-to-MGMT rule 40 destination port '53,88,123,135,137-139,389,445,464,636,1024-65535,3268,3269'```

```set firewall name LAN-to-MGMT rule 40 source address ```172.16.150.0/24```

![image](https://github.com/user-attachments/assets/61ff32a0-e977-42b0-9957-35b0d2e6198b)

Then, you can join **wks01** to the domain by going to **Control Panel->Systemand Security->System->Change Settings**

join the domain using domain administrator credentials

![image](https://github.com/user-attachments/assets/3f0142ae-0637-4800-8641-3be5a6024677)

We can learn how to created Wazuh Agents on Windows by opening the web interface and going to **Agents->Deploy new agent**

![image](https://github.com/user-attachments/assets/0fc94e5d-1fa9-4b53-b653-287962db6b2c)

Run these commands on **wks01** and **mgmt02** in **Elevated Powershell** to add Wazuh Agents

![image](https://github.com/user-attachments/assets/b41f7ae3-6611-43ba-8632-93fefc195524)

They should both appear in the dashboard like this.