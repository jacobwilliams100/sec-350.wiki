# Server Installation

It is as simple as:

```curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i```

The important part: Make 100% sure you remember the password displayed at the end of the install process:

![410771884-64cf63b3-46ba-42f3-9215-0b47f0532732](https://github.com/user-attachments/assets/2b863576-938c-4d12-9266-4c569b7db257)

You should now be able to reach the web interface from a web browser:

![410774037-7b881caf-88d1-4b9b-9acb-011e4355f4b9](https://github.com/user-attachments/assets/048c80bc-08ba-4f5a-9dc8-b6e6bdc1824d)

Then log in with the credentials provided in the post-install message.

# Agent Installation:

Go to **Management->Agents**

![410779966-55869dd3-8334-42dc-bf60-0e89c3cae1e9](https://github.com/user-attachments/assets/f9f1fdc7-282e-4686-aed0-9577cb180881)

And pick the appropriate options for the Agent's device

![410780615-d552db31-622d-4fee-82bb-2d4445b5092a](https://github.com/user-attachments/assets/16767216-b0ab-4d6f-b7b8-6951a25fe18a)

![410780765-d5a36378-d2ba-44e9-bea8-c19737723190](https://github.com/user-attachments/assets/5a1c1c4f-1ca8-429a-8b51-5ccb43bb2d14)

It will then give you the command to run on the Agent device:

![410780939-3bc70a82-716f-48c1-9b83-07b7deb57b58](https://github.com/user-attachments/assets/d056eb8b-86bd-4dc6-b625-0b866cdc18bb)

![410781876-3f1ebbf0-3a86-4c63-8ad6-811aa853a1de](https://github.com/user-attachments/assets/c438520b-e74e-41e6-a8c9-a4034ad2363e)

And a couple commands to start the service properly:

![410782303-e6634391-d9d2-4c4b-94bc-5869af44babc](https://github.com/user-attachments/assets/740e8b4f-e494-4728-a771-2ca12d759373)

![410782587-62e6e8e4-b7df-4e14-bc6f-3e2cc0a174b0](https://github.com/user-attachments/assets/0636d41a-1e4f-42c5-990e-ebae7150bb01)

If it worked properly, you should be able to see it in the **Agents** screen from the homepage

![410782949-30cdc643-689d-4a4b-8587-4272666f1fc6](https://github.com/user-attachments/assets/215531c1-6ed9-4a2e-a404-0d990578442f)

# Wazuh Agent

Wazuh is a fork of OSSEC, so the root directory for the Wazzuh agent is ```/var/ossec```

![image](https://github.com/user-attachments/assets/21642693-d2a4-4898-b5dd-e913cbeb525c)

We can view its configuration at ```/var/ossec/etc/ossec.conf```

![image](https://github.com/user-attachments/assets/0445b896-b5bc-4ed8-97ff-e6f50d083527)

And we can view the logs manually at ```/var/ossec/logs/ossec.log```

![image](https://github.com/user-attachments/assets/3d0be820-2f5c-4e16-b630-bf3011249902)

