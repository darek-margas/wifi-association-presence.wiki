Lightweight Cisco access points (9120, 9130, 9166, ...) don't list their clients
themselves: their **Catalyst 9800 controller** does, for all of them at once. So the
integration reads the controller, and you add **one access point per Cisco AP**, each
with the controller's address and login plus the AP's name on the controller.

Both ways of reading the controller are **experimental**, available from the 0.8.0
betas (in HACS, turn on *Show beta versions*).

|  | SSH | SNMP |
|---|---|---|
| For | Most setups | Controllers you can't reach over SSH |
| Presence, SSID, band | ✓ | ✓ |
| AP name, model, location | ✓ | ✓ |
| Signal (dBm) | ✓, each client refreshed about every 2 minutes | not yet |
| Connected time | ✓ | not yet |
| Confirmed on | C9800-CL, IOS-XE 17.15.5, C9120AXI APs | built from that controller's SNMP data |

Use one or the other for a given AP: the same AP added over both SSH and SNMP is refused,
because its clients would count twice.

## The AP name

Use the name exactly as the controller lists it:

```
show ap summary
```

```
AP Name                          Slots AP Model             ...  State        Location
AP01                             2     C9120AXI-B           ...  Registered   default location
```

Here `AP01`. Two controllers may each have an `AP01`; the controller's address tells
them apart. An AP that isn't `Registered` (e.g. downloading an image after a controller
upgrade) shows as unavailable until it is, rather than as having no clients.

## Over SSH

Add access point → **Cisco Catalyst 9800 controller (SSH)**: the controller's address,
SSH port (22), username, password and the AP name. Repeat for each AP; APs of the same
controller share one login each minute.

### A user for the integration

A **privilege 1** user is enough for presence (confirmed on IOS-XE 17.15.5). On the
controller, in configuration mode:

```
username ha-presence privilege 1 secret <password>
```

Each minute the integration logs in and runs:

```
terminal length 0
show ap summary
show wlan summary
show wireless client summary
```

Only clients in the `Run` state count as connected; `Associated`, `IP Learn`,
`Authenticating` and so on are still joining.

### Signal and connected time

These are only in each client's own detail:

```
show wireless client mac-address <mac> detail
```

Asking for every client every minute would load the controller, so the integration asks
for **up to 15 clients per poll, in turns**, within 10 seconds: new clients and clients
that moved to another AP first, and a few slots of every poll for refreshing the oldest
readings. With a couple of dozen clients, everyone has a signal after the second poll and
is refreshed about every 2 minutes; a reading counts for up to 10 minutes.

- A signal belongs to the AP it was read on. Right after a client roams, its signal is
  empty until its next reading, usually the next poll.
- If the controller doesn't allow the detail command for the user, the integration stops
  asking for an hour and tries again; signal stays empty, presence works as before.
  *Whether a privilege 1 user may run it isn't confirmed yet.* If signal stays empty with
  your privilege 1 user, please say so in an issue.
- None of this affects presence: home and away come from the client summary alone.

## Over SNMP

Add access point → **Cisco Catalyst 9800 controller (SNMP)**: the controller's address,
SNMP port (161), the AP name, and the **SNMP version**:

- **v3** (recommended): user, authentication key and algorithm, privacy key and
  algorithm (leave the privacy key empty to use the authentication key).
- **v2c**: the read-only community. It travels unencrypted on your network.

The version decides which credentials are used, so switching between v2c and v3 later in
the access point's settings needs no clearing of the other fields.

Each minute the integration reads eight columns of the Airespace wireless MIB, which the
9800 serves, all at the same time:

| Table | Columns |
|---|---|
| `bsnMobileStationTable` `1.3.6.1.4.1.14179.2.1.4.1` | the client's AP (`.4`), SSID (`.7`), state (`.23`, `Run`), protocol (`.25`) |
| `bsnAPTable` `1.3.6.1.4.1.14179.2.2.1.1` | AP name (`.3`), location (`.4`), status (`.6`), model (`.16`) |

### An SNMPv3 user on the controller

A read-only view limited to what is read is enough. On IOS-XE it looks like this; check
the exact keywords for your release, e.g. which authentication algorithms it offers
(SHA-256 with AES-128 worked on 17.15.5):

```
snmp-server view ha-presence 1.3.6.1.4.1.14179.2.1.4 included
snmp-server view ha-presence 1.3.6.1.4.1.14179.2.2.1 included
snmp-server group ha-presence v3 priv read ha-presence
snmp-server user ha-presence ha-presence v3 auth sha <auth-key> priv aes 128 <priv-key>
```

Pick the same algorithms in the access point's settings as on the controller.

## Testing without Home Assistant

The drivers are in the [wifi-ap-associations](https://pypi.org/project/wifi-ap-associations/)
library, which has a command-line probe. On any machine with Python 3.12 or newer that
can reach the controller:

```
pip install -U wifi-ap-associations
wifi-ap-probe --type cisco_wlc_ssh --host <controller> --username <user> --ap-name AP01
wifi-ap-probe --type cisco_wlc_snmp --host <controller> --ap-name AP01 --snmp-version v3 --username <user> --auth-protocol sha256 --priv-protocol aes
```

It asks for the password or keys, reads the controller once and prints that AP's
clients. Compare them with `show wireless client summary`. The probe reads once, so over
SSH only up to 15 clients get a signal there.

## Reports for other Cisco controllers

If your controller isn't a 9800, or something doesn't match, a report helps: Collect
access point report → SSH with the command list *Cisco wireless controller (Catalyst
9800)*, or SNMP with the host type *Cisco Catalyst 9800* (only its client, signal and AP
tables) or *Cisco wireless controller* (those plus Cisco's AP and WLAN MIBs). Then
**Download diagnostics**, check the file for anything private and attach it to a
[New access point model](https://github.com/darek-margas/wifi-association-presence/issues/new?template=new_access_point.yml)
issue.

Support for the 9800 came from [issue #10](https://github.com/darek-margas/wifi-association-presence/issues/10):
thanks to its reporter for the reports and the testing.
