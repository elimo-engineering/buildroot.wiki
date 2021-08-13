# Expanding the filesystem
The root filesystem is sized at 512MB in manufacturing, to minimise production time. 

The image contains both `parted` and the ext fs tools, so a new separate data partition can be created and formatted, or the root fs can be expanded.

# Data over USB

When connected to a host over USB, the device behave as a peripheral, and exposes an ACM/CDC usb device. This means that any modern OS will see it as a serial port.
An application running on the device can access the serial port by operating on `/dev/ttyGS0`

# Wifi config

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
The USER button will generate an event in the Linux input event framework. The input device is `/dev/input/event0`, and the keycode generated is `KEY_ENTER`

# User LED