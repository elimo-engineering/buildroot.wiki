# Expanding the filesystem
The root filesystem is sized at 512MB in manufacturing, to minimise production time. 

The image contains both `parted` and the ext fs tools, so a new separate data partition can be created and formatted, or the root fs can be expanded.

# Data over USB

When connected to a host over USB, the device behave as a peripheral, and exposes an ACM/CDC usb device. This means that any modern OS will see it as a serial port.
An application running on the device can access the serial port by operating on `/dev/ttyGS0`

# Wifi config

# Battery

# Button
# User LED