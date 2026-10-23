## Where to look

- **The access point's sensors:** an access point that can't be read shows as
  *unavailable*, and its clients age out after the grace period, while the other access
  points keep updating.
- **The log:** Settings → System → Logs. A failing access point logs once
  `Cannot read access point <name>: <reason>` and `Access point <name> is readable again`
  when it recovers. For more detail, add to `configuration.yaml` and restart:

  ```yaml
  logger:
    logs:
      custom_components.wifi_association_presence: debug
      wifi_ap_associations: debug
  ```

  Or, without a restart, **Enable debug logging** on the integration's page (it covers
  both from 0.10.0b4), reproduce, then **Disable debug logging** to download the log.
  The Logs page itself lists only warnings and errors, so searching it finds no debug
  lines: use ⋮ → **Show raw logs**, or the downloaded file.
  For instant arrivals it shows each line the access point sends, whether it asked for
  a refresh and why, and how long each poll took.

- **Diagnostics:** Settings → Devices & services → Wi-Fi Association Presence → ⋮ on the
  hub → **Download diagnostics**. It holds the setup (without passwords) and the last
  access point report.

## Adding or editing an access point

| Message | What to check |
|---|---|
| The access point rejected the username or password. | The login. For SNMP v3: the user, keys and both algorithms must match the device's. |
| Could not connect to the access point or read its client list. | Address and port, that SSH (or SNMP) is enabled, and that Home Assistant can reach it. The log has the reason. |
| This access point is already configured. | Another access point entry points at the same device, or for Cisco at the same controller and AP name, also if added over the other method (SSH vs SNMP). |

## Messages in the log

### Any type

| Reason | Meaning |
|---|---|
| `login rejected` | Username or password wrong, or the user may not log in over SSH. |
| `ConnectionRefusedError`, `TimeoutError`, `OSError` | Nothing answers on that address and port: wrong address, SSH disabled, or a firewall. |
| `no CLI prompt within … s` / `console closed the connection` | The console didn't answer as expected: the device is busy, or its prompt looks different (please open an issue with a report). |

### Cisco Catalyst 9800 (see also [its page](Cisco-Catalyst-9800))

| Reason | Meaning |
|---|---|
| `AP 'AP01' is not joined to the controller` | The AP name doesn't match `show ap summary` (it is case-sensitive), or the AP is down. |
| `AP 'AP01' is Downloading` (or another state) | The AP isn't `Registered`, e.g. after a controller upgrade; it recovers by itself. |
| `show wireless client summary: % Invalid input …` / `% Authorization failed` | The user may not run that command. |
| `Client table has N rows, the controller announced M` | The answer was cut off; usually a one-off. If it repeats, open an issue. |
| `Controller read took over 45 s` | The controller answered too slowly; the next poll tries again. |
| `SNMP: No SNMP response received before timeout; …` | Wrong address or port, SNMP disabled, or (v2c) a wrong community: a device ignores a wrong community instead of rejecting it. |
| `SNMPv3 user or keys rejected: …` | User, keys or algorithms don't match the controller's. |
| `SNMP v2c needs a community` / `SNMPv3 needs a user` / `… an authentication key` | The access point's settings lack what its SNMP version needs. |

## Signal is empty

- **Cisco over SSH:** signal arrives in turns, so give it two polls. After a roam it is
  empty until the client's next reading. If it stays empty for everyone, the user may not
  run `show wireless client mac-address <mac> detail` (a plain privilege 1 user can't):
  presence keeps working; a parser view allowing that command brings signal, see
  [Cisco Catalyst 9800](Cisco-Catalyst-9800).
- **Cisco over SNMP:** the SNMP view must include the client statistics table
  (`1.3.6.1.4.1.14179.2.1.6`), see [Cisco Catalyst 9800](Cisco-Catalyst-9800).
- **D-Link DAP:** signal is in percent, not dBm.

## Someone shows away while at home

- Check the access point's sensors: if it was unavailable, its clients aged out after the
  grace period. Make the grace period longer (the integration's options) if your access
  points or network drop out for longer than that.
- Phones with **private (random) Wi-Fi addresses** get a new MAC per network or over
  time; track the address the phone uses for your network, and turn off rotating
  addresses for it if the phone offers that.
- Some devices leave Wi-Fi when idle (e.g. power saving on some tablets or IoT devices);
  presence can only see what the access point lists.
- **Fast departure** on? It makes such drops show as away; see below.

## Departures take longer than the grace period

A device counts as away once it has been **missing from the access point's list** for
the grace period. When it leaves properly (Wi-Fi turned off, or switched to another
network), it disassociates and drops off the list at once, and away comes after the
grace period plus up to one poll (a minute): 3-4 minutes with the default 180 s.

A phone that **walks out of range** says nothing. The access point keeps listing it
until its own inactivity timeout runs out, often around 5 minutes, and the grace period
only starts after that. So walking away can show as away 5-10 minutes later, depending on
the access point, even with a short grace period.

To tell the two apart, turn Wi-Fi off on the phone at home and time how long until it
shows away: that is the grace period plus up to a minute. If walking away takes much
longer, the access point is holding on to the client. Some access points have a client
inactivity (idle timeout) setting that shortens it. [Fast departure](#fast-departure)
helps where the access point reports clients leaving, as it does when it finally drops
one.

## Fast departure

Off by default (**Configure → Fast departure**, seconds; 0 = off). Departures normally
wait for the grace period, because phones leave Wi-Fi and come back all the time: a
switch between networks takes under a second, some devices reconnect every few minutes
after a minute away, and access points drop idle clients themselves.

With fast departure on, when an access point reports that a client left it, a device
missing from it in the next poll is away that many seconds after the report instead of
after the grace period: leaving shows in, say, 30-60 s instead of 3 minutes.

It works with any vendor whose access points **report a client leaving**, which not all
do. Where they don't, nothing changes: departures there follow the grace period.

| Access point type | Reports a client leaving | So fast departure |
|---|---|---|
| OpenWrt | ✓ (hostapd's disassociation and deauthentication events) | works |
| D-Link DAP | ✓ (SNMP trap, once its trap server is set to Home Assistant) | works |
| UniFi | ✓ (the controller's disconnect and roam events) | works |
| MikroTik RouterOS, CAPsMAN | — (its feed reports joins and moves only) | no effect |
| Cisco Catalyst 9800 | — (polled only) | no effect |
| TP-Link Omada | — (the controller has no event feed) | no effect |
| TP-Link EAP, standalone (SNMP) | — (polled only) | no effect |

Two more conditions: **Instant arrivals** must be on, as the leave reports come over the
same feed; and in a setup mixing types, only a device last seen on an access point that
reports leaves can leave early.

The price: the report doesn't say which client left, and a device that drops off for
longer than the fast departure time and comes back (power saving, a reconnect) shows
away in between, and arrives again. Turn it on for people who come and go, and keep the
fast departure time comfortably above how long your devices drop off; the Short drops
today sensors show how often that happens.

Still stuck? Open an [issue](https://github.com/darek-margas/wifi-association-presence/issues)
with the log lines and, if relevant, the diagnostics file (check it for anything private
first).
