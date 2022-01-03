This module is designed to scan for connected clients on a WiFi network broadcast by the current host. It will then setup (or destroy, as needed) internal connections in MAVProxy to forward MAVLink packets to all connected clients.

When in use, connecting to the the host's wireless network is sufficient to start receiving UDP data on port 14550. 

This is especially useful when using a Raspberry Pi as a companion computer, to subsequently forward MAVLink packets to a ground station.

It relies on the following scripts in `bin/` to be on the current `$PATH`:

- `connected_devices`
- `ip_addresses`

## Setup

This module is not loaded automatically. You should pass it as an argument to `mavproxy.py` like this:

```
/usr/local/bin/mavproxy.py --master=/dev/ttyACM0 --baudrate 115200  --daemon --load-module hostapd
```

## Wireless hotspot

The underlying system should have `hostapd` and friends setup to provide a WiFi access point (on the `wlan0` interface for this example), as well as DHCP for assigning IP addresses. It does not need to provide connection to the wider Internet.

It is assumed that you have a setup similar to this:

**Packages**

```
sudo apt install hostapd dnsmasq netfilter-persistent iptables-persistent
```

**hostapd**

`/etc/hostapd/hostapd.conf` containing the following:

```
country_code=GB
interface=wlan0
ssid=mavproxy
hw_mode=g
channel=7
macaddr_acl=0
auth_algs=1
ignore_broadcast_ssid=0
wpa=2
wpa_passphrase=mavproxy
wpa_key_mgmt=WPA-PSK
wpa_pairwise=TKIP
rsn_pairwise=CCMP
ctrl_interface=/var/run/hostapd
ctrl_interface_group=0
```

Make sure to run:

```
sudo systemctl unmask hostapd
sudo systemctl enable hostapd
```

**Wireless Power Management**

`/etc/rc.local` containing:

```
...

# Disable wireless power management
iw wlan0 set power_save off

exit 0
```

**dhcpcd**

`/etc/dhcpcd.conf` containing:

```
# Inform the DHCP server of our hostname for DDNS.
hostname

# Use the hardware address of the interface for the Client ID.
clientid

# Persist interface configuration when dhcpcd exits.
persistent

# Rapid commit support.
# Safe to enable by default because it requires the equivalent option set
# on the server to actually work.
option rapid_commit

# A list of options to request from the DHCP server.
option domain_name_servers, domain_name, domain_search, host_name
option classless_static_routes
# Respect the network MTU. This is applied to DHCP routes.
option interface_mtu

# A ServerID is required by RFC2131.
require dhcp_server_identifier

# Generate Stable Private IPv6 Addresses based from the DUID
slaac private

timeout 5

interface wlan0
static ip_address=192.168.10.1/24
nohook wpa_supplicant
```

**dnsmasq**

`/etc/dnsmasq.conf` containing:

```
interface=wlan0
dhcp-range=192.168.10.3,192.168.10.20,255.255.255.0,24h
domain=wlan
address=/gw.wlan/192.168.10.1
```