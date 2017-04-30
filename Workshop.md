# **Part 1**
Raspberry Pi 3 Setup

1. Use a class 10 SD Card (This is important).
2. Download the latest Raspbian Jessie Lite SD Card Image.
3. Write the image to your SD Card (Win32 Disk Imager)
4. Place the SD Card into the SD slot in the Raspberry Pi, connect a keyboard, Ethernet Cable, HDMI Monitor and plug the micro USB connector to the power.

_Default username and password are pi and raspberry_

**Run**

`sudo raspi-config`

Interfacing Options-> P2 SSH-> Would you like to enable SSH?-> YES

`ifconfig`

_Write down this IP address to connect from the computer later._

`sudo raspi-config`

* Expand file system. _Advance Options-> A1 Expand file system-> OK_
* Change password. 
* Change the timezone. 
* Finish and reboot.

`sudo apt-get update`

`sudo apt-get upgrade`

# **Part 2**
Setup Raspberry as an access point to create a isolated network

`sudo apt-get install hostapd isc-dhcp-server`

`sudo apt-get install iptables-persistent` _You'll get two 'config' screens, say Yes to both_

`sudo nano /etc/dhcp/dhcpd.conf`

**Find the lines that say**

```
option domain-name "example.org";

option domain-name-servers ns1.example.org, ns2.example.org;
```

**And add a **#** to the beginning of each line, so that they say**

```
#option domain-name "example.org";

#option domain-name-servers ns1.example.org, ns2.example.org;
```
