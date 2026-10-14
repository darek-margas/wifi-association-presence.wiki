**MikroTik RouterOS** access points and routers with Wi-Fi are read over SSH, and so are
**CAPsMAN controllers**, with one access point per CAP (see [CAPsMAN](#capsman) below).
Both are **experimental**. Confirmed so far: system details on RouterOS 7.20 (a CRS310
switch), clients on a cAP lite with the `wireless` package on RouterOS 7.24.4
([#12](https://github.com/darek-margas/wifi-association-presence/issues/12)), and the
registration-table format of the `wifi` package from a real CAPsMAN controller
([#11](https://github.com/darek-margas/wifi-association-presence/issues/11)).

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
/interface wireless registration-table print stats terse  # signal and uptime of wireless clients
```

A package that isn't installed answers "bad command name" and is skipped. The
`wireless` package leaves signal and uptime out of `print terse`; they are read with
`/interface wireless registration-table print stats terse` (from 0.9.0b3; it prints each
client over several lines, which are joined) and matched by MAC. Both
packages are read and their clients combined: recent RouterOS ships the `wifi` package
built in, so it answers (with nothing) even where every radio runs `wireless`, e.g. a cAP
lite on 7.24.4. A client on an extra SSID (a virtual interface, `master-interface=`) gets
its band from that radio. In the `wifi` package's table a client
still authenticating has no `A` (authorized) flag and doesn't count yet. A registration
table that exists but can't be read makes the access point unreadable rather than empty.

## CAPsMAN

With CAPsMAN the CAPs don't list their clients (their own registration table is
empty): the controller lists the clients of all of them. Added as a plain MikroTik
access point, the controller would put everyone in its own area. Instead, from
0.9.0b1, use **Add access point → MikroTik CAP via CAPsMAN (SSH)** (experimental),
once per CAP:

- the controller's address, SSH port, user and password;
- the **CAP name**: the CAP's identity as the controller lists it,

  ```
  /interface wifi capsman remote-cap print
  ```

  e.g. `ap_upstairs`.

Put each CAP's access point in its own area. All CAPs of a controller share one login
per poll. If the controller was added as a plain MikroTik access point before, remove
that one: it lists the same clients and would count them twice.

Each poll runs, on the controller:

```
/interface wifi capsman remote-cap print terse     # the CAPs: identity, board, version, state
/interface wifi print terse                        # interfaces: which CAP each belongs to
/interface wifi registration-table print terse     # the clients and their interface
```

A CAP radio's interface names its CAP (`cap=ap_upstairs@...`); an extra SSID's virtual
interface (`ap_upstairs -virtual8`) leads to its radio through `master-interface=`. So
each client lands on the CAP it is connected to, with SSID, band, signal and connected
time, and each CAP shows its model, RouterOS version and uptime. A CAP the controller
doesn't list, or that isn't in state `Ok`, shows as unavailable rather than empty.

This is for CAPsMAN of the `wifi` package (RouterOS 7). The older `/caps-man` of the
`wireless` package isn't covered yet; a report from one is welcome in #11.

## Testing

```
pip install -U wifi-ap-associations
wifi-ap-probe --type mikrotik_ssh --host <device> --username ha-presence
wifi-ap-probe --type mikrotik_capsman_ssh --host <controller> --username ha-presence --cap ap_upstairs
```

## Help confirm it

If the clients don't match the registration table in WinBox or WebFig (**WiFi →
Registration** with the `wifi` package, **Wireless → Registration** with `wireless`), or as a
first confirmation either way: Collect access point report → SSH with the command list
**MikroTik RouterOS**, then **Download diagnostics** and attach the file to an
[issue](https://github.com/darek-margas/wifi-association-presence/issues) (check it for
anything private first).
