Several systems in your current environment will be removed the day before the assessment, first thing in the morning.  These include:
* rw01
* fw01
* web01

Between now and then you should rehearse, backup any relevant configurations you might need and organize your notes (perhaps build a playbook), and labs that will assist you during the assessment.

* You are on your own for the assessment ... open notes and internet, just no open neighbor.  This is really a test of your notes.
* You will be getting new VM's.
* Don't be late, as you will likely need the full time.

# fw01 configuration Backup

Unforuntately, I had to rebuild from scratch, because my fw01 VM was decommissioned a week before the exam.

## Deliverable 1.  Backup your current fw01 configuration github, provide a screenshot of the raw commands necessary to reconstitute your firewall.  Remember, there may be some adjustments in IP addresses and rules for your internal systems.

### Before Power-On

Set the Interfaces in this order: WAN, DMZ, LAN

![image](https://github.com/user-attachments/assets/4ccbe0a7-abb5-4c87-8468-0437fdbb64a5)

### Interface and System setup:

```
set interface ethernet eth0 address '10.0.17.110/24'
set interface ethernet eth0 description 'WAN'
set interface ethernet eth1 address '172.16.50.2/29'
set interface ethernet eth1 description 'DMZ'
set interface ethernet eth2 address '172.16.150.2/24'
set interface ethernet eth2 description 'LAN'


```