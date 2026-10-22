**MikroTik RouterOS** access points and routers with Wi-Fi are read over SSH, and so are
**CAPsMAN controllers**, with one access point per CAP (see [CAPsMAN](#capsman) below).
Both are **confirmed** in Home Assistant on RouterOS 7.24.4: a cAP lite with the
`wireless` package, with signal
([#12](https://github.com/darek-margas/wifi-association-presence/issues/12)), and a CAPsMAN
controller with two cAP ax on the `wifi` package
([#11](https://github.com/darek-margas/wifi-association-presence/issues/11)); system details
also on RouterOS 7.20 (a CRS310 switch).

| | |
|---|---|
| Clients, SSID, band | ✓ (from the registration table, or the Wi-Fi interface it names) |
| Signal | dBm |
| Connected time | ✓ |
| Identity (name), board name (model), firmware, uptime, CPU, memory | ✓ (no location: RouterOS has no such setting) |
| Instant arrivals | ✓ (its registration table's feed) |
| [Fast departure](Troubleshooting#fast-departure) | — (the feed reports joins and moves, not leaves) |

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
0.9.0b1, use **Add access point → MikroTik CAP via CAPsMAN (SSH)**,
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

## Instant arrivals

From 0.10.0 the integration keeps a change feed open on each MikroTik access point,
and once on each CAPsMAN controller for all its CAPs:

```
/interface wifi registration-table print follow-only terse
/interface wireless registration-table print follow-only terse
```

Whenever it prints a client that joined or moved to another CAP or radio, the
integration polls at once, so an arrival (or a move between rooms) shows in a few
seconds instead of up to a minute. Lines for a client still authenticating, or one
the last poll already saw re-authenticating on the same interface, are ignored, so a
restless device doesn't make it poll over and over; a device that had left counts at
once when it comes back (from 0.10.0b4). The poll decides who is there; departures
still wait for the grace period. It uses the same SSH login (one more connection that
stays open) and needs nothing on the router. Turn it off under **Configure** →
**Instant arrivals** if you'd rather not keep the connection open.

If the feed drops, the log says *Instant arrivals for … paused* once; it reconnects by
itself and says when it works again. Polling every minute goes on meanwhile. While it's
open it runs `/system identity print` once a minute to check the connection is alive
(RouterOS doesn't answer the SSH keepalive; before 0.10.0b5 that dropped the feed every
two minutes).

To see what the router reports without Home Assistant:

```
wifi-ap-probe --type mikrotik_ssh --host <device> --username ha-presence --watch
```

It prints the time and client count for every change until Ctrl+C. Add `--debug` to
see, with timestamps, each line the router sends and whether it would poll for it:
note the time the phone joins, and compare it with the time its line shows up.

In Home Assistant the same shows with **Enable debug logging** on the integration's
page (see [Troubleshooting](Troubleshooting)).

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

News, questions and reports from other RouterOS versions and hardware: the
[MikroTik discussion](https://github.com/darek-margas/wifi-association-presence/discussions/9).
