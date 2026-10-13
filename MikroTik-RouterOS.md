**MikroTik RouterOS** access points, routers with Wi-Fi and CAPsMAN controllers are read
over SSH. **Experimental:** the connection and system details are confirmed on RouterOS
7.20 (a CRS310 switch), but the client table follows MikroTik's documentation and hasn't
been seen from a real MikroTik access point yet. If you have one, please try it and
report (see below).

| | |
|---|---|
| Clients, SSID, band | ✓ (from the registration table, or the Wi-Fi interface it names) |
| Signal | dBm |
| Connected time | ✓ |
| Identity (name), board name (model), firmware, uptime, CPU, memory | ✓ (no location: RouterOS has no such setting) |

## Setup

1. Enable the SSH service (**IP → Services → ssh**) and allow Home Assistant's address.
2. A user that may only read should be enough, e.g. one in the built-in `read` group
   (it includes the `ssh` and `read` policies). *Not yet confirmed with a real access
   point.*

   ```
   /user add name=ha-presence group=read password=<password>
   ```

3. **Add access point → MikroTik RouterOS (SSH)**: address, port 22, user and password.
4. Put the access point in its area.

## How it reads

RouterOS runs each command sent as its own SSH exec request and returns just its
output, so there is no interactive console. Each poll runs, on one connection:

```
/system identity print
/system resource print
/interface wifi print terse                        # RouterOS 7: SSID and band per interface
/interface wifi registration-table print terse     # RouterOS 7 clients
/interface wireless print terse                    # RouterOS 6 and older 7 devices
/interface wireless registration-table print terse
```

A package that isn't installed answers "bad command name" and is skipped. Both
packages are read and their clients combined: recent RouterOS ships the `wifi` package
built in, so it answers (with nothing) even where every radio runs `wireless`, e.g. a cAP
lite on 7.24.4. A client on an extra SSID (a virtual interface, `master-interface=`) gets
its band from that radio. In the `wifi` package's table a client
still authenticating has no `A` (authorized) flag and doesn't count yet. A registration
table that exists but can't be read makes the access point unreadable rather than empty.

A **CAPsMAN controller** lists the clients of all its CAPs, so as one access point entry
it reports all of them as one: presence works, but not per room. The registration table
names only the interface a client is on (e.g. `ap_upstairs-virtual8`), so per-CAP areas
need the link from interface to CAP. One access point per CAP, read from the controller
like the Cisco 9800, is planned in
[issue #11](https://github.com/darek-margas/wifi-association-presence/issues/11). If you
use CAPsMAN, a report from the controller helps: from 0.8.0b10, Collect access point
report → SSH → **MikroTik RouterOS** also reads its radios and CAPs; attach it to #11.

Until then, check whether a CAP's own `/interface wifi registration-table print terse`
lists its clients. If it does, add each CAP directly as a MikroTik access point, each in
its own area.

## Testing

```
pip install -U wifi-ap-associations
wifi-ap-probe --type mikrotik_ssh --host <device> --username ha-presence
```

## Help confirm it

If the clients don't match the registration table in WinBox or WebFig (**WiFi →
Registration** with the `wifi` package, **Wireless → Registration** with `wireless`), or as a
first confirmation either way: Collect access point report → SSH with the command list
**MikroTik RouterOS**, then **Download diagnostics** and attach the file to an
[issue](https://github.com/darek-margas/wifi-association-presence/issues) (check it for
anything private first).
