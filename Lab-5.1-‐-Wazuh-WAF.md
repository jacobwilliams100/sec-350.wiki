# Wan-to-DMZ

If not already present, we need to add a new permanent rule to vyos such that established connections from the DMZ-to-WAN are allowed back through the WAN-to-DMZ firewall.  If that rule (typically rule 1) is not there, add it.

We do this on **fw01:**

```configure```

```set firewall name WAN-to-DMZ rule 1 action accept```

```set firewall name WAN-to-DMZ rule 1 state established enable```

```set firewall name WAN-to-DMZ rule 1 state related enable```

```commit``` and ```save```

![image](https://github.com/user-attachments/assets/8207b04d-045f-4ac7-ab5d-16cc69f8641e)


# DMZ-to-WAN

Again, we may need to add a temporary rule for software updates that we either delete, disable or discard when complete.  This rule should have the following characteristics.
* Set the rule number to 999 or similar
* Set the action to accept (this is wide open)
* Set the source ip address to be the web server

To do this (also on **fw01), we do:

```configure```

```set firewall name DMZ-to-WAN rule 999 action accept```

```set firewall name DMZ-to-WAN rule 999 source address 172.16.50.3```

```commit``` and ```save```

![image](https://github.com/user-attachments/assets/3e1a35fa-2039-40d7-8465-0155a0e1e14d)

### Testing

**web01** should now be able to ping the internet (for now)

![image](https://github.com/user-attachments/assets/f87402ae-b2b4-4060-a536-11c05a79dd2a)

# Adding mod_security, the core rule set and php to web01

There are far too many inaccurate guides on mod_security out there, so please just use the following unless you have done this a bunch of times before.  The following command will install mod_security, the core ruleset associated with this layer 7 firewall and the php necessary to make a webshell work.

```
sudo yum install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y
```

![image](https://github.com/user-attachments/assets/31155174-d981-4b53-bbe9-fc66f75eee17)

![image](https://github.com/user-attachments/assets/5c5b10a3-7320-45ab-a923-9a45ab4a0ea3)

### Deleting rule 999

Now that it is installed, we have no use for this rule anymore. Back om **fw01** do:

```delete firewall rule name WAN-to-DMZ rule 999 ```

```commit``` and ```save```

![image](https://github.com/user-attachments/assets/d3ccf64a-cceb-4e23-8672-f455953f0a6c)

**web1** should no longer be able to reach the web

