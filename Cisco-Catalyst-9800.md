Lightweight Cisco access points (9120, 9130, 9166, ...) don't list their clients
themselves: their **Catalyst 9800 controller** does, for all of them at once. So the
integration reads the controller, and you add **one access point per Cisco AP**, each
with the controller's address and login plus the AP's name on the controller.

Both are confirmed on a C9800-CL (IOS-XE 17.15.5) in Home Assistant: SSH with a
restricted parser view, SNMP (v3) no longer experimental from 0.10.0.

|  | SSH | SNMP |
|---|---|---|
| Presence, SSID, band | ✓ | ✓ |
| AP name, model, location | ✓ | ✓ |
| Signal (dBm) | ✓, each client refreshed about every 2 minutes | ✓, every client every poll |
| Connected time | ✓ | ✓ |
| Instant arrivals | — | — |
| [Fast departure](Troubleshooting#fast-departure) | — (polled only) | — |
| Controller setup | a user with a parser view (below) | an SNMPv3 user (below) |
| Confirmed on | C9800-CL, IOS-XE 17.15.5, C9120AXI APs, in Home Assistant | the same controller: clients, SSIDs and bands matched SSH; signal built from its reports |

Where SNMP is available it is the lighter option: one read of ten columns gives signal
for every client, where SSH asks for client details a few at a time.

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

A **privilege 1** user can run the summaries, so it gives presence, but not signal:
`show wireless client mac-address <mac> detail` needs privilege 15 (privilege 14 still
rejects `detail`). Rather than giving the integration privilege 15, give it a
**parser view** that allows exactly the commands it runs. This setup was tested on
IOS-XE 17.15.5 by the reporter of
[issue #10](https://github.com/darek-margas/wifi-association-presence/issues/10), with
signal working in Home Assistant:

```
aaa new-model
aaa authentication login default local
aaa authorization exec default local
```

Then, from root view (`enable view`):

```
parser view HA_PRESENCE
 secret 0 <view-secret>
 commands exec include all show wireless client mac-address
 commands exec include show wireless client summary
 commands exec include terminal length
 commands exec include show ap summary
 commands exec include show wlan summary
```

and assign the integration's user to it:

```
username ha-presence view HA_PRESENCE
```

`<view-secret>` is the view's own secret, not the user's password. The user lands in the
view at login; anything else, such as `show running-config`, is refused.

> **Careful:** `aaa new-model` changes how the controller authenticates logins. Before
> enabling it, make sure you have console access that doesn't depend on it, and back up
> the configuration.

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
- If the controller doesn't allow the detail command for the user (a plain privilege 1
  user), the integration stops asking for an hour and tries again; signal stays empty,
  presence works as before.
- None of this affects presence: home and away come from the client summary alone.

## Over SNMP

Add access point → **Cisco Catalyst 9800 controller (SNMP)**: the controller's address,
SNMP port (161), the AP name, and the **SNMP version**:

- **v3** (recommended): user, authentication key and algorithm, privacy key and
  algorithm (leave the privacy key empty to use the authentication key).
- **v2c**: the read-only community. It travels unencrypted on your network.

The version decides which credentials are used, so switching between v2c and v3 later in
the access point's settings needs no clearing of the other fields.

Each minute the integration reads ten columns, all at the same time (about a second and
a half on a C9800-CL with two APs):

| Table | Columns |
|---|---|
| `bsnMobileStationTable` `1.3.6.1.4.1.14179.2.1.4.1` | the client's AP (`.4`), SSID (`.7`), state (`.23`, `Run`), protocol (`.25`) |
| `bsnMobileStationStatsTable` `1.3.6.1.4.1.14179.2.1.6.1` | RSSI in dBm (`.1`) |
| `bsnAPTable` `1.3.6.1.4.1.14179.2.2.1.1` | AP name (`.3`), location (`.4`), status (`.6`), model (`.16`) |
| `cldcClientTable` `1.3.6.1.4.1.9.9.599.1.3.1.1` | seconds since the client associated (`.15`) |

Which clients are there comes from the first table alone; the others only add their
signal and connected time. If a read misses a client's signal or connected time, the
last measured one on the same AP is shown for up to about two polls (the connected time
counting on), then it is empty until the controller reports it again. After a reconnect
the connected time starts again from the controller's new value.

### An SNMPv3 user on the controller

A read-only view limited to what is read is enough. On IOS-XE it looks like this; check
the exact keywords for your release, e.g. which authentication algorithms it offers
(SHA-256 with AES-128 worked on 17.15.5):

```
snmp-server view ha-presence 1.3.6.1.4.1.14179.2.1.4 included
snmp-server view ha-presence 1.3.6.1.4.1.14179.2.1.6 included
snmp-server view ha-presence 1.3.6.1.4.1.14179.2.2.1 included
snmp-server view ha-presence 1.3.6.1.4.1.9.9.599.1.3.1 included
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
SSH only up to 15 clients get a signal there; over SNMP all of them do.

## Reports for other Cisco controllers

If your controller isn't a 9800, or something doesn't match, a report helps: Collect
access point report → SSH with the command list *Cisco wireless controller (Catalyst
9800)*, or SNMP with the host type *Cisco Catalyst 9800* (only its client, signal and AP
tables) or *Cisco wireless controller* (those plus Cisco's AP and WLAN MIBs). Then
**Download diagnostics**, check the file for anything private and attach it to a
[New access point model](https://github.com/darek-margas/wifi-association-presence/issues/new?template=new_access_point.yml)
issue.

Support for the 9800 came from [issue #10](https://github.com/darek-margas/wifi-association-presence/issues/10):
thanks to its reporter for the reports and the testing. News and questions, including
other Cisco controllers: the [Cisco discussion](https://github.com/darek-margas/wifi-association-presence/discussions/5).

## Location shows Unknown

The **Location** sensor shows what the controller has as the AP's location. An AP left at
Cisco's *default location* counts as having none, so the sensor shows Unknown. Set one
on the controller (`ap name AP01 location Hallway`, or the AP's page in the web UI) and
it shows from the next poll.
