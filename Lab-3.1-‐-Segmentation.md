In this lab, we are going to segment our network by adding a new firewall and a new network (MGMT). We will retire our log01 server and replace it with a new server on the MGMT network.

![{5DA8000D-0B9D-4D4A-8E1A-F5BE712D20D3}](https://github.com/user-attachments/assets/3d877053-0ac5-41b3-8fb1-05c97a738f65)

# Step 1: Configure WKS01

This system will be a Windows 10 VM that represents a typical client in our internal LAN (SEC-350-LAN).  You should have set the LAN interface on FW1 last week.

Create a named user and add them to the local administrators group.  Change the hostname to wks01-yourname.  Reboot as necessary.

Go to **Settings->Add someone else to this PC**

![{918B3B57-B8F8-4106-A22A-DC0D0C0B0739}](https://github.com/user-attachments/assets/e1263d17-d49c-4192-9bc6-d5dad630f531)

![image](https://github.com/user-attachments/assets/1e94f9d1-0fbc-44c0-8a68-5828e48f8a28)
