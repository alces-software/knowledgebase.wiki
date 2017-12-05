# Dell EqualLogic PS6200 Series

## Hardware Overview
 * 2U (XS), or 4U (E) configurations available
 * SAS HBA card with customised Dell firmware
 * Internal cards have two 4x 6Gb SAS ports (24Gb per physical socket)
 * External cards have two 4x 6Gb SAS ports (aka. miniSAS-26 or SFF8088 connectors) ![SFF8088](http://www.cs-electronics.com/images-large/SFF-8088-L-new.jpg)
 * LSI SAS 2008 chipset; standard LSI drivers and management tools can be used
    * H200 (internal) card usually ships with LSI-IR (integrated RAID) firmware, supporting RAID 0/1/10
    * HBA (external) card usually ships with LSI-IT (initiator/target) firmware, which doesn't support RAID
    * Both firmware revisions support booting via INT19 BIOS hook (i.e. legacy BIOS boot, not UEFI compatible)
    * Dell cards will accept Dell or standard LSI firmware (which will invalidate warranty)


![draft](http://upload.wikimedia.org/wikipedia/commons/f/ff/DRAFT_ICON.png)
## Initial Setup

1. Power machine and connect via serial cable to active storage controller.
2. Login with group username and password (grpadmin/grpadmin is the default).
3. Answer "Yes" to configuration wizard prompt.
4. Answer "Yes" to second configuration wizard prompt.
5. Set name of machine.
6. Set network interface (eth0 is the default).
7. Set IP of machine.
8. Set Netmask for IP.
9. Set the default gateway.
10. Set machine password.
11. Set group name of storage.
12. Set IP address of storage group.
13. Set password for group if prompted or enter password if joining an existing group.


## RAID configuration

1. Login to Group Manager by entering the group IP address into your browser. Username is "grpadmin" and the password is the set group password.
2. Expand "Members" group in left panel and select the storage device.
3. Click "Yes" to the popup asking if you want to configure storage RAID.
4. Set name of storage device.
5. Click through dialogues keeping the default settings and finish.


## Setting management network

1. Having logged into the Group Manager and selected the member from the members list, open the "Network" tab.
2. Right click on "eth2" (or management interface if different) and select "Modify IP settings".
3. Set the management IP of the storage array.
4. Set the Subnet mask of the management IP.
5. Enable interface.
6. Restrict to management access.
6. Click "OK".


## Pool configuration

1. Having logged into the Group Manager, click on the "Volumes" button towards the lower left corner of the screen.
2. Expand "Volumes" on the left panel and create a new volume.
3. Set the name of the volume.
4. Select the storage pool for the volume.
5. Click "Next".
6. Set the volume size and click "Next"
7. Select "Define one or more access points".
8. Add a vmhost with vmhost hostname and vmhost IP.
9. Click "Next".
10. Keep clicking next until finish.


***
### Upgrading firmware

 * For instructions on how to update the firmware, see the document Updating Firmware for Dell EqualLogic PS Series Storage Arrays and FS Series Appliances, available at the Dell EqualLogic customer support site (requires support login): https://eqlsupport.dell.com/support/download_file.aspx?id=2930
 * For guided update management of Dell Storage products the Dell Storage Update Manager simplifies the update process. More information is available at the Dell EqualLogic customer support site (requires support login): https://eqlsupport.dell.com/support/download.aspx?id=6442455985


***
## Known issues
 * Restarting system whilst performing initial configuration will break system and cause continuous failure requiring a call to DELL tech support. This is corrected in recent BIOS versions.