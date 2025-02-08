You've seen what a centralized syslog server can do in terms of receipt and organization of log files from across the enterprise.  In this new lab, we are going to experiment with a far more modern logging system called Wazuh.  Wazuh is one of several ELK based SIEMs.  We are using this one because of the relatively ease of installation as well as functionality.  Unlike a traditionally syslog client and server, Wazuh allows us to install agents on supported systems.  Agents can refine that information sent to their SIEM for streamlined analysis.

# Installation

For a single node installation of Wazuh, run the following command on jump:

```curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i```

It will look a bit like this when it is finished:

![image](https://github.com/user-attachments/assets/64cf63b3-46ba-42f3-9215-0b47f0532732)

You should now be able to reach the web interface from a browser tab on mgmt01

![image](https://github.com/user-attachments/assets/7b881caf-88d1-4b9b-9acb-011e4355f4b9)

Then log in with the credentials provided in the post-install message.

## Deliverable 1.  A screenshot that clearly shows your wazuh server as accessed via mgmt01 similar to the one below

![image](https://github.com/user-attachments/assets/832a8e8c-670e-45f9-82b0-73a7751b1963)

# Wazuh/OSSEC Agent on web01

From the Wazuh homepage, go to Modules->Management->Groups

![image](https://github.com/user-attachments/assets/259bfdd0-71e6-4c82-a4c6-238d207cd02d)

and create a new group called **linux**

![image](https://github.com/user-attachments/assets/935fb55f-0667-4bcc-b9dc-223ed52b5ebe)

Then go to the **Agents** page

![image](https://github.com/user-attachments/assets/55869dd3-8334-42dc-bf60-0e89c3cae1e9)

Pick these options:

* 1. Redhat/CentoS
* 2. CentOS 6 or higher (Note, it will work on rocky 8)
* 3. x86_64
* 4. 172.16.200.10
* 5. Linux

![image](https://github.com/user-attachments/assets/d552db31-622d-4fee-82bb-2d4445b5092a)

![image](https://github.com/user-attachments/assets/d5a36378-d2ba-44e9-bea8-c19737723190)

![image](https://github.com/user-attachments/assets/3bc70a82-716f-48c1-9b83-07b7deb57b58)

This will give you the syntax for a command that you can run on Web01 to install the agent

Run the command on your web01 server

![image](https://github.com/user-attachments/assets/3f1ebbf0-3a86-4c63-8ad6-811aa853a1de)

Then use the systemctl commands provided by Wazuh to Start the Wazuh agent on web01

![image](https://github.com/user-attachments/assets/e6634391-d9d2-4c4b-94bc-5869af44babc)

![image](https://github.com/user-attachments/assets/62e6e8e4-b7df-4e14-bc6f-3e2cc0a174b0)

## Deliverable 2.  Provide a wazuh screenshot that shows the registered agent on web01

![image](https://github.com/user-attachments/assets/30cdc643-689d-4a4b-8587-4272666f1fc6)

![image](https://github.com/user-attachments/assets/5ca510da-44fa-40e7-bbd7-ae08176b303a)

## Deliverable 3.  Attempt an ssh login using an invalid user on web01 similar to the screenshot below.  Search web01's wazuh security events until you find the associated event.

![image](https://github.com/user-attachments/assets/fa23cec4-27a9-4878-be07-aff3429a4f12)

## Deliverable 4. Create a wazuh article in your tech journal.  Cover the installation of the server, including agent installation.  Find out where the agent files are located and peruse that directory structure.

See here:

[Wazuh](https://github.com/jacobwilliams100/sec-350/wiki/Wazuh)

## Reflection

I actually really enjoyed this lab. Wazuh was super intuitive to set up, and everything worked perfectly the first try. It reminds me a bit of Velociraptor, which I have used in another class, but with a stronger focus on logging rather than threat detection. The Wazuh developers have done a great job making it easy to set up and deploy.