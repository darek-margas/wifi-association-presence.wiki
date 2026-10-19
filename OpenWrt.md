Any access point or router running **OpenWrt** with its standard hostapd (`wpad-basic-*`,
`wpad-*`) is read over SSH, from hostapd's own lists on ubus. **Verified** on OpenWrt
25.12.5 end to end in Home Assistant and on 22.03.7, in VMs with simulated radios
([how](https://github.com/darek-margas/wifi-association-presence/blob/main/docs/openwrt-vm-test.md));
reports from physical routers are welcome in the
[OpenWrt discussion](https://github.com/darek-margas/wifi-association-presence/discussions/14), where instant arrivals for OpenWrt will be announced.

| | |
|---|---|
| Clients, SSID, band | ✓ (band from the radio's frequency: 2.4, 5 or 6 GHz) |
| Signal | dBm |
| Name, model, firmware, hardware, uptime, memory | ✓ (no CPU %: OpenWrt reports only load averages; no location setting) |

What you get depends on the release:

| OpenWrt | Clients, band | Signal | SSID name |
|---|---|---|---|
| 21.02 to 25.12 | ✓ | ✓ (dBm) | ✓ |
| 18.06, 19.07 | ✓ | — | — |
| 17.01 | ✓ | — | — |

## Setup

1. SSH is on by default (Dropbear). Set a password for `root` if it has none
   (**System → Administration**), and allow SSH from Home Assistant's address.
2. **Add access point → OpenWrt (SSH, ubus)**: address, port 22, user `root` (or a user
   allowed to run `ubus`) and password.
3. Put the access point in its area. Each OpenWrt device is one access point entry,
   whatever number of radios and SSIDs it has.

## How it reads

One SSH command per poll runs everything and marks each part:

```
ubus call system board
ubus call system info
ubus list 'hostapd.*'
ubus call hostapd.<radio> get_status     # SSID and frequency, for every radio
ubus call hostapd.<radio> get_clients    # the stations, with signal
```

Both namings are found by themselves: `hostapd.wlan0` up to 22.03, `hostapd.phy0-ap0`
from 23.05. hostapd lists a station while it is still authenticating too, so only
**associated and authorized** stations count: a phone still in the WPA handshake isn't
home yet. This is what Home Assistant's own ubus tracker does as well.

A radio whose client list can't be read makes the whole access point unreadable rather
than dropping that radio's clients, so a broken read never looks like everyone leaving.

## Testing

```
pip install -U wifi-ap-associations
wifi-ap-probe --type openwrt_ssh --host <router> --username root
```

It asks for the password and prints the associated clients with band, signal and SSID.
Compare with **Network → Wireless** (Associated Stations) in LuCI.

On a real router? Please report the model, OpenWrt version and whether the clients
match in the [OpenWrt discussion](https://github.com/darek-margas/wifi-association-presence/discussions/14),
where instant arrivals for OpenWrt will be announced too.

## Problems

| Symptom | What to check |
|---|---|
| `ash: ubus: not found` or no hostapd objects | Not a standard OpenWrt image, or hostapd isn't running (Wi-Fi disabled). |
| Clients but no SSID or signal | OpenWrt 19.07 or older (see the table above). |
| Login rejected | `root` has no password, or password login over SSH is disabled (**System → Administration → SSH Access**). |

Routers without SSH access: reading the same through LuCI's HTTP interface is on the
[roadmap](https://github.com/darek-margas/wifi-association-presence#roadmap).
