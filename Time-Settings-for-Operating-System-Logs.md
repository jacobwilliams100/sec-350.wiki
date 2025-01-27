# Ubuntu

On Ubuntu-based systems, we can change how time is logged by modifying ```/etc/rsyslog.conf``` and commenting-out the line: ```#$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat```

![image](https://github.com/user-attachments/assets/0c3d8c5c-c066-4d32-ac4c-3bb2794132ec)

and then restarting the rsyslog service with ```systemctl restart rsyslog```

# Rocky Linux/CENTOS

The process is identical on Rocky/CENTOS-based systems.

![image](https://github.com/user-attachments/assets/393bec37-7eb0-4558-b6b3-83323b761317)

# Windows

By default, Windows logs includes detailed, milisecond timestamps, but you can change the regional settings by going to **Control Panel->Clock and Region->Region**

![{1DED4F5B-1424-4CFB-8F14-7A917358F212}](https://github.com/user-attachments/assets/06d5061f-e59c-41f2-b7fc-fd70d9086f34)

![{DD8C0F61-941D-493B-AB37-53DB3ECCDEFF}](https://github.com/user-attachments/assets/ccdb3218-f394-4fc5-b26d-f5b40f18caab)

# MacOS

MacOS actually uses syslog too, however, the level of detail is mot modifiable. It goes down to the nanosecond by default. You can view logs in maximum detail with ```log show --info --debug```

![image](https://github.com/user-attachments/assets/41c71d21-f13f-47c2-a1d8-76b2ec7d32b5)

(image sourced from https://www.mac4n6.com/?offset=1588593600444&category=logs)