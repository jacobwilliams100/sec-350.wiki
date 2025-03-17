OSQuery is a SQL-like tool that allows users to make SQL-like queries against an operating system as if it were a database.


# Installing OSQuery on Windows

To install OSQuery on Windows, you must download it from https://osquery.io/downloads

![image](https://github.com/user-attachments/assets/29a944d8-ace3-4976-befa-65a3bc9fa9b9)

Simply run the installer:

![image](https://github.com/user-attachments/assets/40b00868-31ee-465b-8237-a5bb1b3d4262)

The default settings are fine for most use


# Installing OSQuery on Rocky Linux

Do ```sudo curl -L https://github.com/osquery/osquery/releases/download/5.9.1/osquery-5.9.1-1.linux.x86_64.rpm -o /tmp/osquery.rpm```

then

```sudo rpm -ivh /tmp/osquery.rpm```

![image](https://github.com/user-attachments/assets/191408da-7630-4ae5-8839-42d674bc6c06)

# Integration with Wazuh

I will show you how to integrate OSQuery and Wazuh

This assumes that:
* The PC has Wazuh agent installed already and is connected to the Wazuh server
* The PC is running CENTOS 7
* The PC has OSQuery installed

## Setting up osquery.conf

OSQuery comes with an example config file that we will start with. To start using it, run:

```cp /opt/osquery/share/osqiery/osquery.example.conf /etc/osquery/osquery.conf```

### Packs 

By default, OSQuery comes with several "packs" of pre-defined queries for different purposes such as incident response and hardware monitoring. They can be very useful, allowing PC hardware metrics such as memory and disk usage to be monitored on the fly, or find software on the system with known vulnerabilities. If this is interesting or useful to you, you may uncomment these. I will leave them uncommented for now to keep the dashboard uncluttered.

![image](https://github.com/user-attachments/assets/b0d42b91-6ca1-47ef-8aab-fdded9f19d87)

### Schedules

The simplest way of integrating OSQuery with Wazuh is by scheduling events. This allows the user to set up predefined custom queries to run at a specific interval. For testing this lab, I created this ```user_activity``` query, which queries the system for user logins from the last minute, every minute. As a result, it should show all user logins on the system. It will be useful for detecting which users have accessed the system and when, including rogue users who should not be on the system.

```
"user_activity": {
"query": "SELECT username, type, time, host FROM last WHERE time > (SELECT time() - 60);",
"interval": 12,
"description": Monitor user login in last minute"
}
```

![image](https://github.com/user-attachments/assets/783967bd-11e3-47d0-97a2-aba7c86f5be2)

## Enabling Wazuh Extension

In the Wazuh web dashboard, go to **Settings->Modules**

![image](https://github.com/user-attachments/assets/9a2a52af-ba81-4e4c-8ea7-1f408f0884a3)

Scroll down and **enable** the **OSQuery extension**

![image](https://github.com/user-attachments/assets/23f25300-9ecc-4f04-a60d-0016ff3b5488)

## agent.conf

Now go to **Management->Groups**

![image](https://github.com/user-attachments/assets/19133ff7-8d35-4321-8731-6498f73a8f1a)

Click **Linux** (or whatever group the desired PC is in)

![image](https://github.com/user-attachments/assets/e5c71a06-bcb5-4f78-99d9-d36219ed73bb)

Go to the **Files** tab

![image](https://github.com/user-attachments/assets/1a7d8af6-436f-41c1-856a-b2d0c88325fa)

And for **agent.conf** click the **edit** button

![image](https://github.com/user-attachments/assets/db2e0b28-bd78-4466-905d-1a49d9d33018)

In this file, we need to define a few elements:

* Define a **wodle** for osquery
* Enable it **(set disabled to no)**
* Set it to run **as a daemon**
* Define the **bin path** (If you don't know what it is, run ```which osqueryd```)
* Define the **log path** (Default: ```/var/log/osquery/osqueryd.results.log```)
* Define the osquery config path (the one we copied earlier)

Once you have done this, click **Save**

![image](https://github.com/user-attachments/assets/52dbac9b-c993-4ecd-8616-7a9d1b3b3ab2)

Clicking **Save** will automatically restart the OSQuery daemon and Wazuh Agent, remotely

## Testing

To see the OSQuery events, go to **Modules->Osquery**

![image](https://github.com/user-attachments/assets/76dfcd27-f744-40cd-8bd4-daa0242c646d)

Then click **Events**

![image](https://github.com/user-attachments/assets/ed5aab89-4c52-42de-8ea4-e3859448c66c)

Responses to **scheduled** queries should populate here. For example, here is a result showing the user **jake** logging in

![image](https://github.com/user-attachments/assets/f8289b16-e344-4d71-9c82-ae0c59e5b30d)

# Sources:

* https://www.youtube.com/watch?v=zT5RpPR7uhg
* https://documentation.wazuh.com/current/user-manual/capabilities/system-inventory/osquery.html

