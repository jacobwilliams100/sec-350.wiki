For this project, I decided to implement WireGuard as a VPN solution for the network. Ultimately, I was not successful. But I documented most of the actions I tried to get it to work.

# Installing WireGuard on JUMP

It was decided that **NGINX** would host the WireGuard VPN because it is essentially unused at this time. 

To get it back online to download the software, a temporary firewall rule was created on edge02 to facilitate it.

```set firewall name DMZ-to-WAN rule 500 action accept```

```set firewall name DMZ-to-WAN rule 500 source address 172.16.50.3```

![image](https://github.com/user-attachments/assets/6ee84602-69e5-4ffe-bda3-e2d0e1a7585f)

Then wireguard can be installed with:

```sudo apt update```

and

```sudo apt install wireguard```

![image](https://github.com/user-attachments/assets/5349b807-d634-4e97-a822-93f20fdebafb)

Then generate the server keys with:

```cd /etc/wireguard```

```umask 077```

```wg genkey | tee privatekey | wg pubkey > publickey```

Then create a server config file with ```sudo nano /etc/wireguard/wg0.conf``` and add these contents:

```
[Interface]
Address = 10.200.200.1/24
ListenPort = 51820
PrivateKey = <contents of privatekey file>
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE

# Client (traveler) config
[Peer]
PublicKey = <will add after generating on traveler>
AllowedIPs = 10.200.200.2/32
```

![image](https://github.com/user-attachments/assets/1fcdb13e-28bc-4d9a-aabb-fbe5dffe3b01)

Enable IP Forwarding:

```sudo sysctl -w net.ipv4.ip_forward=1```

```sudo echo "net.ipv4.ip_forward=1" >> /etc/sysctl.conf```

Lastly, open port with:

```sudo ufw allow 51820/udp```

# Configure Firewall Rules on Edge02

We must add a new rule to allow WireGuard traffic from Traveler to NGINX. Do:

```
set firewall name WAN-to-DMZ rule 100 action accept
set firewall name WAN-to-DMZ rule 100 protocol udp
set firewall name WAN-to-DMZ rule 100 destination port 51820
set firewall name WAN-to-DMZ rule 100 destination address 172.16.50.3
```

![image](https://github.com/user-attachments/assets/9b2fdf65-ebdc-4abd-907b-8a916b1b92f1)

# Configure Firewall Rules on FW-MGMT

Additionally, we must add a new rule to FW-MGMT to allow traffic from NGINX to MGMT2. Do:

```
set firewall name DMZ-to-MGMT rule 100 action accept
set firewall name DMZ-to-MGMT rule 100 protocol tcp
set firewall name DMZ-to-MGMT rule 100 destination port 3389
set firewall name DMZ-to-MGMT rule 100 destination address 172.16.200.11
set firewall name DMZ-to-MGMT rule 100 source address 172.16.50.3
```

![image](https://github.com/user-attachments/assets/6e0d1e8c-54fa-4efc-be5f-cfb1f3fc2d53)

# Install WireGuard on traveler

Now, WireGuard must be installed on traveler. It may be downloaded from https://download.wireguard.com/windows-client/wireguard-installer.exe

Once installed, **Add empty tunnel...**

![image](https://github.com/user-attachments/assets/15b38d2c-9804-46bb-b209-e34a28681c88)

And add the following text:

```
[Interface]
PrivateKey = <generated private key>
Address = 10.200.200.2/24
DNS = 8.8.8.8

[Peer]
PublicKey = <nginx public key>
Endpoint = 10.0.17.127:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

Fill the Public and Private Key slots with the ones  that come with the file, give it a name and save.

![image](https://github.com/user-attachments/assets/52b64426-eb5c-4bdf-9716-380bfcf7e4e1)

# Connect and Test

WireGuard appears to connect and transmit data to the correct endpoint and port, but does not receive anything back.

![image](https://github.com/user-attachments/assets/67ec4c85-8a3a-4100-99e1-b829744c029b)

Traveler seems to believe that it is on the VPN and is able to ping its own IP on the network, but not NGINX.

![image](https://github.com/user-attachments/assets/90289b91-a89d-478e-9762-39d99395bea9)

And RDP cannot initiate a connection to MGMT02.

![image](https://github.com/user-attachments/assets/e05f20b2-4f2b-4205-8a4c-55fb7407b265)

# Troubleshooting

These the steps tried to resolve this issue:

* Double-checking and re-writing the firewall rules and NAT rules.
* Generating new keypairs to replace the old ones, and verified both sides had matching keys.
* Disabling firewalls on NGINX and traveler.
* Used tools such as PortQry to test network connectivity between NGINX and traveler.
* Enabled WireGuard logging to try to see what was happening when Traveler connected.

# References

https://www.wireguard.com/quickstart/

https://markliversedge.blogspot.com/2023/09/wireguard-setup-for-dummies.html

https://www.netmaker.io/resources/wireguard-vpn

https://www.digitalocean.com/community/tutorials/how-to-set-up-wireguard-on-ubuntu-20-04