Any access point or router running **OpenWrt** with its standard hostapd (`wpad-basic-*`,
`wpad-*`) is read over SSH, from hostapd's own lists on ubus. **Verified** on OpenWrt
25.12.5 end to end in Home Assistant and on 22.03.7, in VMs with simulated radios
([how](https://github.com/darek-margas/wifi-association-presence/blob/main/docs/openwrt-vm-test.md));
reports from physical routers are welcome in the
[OpenWrt discussion](https://github.com/darek-margas/wifi-association-presence/discussions/14).

| | |
|---|---|
| Clients, SSID, band | ✓ (band from the radio's frequency: 2.4, 5 or 6 GHz) |
| Signal | dBm |
| Name, model, firmware, hardware, uptime, memory | ✓ (no CPU %: OpenWrt reports only load averages; no location setting) |
| Instant arrivals | ✓ (hostapd's events over the same SSH login) |
| [Fast departure](Troubleshooting#fast-departure) | ✓ (it reports clients leaving) |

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

## Instant arrivals

Since 0.11.0 the integration keeps hostapd's event feed open on each OpenWrt access
point (`ubus subscribe` on its `hostapd.*` objects, over the same SSH login): when a
client joins any radio or SSID, it polls at once, so an arrival shows in seconds instead
of up to a minute. Nothing to install on the router; **Configure** → **Instant
arrivals** turns it off. Departures still wait for the grace period.

- A Wi-Fi reload (`wifi`, a change in LuCI) is noticed at once and the feed is opened
  again.
- On OpenWrt 22.03 and older hostapd builds, which don't report a client as authorized,
  it polls 2 s after the client associates.
- Nothing is left running on the router when the connection drops: each command stops
  itself within 15 s.

With debug logging on, the lines to look for are
`hostapd: <client> authorized on phy0-ap0, polling` and `Change reported: asking for a
refresh`. Reports from real routers are welcome in the
[OpenWrt discussion](https://github.com/darek-margas/wifi-association-presence/discussions/14).

## Restart button (beta, 0.14.0b2)

The AP's device page has a **Restart** button (under Configuration). It runs `reboot` over SSH with the same login as the polls; the AP is back after its usual boot time, and its devices ride it out on the grace period. A login that isn't root needs to be allowed to run `reboot`. If it fails, the dialog says why, and the log has `Restarting access point <name> failed: <reason>`.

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
| `No Wi-Fi interface on ubus (hostapd not running: Wi-Fi off or restarting)` | Seen for a moment while Wi-Fi reloads (a change in LuCI, `wifi`); the AP is unavailable for that poll and its clients stay home. If it stays, Wi-Fi is off on the router (a Wi-Fi schedule turns it off too). |
| Clients but no SSID or signal | OpenWrt 19.07 or older (see the table above). |
| Login rejected | `root` has no password, or password login over SSH is disabled (**System → Administration → SSH Access**). |

Routers without SSH access: reading the same through LuCI's HTTP interface is on the
[roadmap](https://github.com/darek-margas/wifi-association-presence#roadmap).
