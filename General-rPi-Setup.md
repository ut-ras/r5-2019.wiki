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