# Making full use of the filesystem
The root filesystem is sized at 512MB in manufacturing, to minimise production time. 

The image contains both `parted` and the ext fs tools, so the root fs can be expanded. Also, any custom partition scheme can be implemented (e.g. a separate data partition?)

## Expanding the root filesystem

```
# parted /dev/mmcblk0 -- resizepart 2 100%
Information: You may need to update /etc/fstab.

# resize2fs /dev/mmcblk0p2
resize2fs 1.45.6 (20-Mar-2020)
Filesystem at /dev/mmcblk0p2 is mounted on /; on-line resizing r[ 1277.631446] EXT4-fs (mmcblk0p2): resizing filesystem from 131072 to 1938304 blocks
equired
old_desc_blocks = 1, new_desc_blocks = 1
[ 1279.546832] EXT4-fs (mmcblk0p2): resized filesystem to 1938304
The filesystem on /dev/mmcblk0p2 is now 1938304 (4k) blocks long.

# df -h
Filesystem                Size      Used Available Use% Mounted on
/dev/root                 7.3G    319.6M      6.6G   4% /
devtmpfs                 48.8M         0     48.8M   0% /dev
tmpfs                    57.3M         0     57.3M   0% /dev/shm
tmpfs                    57.3M     36.0K     57.3M   0% /tmp
tmpfs                    57.3M     28.0K     57.3M   0% /run

```

# Data over USB

When connected to a host over USB, the board behaves as a USB device, and exposes USB CDC/ACM endpoints (i.e. a virtual serial port).
This means that any modern OS will see it as a serial port, without the need for special drivers.

An application running on the device can access the serial port by operating on `/dev/ttyGS0`

# Wifi config

## STA mode

### Setting credentials 
```
# wpa_passphrase "TestSSID" "TestPassword" > /etc/wpa_supplicant.conf
# cat /etc/wpa_supplicant.conf
network={
        ssid="TestSSID"
        #psk="TestPassword"
        psk=91dca48bbad1d0d9d205e24d61a6169a3cac3f248e1361c176a11eed8c2fbde0
}
```

### Starting WPA supplicant
```
# wpa_supplicant -B -D nl80211 -i wlan0 -c /etc/wpa_supplicant.conf
Successfully initialized wpa_supplicant
rfkill: Cannot open RFKILL control device
rfkill: Cannot get wiphy information
```

### Assigning network parameters via DHCP
```
# dhcpcd -iwlan0
sending commands to dhcpcd process
# ifconfig
eth0      Link encap:Ethernet  HWaddr AA:90:6E:64:27:CD
          UP BROADCAST MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)
          Interrupt:46

lo        Link encap:Local Loopback
          inet addr:127.0.0.1  Mask:255.0.0.0
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)

wlan0     Link encap:Ethernet  HWaddr 18:93:7F:03:A5:E3
          inet addr:192.168.1.91  Bcast:192.168.1.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:18 errors:0 dropped:0 overruns:0 frame:0
          TX packets:25 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:2686 (2.6 KiB)  TX bytes:3778 (3.6 KiB)
```

# Battery

## Battery voltage
The battery voltage can be read with the `battery.sh` utility, which outputs the battery voltage in mV.

```
# battery.sh
3630
```

## Charging state
When the battery is charging, the CHG LED will automatically turn on. To access the same information from the device, the `charging.sh` utility can be used.
It will output 0 for "discharging" and 1 for "charging". It will also return 0 on "discharging", so that the exit code can be used to have the same information instead of parsing the output.

```
# charging.sh
0

# charging.sh || echo "not charging"
0
not charging
```


# Button
The USER button will generate an event in the Linux input event framework. 

The input device is `/dev/input/event0`

The keycode generated is `KEY_ENTER`

```
# evtest /dev/input/event0
Input driver version is 1.0.1
Input device ID: bus 0x19 vendor 0x1 product 0x1 version 0x100
Input device name: "1c22800.lradc"
Supported events:
  Event type 0 (EV_SYN)
  Event type 1 (EV_KEY)
    Event code 28 (KEY_ENTER)
Properties:
Testing ... (interrupt to exit)
Event: time 1841.652973, type 1 (EV_KEY), code 28 (KEY_ENTER), value 1
Event: time 1841.652973, -------------- SYN_REPORT ------------
Event: time 1842.476957, type 1 (EV_KEY), code 28 (KEY_ENTER), value 0
Event: time 1842.476957, -------------- SYN_REPORT ------------
```

# User LED

The User LED is exposed via the standard Linux `sysfs` interface.

The LED name is `beechat:main:usr`, so it can be turned on/off by writing 1/0 to `/sys/class/leds/beechat:main:usr/brightness`

For example:

```
# echo "1" > /sys/class/leds/beechat\:main\:usr/brightness
```