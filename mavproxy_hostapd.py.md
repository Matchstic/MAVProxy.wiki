This module is designed to scan for connected clients on a WiFi network broadcast by the current host. it will then setup (or destroy, as needed) internal connections in MAVProxy to forward MAVLink packets to all connected clients.

It relies on the following scripts in `bin/` to be on the current `$PATH`:

- `connected_devices`
- `ip_addresses`

It is assumed that you have a setup similar to this:

**hostapd**

`/etc/hostapd/hostapd.conf` containing the following:

```
country_code=GB
interface=wlan0
ssid=droneproxy
hw_mode=g
channel=7
macaddr_acl=0
auth_algs=1
ignore_broadcast_ssid=0
wpa=2
wpa_passphrase=droneproxy
wpa_key_mgmt=WPA-PSK
wpa_pairwise=TKIP
rsn_pairwise=CCMP
ctrl_interface=/var/run/hostapd
ctrl_interface_group=0
```

**