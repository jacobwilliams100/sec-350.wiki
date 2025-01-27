Time is not recorded consistently across all of our systems.  You will note very quickly that none of your systems record the timezone within the syslog entry.  Without this data it is very hard to develop a cohesive timeline for events that span multiple log sources and multiple time zones.  We are going to fix this.

# RW01

![{62F82B7B-A01B-421A-A397-B3113B80E715}](https://github.com/user-attachments/assets/9c20adeb-f43a-4a83-a79b-96d0ec98477e)

We must modify the ```rsyslog.conf``` file with ```sudo nano /etc/rsyslog.conf```

And comment out this line (add a #)

![image](https://github.com/user-attachments/assets/198155e2-e9ab-4537-84ee-59c585fb1537)

Then save and quit.

Restart rsyslog with ```sudo systemctl restart rsyslog```

And record a new test with ```logger -t test whattimeisit2```

## Deliverable 1.  Provide a screenshot similar to the one below that shows increased fidelity as well as timezone/offset information on rw01.

![image](https://github.com/user-attachments/assets/2d5f6678-e012-4e97-8fe1-9352e53366c8)

VyOS's syslog options are rather crude but it does indeed log the local timezone which by default is UTC, let's consider vyos taken care of.  Later in the semester we may consider some hackery on vyos to get it to log just the way we want to.  We are still missing the year, but that can be handled on the remote syslog or siem server.

# Apply change to web01 and log01

On web01 (CENTOS), the process is identical except:
* the log file is at /var/log/messages instead of /var/log/messages
* You need to use vi instead of nano to modify the file

![{C38004F6-3665-4709-9AEF-2AEC7E0B5D1D}](https://github.com/user-attachments/assets/392df5fd-1a4e-4eab-b370-dd671b90c668)

![image](https://github.com/user-attachments/assets/da9b4c6e-e38f-480c-b87f-490b151ff888)

## Deliverable 2.  Provide a screenshot similar to the one below that shows increased fidelity as well as timezone/offset information for web01.  The rsyslog.conf line to comment might look slightly different than rw01.

![{6FC2F8F5-68C3-4904-A83C-6A02764F8BE7}](https://github.com/user-attachments/assets/d2b69a28-9fd1-4620-bc8f-07d1000aa582)

On log01, the process is identical to web01 since they are both CENTOS.

## Deliverable 3.  Provide a screenshot similar to the one below that shows increased fidelity as well as timezone/offset information for log01.

![{3CD5EFAD-DDE2-4B7A-91FB-69A3411FDFAA}](https://github.com/user-attachments/assets/aadc65f1-cfde-4327-a96e-8e3717216935)

## Deliverable 4.  Create a Tech Journal page on time settings for various operating system logs, you can start with ubuntu and rocky linux.  How do you enhance the logs so that time stamp information is captured? Provide a link.

[Time Settings for Operating System Logs](https://github.com/jacobwilliams100/sec-350/wiki/Time-Settings-for-Operating-System-Logs)