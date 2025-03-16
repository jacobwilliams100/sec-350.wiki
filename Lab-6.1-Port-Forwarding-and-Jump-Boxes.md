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

This should have been done in Lab 4.1, but in case it is missing, do:

```set firewall name LAN-to-DMZ rule 20 action accept```

```set firewall name LAN-to-DMZ rule 20 source address 172.16.150.10```

```set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.0/29```

```set firewall name LAN-to-DMZ rule 20 destination port 22```

```set firewall name LAN-to-DMZ rule 20 protocol tcp```

![image](https://github.com/user-attachments/assets/3d16d42a-311b-49f8-8049-7f85a68e2fdb)

### 2: Make sure that fw01 is only listening for SSH on the LAN interface (172.16.150.2) and not on all interfaces (0.0.0.0/0)

To do this, do:

```configure```

```del service ssh listen-address 0.0.0.0```

```set service ssh listen-address 172.16.150.2```

```commit``` and ```save```

![image](https://github.com/user-attachments/assets/c44cc1a7-ac1a-446f-a96b-144df8b5fbc4)

# Key Generation on rw01

On rw01, create a dedicated keypair that will only be used for ssh access to jump. make sure to name the keypair something other than the default and add a comment indicating its purpose.  Make sure to add a passphrase when prompted.

To do this, do:

```ssh-keygen -t rsa -C "keyname"```

![image](https://github.com/user-attachments/assets/d49130f1-7716-4124-8aa7-36a8d68217df)

# Passwordless User on jump

Figure out how to create a passwordless user called yourname-jump on jump.  Figure out how to copy over the public component of the jump keypair you just created on rw01 to new users .ssh/authorized_keys file.  Make sure to document this in your tech journal.  This will require some research and likely a lot of troubleshooting to make happen.

To create the passwordless user, I did:

```sudo adduser -m jake-jump```

```sudo mkdir -p /home/jake-jump/.ssh```

![image](https://github.com/user-attachments/assets/232bddf8-7472-4100-bbab-eda075a2eb5e)

Then to move the public key over using scp I created a temporary rule on fw01 to move the key from rw01 to jump:

```set firewall name DMZ-to-WAN rule 500 action accept```

```set firewall name DMZ-to-WAN rule 500 source address 172.16.50.4```

then ```commit``` and ```save```

![image](https://github.com/user-attachments/assets/af297714-97ab-4456-a120-588c24beb295)

On jump, you should now be able to import the key via:

```sudo scp champuser@10.0.17.x:/home/champuser/.ssh/id_rsa.pub /home/jake-jump/.ssh/authorized_keys```

Now we can delete rule 500 since we no longer need it. Do:

```delete firewall name DMZ-to-WAN rule 500```

```commmit``` and ```save```

To finish setting up the passwordless SSH, we need to do a couple more things:

Set the permissions for the key with:

```chmod 600 /home/jake-jump/.ssh/authorized_keys```

```chmod 700 /home/jake-jump/.ssh```

```sudo chown -R jake-jump:jake-jump /home/jake-jump/.ssh```

Then enable public key authentication by modifying sshd_config:

do ```vi /etc/ssh/sshd_config```

and Uncomment the line that says "PubkeyAuthentication yes"

![image](https://github.com/user-attachments/assets/22129700-7a07-4e58-b9cb-e8bb532b631e)

Lastly, restart the sshd service with ```systemctl restart sshd```

# Port Forward TCP/22 -> Jump

Create a port forward for tcp/22 on the firewall and have it redirected to jump

do these on fw01:

```set nat destination rule 20 description "SSH->JUMP```

```set nat destination rule 20 inbound-interface eth0```

```set nat destination rule 20 destination port 22```

```set nat destination rule 20 protocol tcp```

```set nat destination rule 20 translation address 172.16.50.4```

Don't forget to ```commit``` and ```save```

![image](https://github.com/user-attachments/assets/42aa5181-deb4-44d7-936d-1904dfe6dc66)

Adjust WAN-TO-DMZ to allow SSH from WAN into jump

to do this, do:

```set firewall name WAN-to-DMZ rule 20 action accept```

```set firewall name WAN-to-DMZ rule 20 description "SSH"```

```set firewall name WAN-to-DMZ rule 20 destination address 172.16.50.4```

```set firewall name WAN-to-DMZ rule 20 destination port 22```

```set firewall name WAN-to-DMZ rule 20 protocol tcp```

Don't forget to ```commit``` and ```save```

![image](https://github.com/user-attachments/assets/77a5d5ce-4c7f-4ee9-a1c0-e615aedf845d)

You should now be able to use the passwordless SSH login from RW01 to JUMP!

## Deliverable 4.  Provide a screenshot similar to the one above that shows a passwordless login from rw01 to jump via tcp/22 directed to fw01's eth0 IP address.

![image](https://github.com/user-attachments/assets/eb12cb77-d81e-4253-8b36-3b7a3be26688)

# Create an account for the internal admin

So the external user gets into jump using an ssh key, you will still want to manage jump via SSH from mgmt01.  Make sure you have a named administrative user so you can login as something other than champuser.  When you are done you should have a remote unprivileged passwordless user called yourname-jump, a privileged (sudo) user called yourname.  You can check your work with something like:

![image](https://github.com/user-attachments/assets/b273fdea-1ed5-4d19-9c69-cc0fd54dd823)

In this case, I still had the ```jake``` sudo user from the previous lab, so that will work for now.

# Wazuh agent on Jump

Figure out how to install the wazuh agent on jump.  Note, you can pull the deb package down to mgmt01, scp it to jump and then execute the installation command against the agent installation package.  In this way, you don't have to open up the DMZ-to-WAN firewall.  Provide a screenshot showing the successful registration of your jump server's agent.

Instead, I decided to download the package directly to RW01 and SCP it over to the jump box.

![image](https://github.com/user-attachments/assets/9e1f85ef-88d1-4722-8fc6-bca299f36230)

Then I got the instructions from the Wazuh webclient and ran them

![image](https://github.com/user-attachments/assets/af7be466-d486-4e3d-bf3f-c2c6707f82ce)

With some slight adaptations, these commands worked, except I needed to use rpm instead of yum due to lack of internet connection.

![image](https://github.com/user-attachments/assets/f7ffa928-bb60-485b-b8c9-8b6c24200812)

## Deliverable 5: Provide a screenshot showing the successful registration of your jump server's agent.

![image](https://github.com/user-attachments/assets/dfc7871d-7d64-4ebd-9cc3-874f87d6ef0e)

## Deliverable 6.  Tech Journal

You are reading it.

## Deliverable 7.  Reflection.  What gave you issues in the lab and how did you overcome them?  Note, this reflection can be either placed in your journal or can be submitted as part of the lab submission.

When I was younger, I used to do very rudimentary port forwarding to host game servers to play with my friends. In this lab, I got to revisit the principle, and learned how to use NAT destination rules to redirect traffic entering the router based on port. This lab was actually the most challenging yet, aside from 4.1. The part that gave me real difficulty was the passwordless SSH setup. I spent so long trying to figure out why the keys were not working, and it turns out I somehow accidentally saved the key inside the ```/home/jump-jake/.ssh/authroized_keys``` as a directory instead of a file. Once I did some reading to figure this out, I was able to correct my mistake and it worked fine. Setting up Wazuh on jump was also a bit challenging because the machine did not have internet access, but I succeeded by using RW01 to SCP the wazuh agent deb file over, and installing it with rpm.