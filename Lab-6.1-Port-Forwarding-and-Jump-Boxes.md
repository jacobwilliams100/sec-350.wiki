rw01 has a bit too much information about our internal DMZ network.  Specifically, rw01 knows the internal routing for our DMZ and used this information to create a static route from SEC350-WAN to the DMZ.  A better alternative is to mask the presence of the DMZ altogether with NAT destination rules.

# Remove your static route from rw01

To do this, we do:

```sudo ip route del 172.16.50.0/29 via 10.0.17.x```

## Deliverable 1.  Provide a screenshot from rw01 similar to the one below that no longer shows the route to the DMZ network.

![image](https://github.com/user-attachments/assets/7f3e0d50-49db-4272-b25e-72e1113cfc73)

# Port Forwarding

We've worked with NAT source rules when dealing with traffic from inside the network going out to the WAN.  Now we are going to add a NAT destination rule (a.k.a. port forwarding) so that any port 80 traffic coming to our firewall's WAN/eth0 interface will be forwarded on to web01. 
* The destination port refers to the port received by eth0 on fw1
* The inbound interface is eth0/WAN
* The address received is "translated" and forwarded to web01 port 80

To implement this, we do:

```configure```

```set nat destination rule 10 description HTTP->WEB01```

```set nat destination rule 10 destination port 80```

```set nat destination rule 10 inbound-interface eth0```

```set nat destination rule 10 protocol tcp```

```set nat destination rule 10 translation address 172.16.50.3```

```set nat destination rule 10 translation port 80```

Don't forget to ```commit``` and ```save```

![image](https://github.com/user-attachments/assets/ed91f34a-dd59-4fe8-b31d-da87ecd1dbe6)

## Deliverable 2.  Provide a screenshot similar to the one below that shows a curl to your fw01's eth0 interface's IP address.

![image](https://github.com/user-attachments/assets/2e6f0f62-85ad-4fde-9226-0081c5bb6745)

# The Jump Box

A Jump Box is a system, normally exposing SSH, RDP or a VPN port to a less secure network.  It is typically located within a DMZ and is used as an initial access point for remote administration.  Once authenticated to the Jump Box, you can leverage its position in the network to pivot to internal systems (so can an attacker).  It is regularly used in industry when someone needs network access.  The Jump Box needs to be resistant to Bruteforce password attacks and be watched like a hawk. Its access to internal networks should be restricted to what it needs and no more. We are going to deploy one of these to the DMZ for our external web admin to use when administering the web server.

Configure jump to have the following characteristics:
* Network: DMZ Network
* IP Address: 172.16.50.4/29
* hostname: jump-yourname


Thanks to the suggestion of some of my classmates, I diverged from the instructions slightly and decided to set up log01 as the jumpbox because it is not hosting the wazuh server.

Start by putting it on DMZ if it isn't already, and start it up

![image](https://github.com/user-attachments/assets/5cf14ea8-a15e-46c1-9138-78f4dbe3a16e)

Change its IP address to ```172.16.50.4/29``` and hostname to (easiest with ```sudo nmtui```)

![image](https://github.com/user-attachments/assets/46ea3703-3011-406e-a332-a21e50d9766f)

![image](https://github.com/user-attachments/assets/5568a5fa-5bc7-4577-99d7-bb83ae850b01)

## Deliverable 3. Provide a screenshot similar to the one below that shows the IP address, and a curl to jump's nextdoor neighbor, web01

![image](https://github.com/user-attachments/assets/f6d83b69-05f8-44e1-a98b-d6e27cc3e488)

# Firewalls and SSH

### 1: Adjust the firewall rules from LAN-TO-DMZ  such that mgmt01 can ssh into any server on the DMZ.

To do this, do:

```set firewall name WAN-to-DMZ rule 20 action 'accept'```

```set firewall name WAN-to-DMZ rule 20 description 'SSH WAN to DMZ'```

```set firewall name WAN-to-DMZ rule 20 destination address 172.16.50.4```

```set firewall name WAN-to-DMZ rule 20 destination port 22```

```set firewall name WAN-to-DMZ rule 20 protocol 'tcp'```

```commit``` and ```save```

![image](https://github.com/user-attachments/assets/ae7fca1d-0c46-4e2c-9900-afa69f136d4c)

### 2: Make sure that fw01 is only listening for SSH on the LAN interface (172.16.150.2) and not on all interfaces (0.0.0.0/0)

To do this, do:

```configure```

```del service ssh listen-address 0.0.0.0```

```set service ssh listen-address 172.16.150.2```

```commit``` and ```save```

![image](https://github.com/user-attachments/assets/bdd8e135-8b37-43b7-ac89-1c21c1c12a74)

Lastly, do this to enable SSH WAN->jump:

```set nat destination rule 20 destination port 22```

```set nat destination rule 20 inbound-interface eth0```

```set nat destination rule 20 protocol tcp```

```set nat destination rule 20 translation address 172.16.50.4```

```set nat destination rule 20 translation port 22```

```set nat destination rule 20 description WAN->jump```

```commit``` and ```save```

![image](https://github.com/user-attachments/assets/c8b07f00-4e71-492f-ba15-d2f12e73c4d0)

# Key Generation on rw01

On rw01, create a dedicated keypair that will only be used for ssh access to jump. make sure to name the keypair something other than the default and add a comment indicating its purpose.  Make sure to add a passphrase when prompted.

To do this, do:

```ssh-keygen -t rsa -C "keyname"```

![image](https://github.com/user-attachments/assets/38965a37-b453-40fc-b664-717dfe258b41)

# Passwordless User on jump

Figure out how to create a passwordless user called yourname-jump on jump.  Figure out how to copy over the public component of the jump keypair you just created on rw01 to new users .ssh/authorized_keys file.  Make sure to document this in your tech journal.  This will require some research and likely a lot of troubleshooting to make happen.

