UniFi access points are read **through Home Assistant's own
[UniFi Network](https://www.home-assistant.io/integrations/unifi/) integration**: no login
to the access points and no credentials here. Any UniFi AP works, or a console or
gateway with built-in Wi-Fi, as long as a UniFi Network application (UniFi OS console,
Cloud Key or self-hosted) manages it and that integration is connected to it.
**Confirmed** by a user on a UniFi Network controller. Instant arrivals are in beta:
testers wanted in the [UniFi discussion](https://github.com/darek-margas/wifi-association-presence/discussions/13).

| | |
|---|---|
| Clients, SSID, band | ✓ (`ng` 2.4 GHz, `na` 5 GHz, `6e` 6 GHz) |
| Signal | dBm |
| Connected time | ✓ |
| AP name, model, firmware, uptime, CPU, memory | shown on UniFi's own device for the AP |

## Setup

1. Set up Home Assistant's **UniFi Network** integration first, and check that your
   access points appear as its devices.
2. **Add access point → UniFi (via the UniFi Network integration)**, and pick the AP from
   the list. One access point entry per physical AP; APs already added are left out of
   the list, and switches are never in it.
3. Put the AP's **UniFi device** in the right area: that is the area your tracked devices
   report. No second device or AP sensors are created here, because UniFi's device
   already has the client count, uptime, CPU and memory.

The UniFi integration's own device trackers can stay enabled or be disabled; they are
independent of this integration's trackers.

## How it reads

Each poll asks the controller once for its active client list (`stat/sta`), through the
UniFi integration's existing session, and that one answer serves all of your UniFi
access points. A wireless client belongs to the AP whose MAC the controller lists for it;
wired clients are left out. The controller lists only connected clients, so a client is
home while it is listed on any of your access points.

An AP the controller reports as anything but connected (offline, upgrading,
provisioning, not adopted, ...) counts as unreadable: its sensors show unavailable and
its clients fall back to the grace period, as with any failing access point.

## Instant arrivals (0.11.0 beta)

From 0.11.0b1 the integration listens to the controller's events, which the UniFi
Network integration already receives: when a client joins one of your UniFi access
points, roams to it or changes radio, it polls at once, so an arrival shows in seconds
instead of up to a minute. Nothing to set up and no extra connection; **Configure** →
**Instant arrivals** turns it off. Departures still wait for the grace period.

With debug logging on, each event that asks for a poll shows as
`UniFi <AP MAC>: EVT_WU_Connected for <client>, polling`.

### Help test it

1. In HACS turn on *Show beta versions* for Wi-Fi Association Presence, install
   0.11.0b1 and restart.
2. **Arrivals:** turn Wi-Fi off on a tracked phone, wait until it shows away, turn it on
   again and time how long until it shows home: a few seconds, not up to a minute. Try
   it a few times.
3. **Roaming** (two or more APs): walk from one to another; the phone's **Access point**
   sensor should follow within seconds.
4. **The log:** on the integration's page **Enable debug logging**, repeat the arrival
   test, then **Disable debug logging** to download the log. The lines that matter:

   ```
   UniFi <AP MAC>: EVT_WU_Connected for <phone MAC>, polling
   Change reported: asking for a refresh
   Polled N access point(s) in X s
   ```

If the event line shows but the phone still turns home only on the next regular poll,
the controller hadn't listed it yet when it sent the event; please say so. Report in the
[UniFi discussion](https://github.com/darek-margas/wifi-association-presence/discussions/13)
with your controller (UDM, Cloud Key, self-hosted Network application) and its version,
and whether *Instant arrivals … paused* appeared in the log.

## Testing

The probe can't read UniFi on its own, since it reads through Home Assistant's UniFi
integration. Check in Home Assistant instead: each UniFi access point's clients should
match the clients list of that AP in the UniFi Network application.

## Problems

| Symptom | What to check |
|---|---|
| The list of access points is empty | The UniFi Network integration isn't set up or loaded, or all its APs are already added. |
| `… is not an access point of any loaded UniFi Network integration` | The UniFi integration was removed or reloaded, or the AP was removed from the controller. |
| `the controller reports the access point as …` | What the controller says, e.g. `disconnected`, `upgrading`; it recovers when the AP is back. |

Without a controller in Home Assistant (UniFi APs managed elsewhere), reading each AP
over SSH is on the [roadmap](https://github.com/darek-margas/wifi-association-presence#roadmap):
a report with `wifi-ap-collect --profile unifi` helps.
