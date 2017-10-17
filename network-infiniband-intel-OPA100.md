# Intel Omnipath 100Gb switches
## aka Dell / HPE / Supermicro / OPA 1048 switch

## Hardware overview
* 100Gb Omnipath network switch
* 24 and 48-port versions with optional hot-swap PSUs, front and rear venting (fans are reversible)
* Optional management card allows subnet manager and remote monitoring
* All switches have both a serial port and an Ethernet port; Ethernet port only works if switch is managed
* Switches can be Intel or vendor branded (e.g. Dell, HPE, Supermicro, Fujitsu)

## Standard Base Configuration profile: 'Cluster Basic'

### Unmanaged switches
* No configuration required (or possible)

### Managed switches
* Apply power to switch
* Connect to the switch via serial console  (115200 baud, 8/n/1)
* If the switch has already been configured with an IP address, use telnet to connect (username *admin*, password *adminpass*)
* If serial is not available, the switch ships with a default IP address of 192.168.100.9 netmask 255.255.252.0
* If the backspace key isn't working, switch to the alternative key using the command:
```
swapBsDel
```
* To set an IP address, use the command:
```
setChassisIpAddr -h <ipaddress> -m <netMask>
setDefaultRoute -h <ipaddress>

```
* Set the system name:
```
setSystemName
```
* Set the IB node description; e.g.
```
setnodedesc ibedge05
```
* Set the username and password (default old password: adminpass)
```
passwd 
```
* Power down the switch, then power it back up after 60 seconds and check the settings have applied.
* Record details on customer asset sheet
  - Asset Tag / Serial Number
  - Firmware revision
  - Name
  - IP Details of management interface
  - Username/password
  - Any settings applied that are not part of the standard configuration above

***

## Firmware update
* Switches usually ship on latest firmware. 
* Download newer firmware from http://www.intel.com/support

### Switches with management module installed
* Upgrading the firmware is simple to do via web-based GUI
* Upgrade requires the switch to be configured with an IP address
* Ensure all switches in the fabric are running the same firmware

### Switches without management module
* Firmware is basic, and only really handles electrical negotiation with cables and other switches. If you're hoping that a firmware upgrade will fix your MPI problem, look elsewhere
* New firmware files can be downloaded from Intel support page http://www.intel.com/support
* Use OPA firmware tools to remotely upgrade unmanaged switch firmware

***
## Hardware support
* Support is provided via the OEM partner; i.e. if your switch says "Dell" on the front, then call Dell for support
* Use the switch serial number to get support

***
## Known issues
* If a fixed PSU fails, the switch must be physically replaced
* Omnipath fabric is not compatible with Mellanox Infiniband (or previous generations of Intel Infiniband)
* Not all switch ports support all cable types/lengths; check vendor documentation for your particular switch model
* Earlier firmware revisions do not seem to set the admin password properly, and let you login using the original manufacturer password at least while the switch is booting. Recommend keeping the Ethernet interface on a (very) private VLAN to mitigate this.
* Prompt display setting is not saved across reboots