# HP Networking 1620
## 48, 24, 16 and 8-port 1Gb Ethernet switches

## Hardware overview
* Simple single-PSU switch with 48, 24, 16 or 8 gigabit Ethernet ports
* Port-to-PSU airflow 
* RJ45 serial console port (but no separate Ethernet console port)
* Supports basic L2 network (VLANs, STP, etc.)

## Standard Base Configuration

* Connect to the switch via serial console  (38400 baud, 0/n/1)
* Apply power to switch
* Wait for the console to prompt - press return to login
* Login as default user `admin` (blank password - just press return when prompted)
* To wipe the switch to default settings, run the command:

```
initialize
```
* Allow the switch to reboot, then login again
* Set the password for the admin user:
```
password
```
* Set a default IP address for VLAN1; e.g.
```
ipsetup ip-address 10.111.0.91 255.255.0.0
```
* The rest of the setup needs to be done via the web interface; connect a laptop to one of the switch ports, and browse to it's IP address. Login as the user `admin` and the password you set.
* Set the system name, and set the time:
```
Device -> Basic -> Sysname
Device -> Basic -> Time
```
* Setup VLANs:
```
Network -> VLAN -> Create
Network -> VLAN -> Manage
```
* Enable spanning-tree (off by default), and configure ports to be used for PXE booting to disable STP:
```
Network -> MSTP -> Global -> Enable
Network -> MSTP -> Port setting -> Disable/Enable per port (as needed)
```
* Save settings
```
Select "save" button from top right hand menu bar
```

## Saving switch details
* View the switch serial number from the web GUI:
```
Device -> Device Maintenance -> Electronic label
```

***
## Known issues
* Does not support redundant PSUs
* Switch occasionally crashes when enabling spanning-tree (firmware version 5.20.99, Release 1113)
 