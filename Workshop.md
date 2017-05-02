Before you start with this tutorial you will need the following programs installed in your computer:

* **[WIN32 Disk Imager](https://sourceforge.net/projects/win32diskimager/)** _To burn the image file in the SD Card_

* **WinSCP** _To upload pictures to the Raspberry Pi over the network_

* **PuTTY** _To connect trough SSH to the Raspberry Pi_

* **7ZIP** To unzip system images

This last three programs you can find [here](https://ninite.com)

* **SD Formatter** _Format SD Card._ It can be download from [here](https://www.sdcard.org/downloads/formatter_4/eula_windows/index.html)

# **Part 1: Raspberry Pi 3 Initial Setup**

1. Use a class 10 SD Card (This is important).
_If you are using an old SD Card, format it with SDFormatter Tool._
2. Download the latest Raspbian Jessie Lite SD Card Image you can download it from [here](https://www.raspberrypi.org/downloads/raspbian/)
3. Write the image to your SD Card (Win32 Disk Imager)
4. Place the SD Card into the SD slot in the Raspberry Pi, connect a keyboard, Ethernet Cable, HDMI Monitor and plug the micro USB connector to the power.

_Default username and password are pi and raspberry_

Run

`sudo raspi-config`

* Interfacing Options-> P2 SSH-> Would you like to enable SSH?-> YES
* Finish. _Finish-> OK_

`ifconfig`

_Now that we know the IP address of the device, we can connect from the computer._

Open PuTTY and enter the IP address in the Host Name (or IP address) field.

_Accept the Warning Alert clickling "YES"._

`sudo raspi-config`

* Change user password. _OK-> Enter new UNIX password-> Repeat password-> OK_
* Change the timezone. _Localisation Options-> Change Timezone->Europe-> Stockholm_
* Expand file system. _Advance Options-> A1 Expand file system-> OK_
* Finish and reboot. _Finish-> OK_

`sudo apt-get update`

`sudo apt-get upgrade`

_Write **Y** to accept the installation._

`sudo reboot`

# **Part 2: Setting up the wireless adapter as an access point**

Run

`sudo apt-get install hostapd isc-dhcp-server`

_Write **Y** and press **return** to accept the installation._

`sudo nano /etc/dhcp/dhcpd.conf`

Find the lines that say
```
option domain-name "example.org";
option domain-name-servers ns1.example.org, ns2.example.org;
```
And add a **#** to the beginning of each line, so that they say
```
#option domain-name "example.org";
#option domain-name-servers ns1.example.org, ns2.example.org;
```
Find the lines that say
```
# If this DHCP server is the official DHCP server for the local
# network, the authoritative directive should be uncommented.
#authoritative;
```
And remove the **#** so it says
```
# If this DHCP server is the official DHCP server for the local
# network, the authoritative directive should be uncommented.
authoritative;
```
Then scroll down to the bottom and add the following lines
```
subnet 192.168.42.0 netmask 255.255.255.0 {
	range 192.168.42.10 192.168.42.50;
	option broadcast-address 192.168.42.255;
	option routers 192.168.42.1;
	default-lease-time 600;
	max-lease-time 7200;
	option domain-name "local";
	option domain-name-servers 8.8.8.8, 8.8.4.4;
}
```

Save the file by typing in **Control-X** then **Y** then **return**

Run

`sudo nano /etc/default/isc-dhcp-server`

Scroll down to **INTERFACES=""** and update it to say **INTERFACES="wlan0"**

Save the file by typing in **Control-X** then **Y** then **return**

## Set up the adapter to have a static IP address

Run

`sudo nano /etc/network/interfaces`

Mark with a **#** all the lines related with the old **wlan0** configuration

Add the following lines after **allow-hotplug wlan0**

```
iface wlan0 inet static
  address 192.168.42.1
  netmask 255.255.255.0
```

Save the file by typing in **Control-X** then **Y** then **return**

Assign a static IP address to the wifi adapter by running 

`sudo ifconfig wlan0 192.168.42.1`

## Creating a Network

Create a new file by running 

`sudo nano /etc/hostapd/hostapd.conf`

Paste the following inside the file

```
interface=wlan0
driver=nl80211
ssid=Intergate_AP
hw_mode=g
channel=1
macaddr_acl=0
auth_algs=1
ignore_broadcast_ssid=0
wpa=2
wpa_passphrase=raspberry
wpa_key_mgmt=WPA-PSK
wpa_pairwise=TKIP
rsn_pairwise=CCMP
```

Change the text after **ssid=** and **wpa_passphrase=** for the **SSID** and **Password** of your choice

Save the file by typing in **Control-X** then **Y** then **return**

_Make sure each line has no extra spaces or tabs at the end or beginning_

Run

`sudo nano /etc/default/hostapd`

Find the line 
```
#DAEMON_CONF=""
```
And edit it so it say
```
DAEMON_CONF="/etc/hostapd/hostapd.conf"
```
Save the file by typing in **Control-X** then **Y** then **return**

Run

## Configure Network Address Translation

Run

`sudo nano /etc/sysctl.conf`

Add the following at the end of the file:

```
net.ipv4.ip_forward=1
```

Save the file by typing in **Control-X** then **Y** then **return**

Run

`sudo sh -c "echo 1 > /proc/sys/net/ipv4/ip_forward"`

Run

`sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE`

`sudo iptables -A FORWARD -i eth0 -o wlan0 -m state --state RELATED,ESTABLISHED -j ACCEPT`

`sudo iptables -A FORWARD -i wlan0 -o eth0 -j ACCEPT`

Run

`sudo sh -c "iptables-save > /etc/iptables.ipv4.nat"`

Go back to the interfaces

Run

`sudo nano /etc/network/interfaces`

And paste the following at the end of the file

`up iptables-restore < /etc/iptables.ipv4.nat`

Now we are going to start the service

`sudo service hostapd start `

`sudo service isc-dhcp-server start`

If there are no error, we set it up to start automatically every time the Pi boots up. To do so, run

`sudo update-rc.d hostapd enable `

`sudo update-rc.d isc-dhcp-server enable`

Reboot

`sudo reboot`

## Connecting to the access point from Windows/Mac

Now, let´s connect to the access point using Windows interface. If you can surf the web, everything is working as it should.

# **Part 3: Installing Domoticz Server**

This is the most difficult part of the ecuation

Run

`sudo curl -L install.domoticz.com | sudo bash `

**Follow the wizard**
* Port number: 8080 (by default)
* HTTPS port number: 443 (by default)
* Installation folder: /home/pi/domoticz

Installation complete!-> OK

**Now you can access the server entering 192.168.0.41:8080 or 192.168.0.41:443**

Version 3.5877 has a compatibility problem with the firmware on the Raspberry Pi 3 so we need to do a downgrade. In order to do so, we need first to install the tool rpi-update

`sudo apt-get install rpi-update`

Then we proceed with the downgrade

`sudo rpi-update 52241088c1da59a359110d39c1875cda56496764`

`sudo reboot now`
 
## Setting up GPIO ports on the Raspberry PI

First we need to install the GPIO driver wich is based on the wiringPi library by Gordon Henderson. Install it like so:

`git clone git://git.drogon.net/wiringPi`

`cd ~/wiringPi`

`git pull origin`

`cd ~/wiringPi`

`sudo ./build`

And test the installation with

`gpio readall`

Take a look at the diagram [here](https://www.element14.com/community/servlet/JiveServlet/previewBody/73950-102-10-339300/pi3_gpio.png) and select the pins you want to use as outputs. For this purpose we can only use the pin GPIO17, GPIO18, GPIO27, GPIO22.

## Connect the relay board to the Raspberry PI GPIO Ports

First, shutdown the system

`sudo shutdown -a`

Wait a few seconds until the green ligh stops blinking

Disconnect from the power

Connect like this:
```
VCC -> 5V
GND -> GROUND
IN1 -> GPIO17
IN2 -> GPIO18
IN3 -> GPIO27
IN4 -> GPIO22
COM -> JUMPER
GND -> JUMPER
```

After everything is connected, power on the Raspberry Pi, login and run:

`sudo nano /etc/init.d/domoticz.sh`

Add the following to the buttom of the file (right under the ":")

```
#Run export GPIO Raspberry

/usr/local/bin/gpio export 17 out
/usr/local/bin/gpio export 18 out
/usr/local/bin/gpio export 27 out
/usr/local/bin/gpio export 22 out
```
Save the file by typing in **Control-X** then **Y** then **return**

Restart

`sudo shutdown -r now`

## Adding the Relay Board to Domoticz

You need first to declare the GPIO port in Domoticz. To do so, go to the "Hardware" tab, type in a name like "GPIO Port" and select "Raspberry's GPIO Port" as type, then click add.
Next, go to the "Switches" tab, and for each GPIO pin, click "Manual Light/Switch" and proceed as follows:

For outputs
Select the GPIO port hardware you just configured, give it a name, select the "On/Off" switch type and a "GPIO" type. You can now select the pin in the list. Obviously, the ones you configured above should not start with the "! NON EXPORTED" mention. You can test the output if you like (the "Test" button will just set the output to HI), and then click "Add Device".
