# General setup

General setup that needs to be done for all Raspberry Pi's

## Installing Raspbian OS on the SD card

The first decision that needs to be made is whether to install Raspbian Stretch or Raspbian Stretch Lite.

|                                   | Stretch | Stretch Lite |
|-----------------------------------|---------|--------------|
| **GUI**                           | Yes     | No           |
| **Size** (GB)                     | ~4      | ~2           |
| **CPU Useage** (% of single core) | ~10-15  | ~5           |

*Note*: GUI startup at launch may be disabled on Stretch.

Please follow this [install guide](https://www.raspberrypi.org/documentation/installation/installing-images/README.md) to install the most recent version of Raspbian Stretch on the SD card (you will need a laptop with an SD card reader for this). Etcher, the recommended way of installation, works well on Linux and Windows.

## Activating SSH and automatically connecting to Wi-Fi

In order to have access to to the raspberry Pi's other than by hooking up a monitor, you must configure SSH and Wi-Fi (if the raspberry Pi will not be on an Ethernet connection).

To set up ssh, place an empty file called `ssh` in the root of the boot (not the rootfs or filesystem) partition of the SD card, which on linux can be done via `touch ssh` or the use of a text editor to create the file. The `ssh` file should not have any extension.

To connect to Wi-Fi, create a file named `wpa_supplicant.conf` in the root of the `boot` partition in the following format for simple Wi-Fi (non-enterprise) networks:

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=US

network={
     ssid="ENTER SSID HERE"
     psk="PASSWORD HERE"
     key_mgmt=WPA-PSK
}
```

if you would like to connect to a WPA Enterprise networks such as utexas, the format is as follows:

```
network={
	ssid="utexas"
	key_mgmt=WPA-EAP
	eap=PEAP
	identity="uteid here"
	password="password here"
#       or for an NTLM hashed password instead
#       password=hash:HASH_HERE
	ca_cert="/location/of/certificate.cer"
	phase2="auth=MSCHAPV2"
}
```

with the `ca_cert` being set to the location of the certificate for utexas or other network you are using, which may be downloaded at the bottom of [this](https://management.pna.utexas.edu/howto/other.html) page. You should place the certificate in an easy to find place, such as `/etc/wpa_supplicant/certs`. 