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

```delete firewall name DMZ-to-WAN rule 999 ```

```commit``` and ```save```

![image](https://github.com/user-attachments/assets/0f56ae6d-0c0a-4c62-bbe5-7e425ea5da47)

**web1** should no longer be able to reach the web

![image](https://github.com/user-attachments/assets/45acab27-be8f-4f29-83ac-b361d0caafe7)

## Deliverable 1.  Restart httpd on web01.  Provide two screenshots similar to the ones below that shows that the security2_module is loaded.

![image](https://github.com/user-attachments/assets/f73a441a-f76f-4282-ab2f-2b49b0aaf63f)

For the next one - you need to find the Apache (aka httpd) “error_log”

![image](https://github.com/user-attachments/assets/9223210f-fd2d-4602-9ceb-f5093a10bd27)

# Testing ModSecurity

## Deliverable 2.  Provide a screenshot showing that you can get to web01 from rw01.  

Make sure you show your are on rw01 (hostname).  Depending on the default rules, modsecurity may not allow you to browse by IP.  If this happens, figure out how to allow IP's in urls.

NOTE: If Web01 returns the sample Apache page - create a custom index.html file in /var/www/html that has your name, SEC-350, and Web-01 identified.

![image](https://github.com/user-attachments/assets/a39b32be-0e16-4b03-bfaf-84d5a44ea04d)


# shell.php

Download a php webshell to /var/www/html/shell.php on web01.  I used this [one](https://gist.github.com/joswr1ght/22f40787de19d80d110b37fb79ac3985) but you are welcome to try your own (see your Tech Journal from SEC-260).

You can either download it directly from here (re-making the 999 rule):

https://gist.github.com/joswr1ght/22f40787de19d80d110b37fb79ac3985

Or copy paste the contents to ```/var/www/html/shell.php```

![image](https://github.com/user-attachments/assets/13c53980-1e3b-4cff-ae76-f39a15203ce9)

## Deliverable 3.  Use the php webshell to execute a command like ifconfig, hostname or whoami.  Provide a screenshot showing remote code execution like the one below.  You may need to be explicit about the path of the program you wish to run

![image](https://github.com/user-attachments/assets/ba76e80a-1350-43c4-a392-f6b8eae2f8e4)

## Deliverable 4. provide a screenshot that shows what happens when you attempt to run the following command within your webshell.

```cat /etc/passwd```

![image](https://github.com/user-attachments/assets/c9aace7e-f4d9-4a56-93d5-01cc2b577a33)

## Deliverable 5.  Find the error or warning associated with Deliverable 4 in the apache error_log.  Provide a screenshot.

![image](https://github.com/user-attachments/assets/3ecb8bfd-c522-4e26-b92a-b33e410ce8ad)

## Deliverable 6.  Find the same alert in wazuh, provide a screenshot similar to the one below.  You will see two types of events. 404 events directly from the apache logs but you should see some modsecurity events as well.

![image](https://github.com/user-attachments/assets/47f53874-b0a2-41c2-b9cf-ca50c4e3634e)

![image](https://github.com/user-attachments/assets/b410d9dc-60d9-46ae-bfc5-411408ea04b6)

# Reflection

This lab was relatively easy. The most difficult part was the firewall rules, but honestly I am getting used to them by now. The mod-security installation was painless, and it seemlessly integrated with Wazuh's log collection which I already established. Similarly, the web shell was easy to set up and test. The hardest part was finding out where the logs were stored, but that was not so hard either, it only took a quick web search. Overall, mod_security is a powerful tool, and with Wazuh integration, it gives an administrator an easy way to detect threats to their web servers.