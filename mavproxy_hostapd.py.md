This module is designed to scan for connected clients on a WiFi network broadcast by the current host. It will then setup (or destroy, as needed) internal connections in MAVProxy to forward MAVLink packets to all connected clients.

It relies on the following scripts in `bin/` to be on the current `$PATH`:

- `connected_devices`
- `ip_addresses`

It is assumed that you have a setup similar to this:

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
# A sample configuration for dhcpcd.
# See dhcpcd.conf(5) for details.

# Allow users of this group to interact with dhcpcd via the control socket.
#controlgroup wheel

# Inform the DHCP server of our hostname for DDNS.
hostname

# Use the hardware address of the interface for the Client ID.
clientid
# or
# Use the same DUID + IAID as set in DHCPv6 for DHCPv4 ClientID as per RFC4361.
# Some non-RFC compliant DHCP servers do not reply with this set.
# In this case, comment out duid and enable clientid above.
#duid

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

# Most distributions have NTP support.
#option ntp_servers

# A ServerID is required by RFC2131.
require dhcp_server_identifier

# Generate SLAAC address using the Hardware Address of the interface
#slaac hwaddr
# OR generate Stable Private IPv6 Addresses based from the DUID
slaac private

timeout 5

# Example static IP configuration:
#interface eth0
#static ip_address=192.168.0.10/24
#static ip6_address=fd51:42f8:caae:d92e::ff/64
#static routers=192.168.0.1
#static domain_name_servers=192.168.0.1 8.8.8.8 fd51:42f8:caae:d92e::1

# It is possible to fall back to a static IP if DHCP fails:
# define static profile
#profile static_eth0
#static ip_address=192.168.1.23/24
#static routers=192.168.1.1
#static domain_name_servers=192.168.1.1

# fallback to static profile on eth0
#interface eth0
#fallback static_eth0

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