# Configuring rw01

Log into vSphere, and ensure **rw01** is on the **WAN** network and connected

![image](https://github.com/user-attachments/assets/bb4c333d-58f3-41ed-ad5b-f1d442668da9)

Then power-on, and take an initial snapshot if you wish

Log in with the default credentials, and change the password with ```passwd```

![{CF9B4904-2FB8-452B-9CF8-4B526663AEF5}](https://github.com/user-attachments/assets/1e2d9848-1211-46e2-835f-41745422544d)

Add a new sudouser, with your own name. Use ```sudo adduser (yourname)``` and ```sudo usermod -aG sudo (yourname)```

![image](https://github.com/user-attachments/assets/4e2cb385-c6c7-40fc-8dfc-27324117bdb2)

Change your hostname with ```sudo hostnamectl set-hostname rw01-(yourname)```

![{99B8CBAC-C6D1-4EF6-8ED7-0C5D5AEC4B3F}](https://github.com/user-attachments/assets/b6574980-ca73-4a36-9e2d-5758025d2469)

Then use ```nmtui``` to configure your network settings assigned to you from the spreadsheet

* IPV4 Address: ```10.0.17.xx/24``` (look at the spreadsheet for your assignment)
* Gateway: ```10.0.17.2```
* DNS servers: ```10.0.17.2```

![{CCA845E3-0357-4D95-9C06-8BAAC83789AA}](https://github.com/user-attachments/assets/8ffcac6b-f93b-407c-a4ad-a86e65bebe30)

Then deactivate and reactivate for good measure

![{3AF0233F-B75A-4647-A691-83676A1D9764}](https://github.com/user-attachments/assets/654c66ec-92a8-4c1f-9969-0b760bf44629)

## Deliverable 1:  Using rw01's web browser, go to champlain.edu.  Take a screenshot that shows your vsphere console name and your browser window similar to the following screenshot.

![image](https://github.com/user-attachments/assets/bffb47ea-35ff-41db-968f-8058e7d51235)

# Configuring basic routing on fw01

