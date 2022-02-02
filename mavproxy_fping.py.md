This module is designed to scan for neighbouring devices on the current network. It will then setup (or destroy, as needed) internal connections in MAVProxy to forward MAVLink packets to those devices.

When in use, being on the same network is sufficient to start receiving UDP data on port 14550. 

This is especially useful when using a Raspberry Pi as a companion computer, to subsequently forward MAVLink packets to a ground station.

Whilst untested, this should also work when running a wireless hotspot on the host system.

## Setup

This module is not loaded automatically. You should pass it as an argument to `mavproxy.py` like this:

```
/usr/local/bin/mavproxy.py --master=/dev/ttyACM0 --baudrate 115200  --daemon --load-module fping
```

## Required packages

All you need to install on your system is `fping`, via:

```
sudo apt install fping
```