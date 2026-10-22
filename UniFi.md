UniFi access points are read **through their UniFi Network controller**, with a login of
their own: the controller's address and a local account. Any UniFi AP works, or a
console or gateway with built-in Wi-Fi, managed by a UniFi Network application (UniFi OS
console such as a Cloud Gateway or UDM, Cloud Key, or self-hosted). **Confirmed** by a
user on a UniFi Network controller; the login of 0.12 checked against a self-hosted
Network application 10.0.

| | |
|---|---|
| Clients, SSID, band | ✓ (`ng` 2.4 GHz, `na` 5 GHz, `6e` 6 GHz) |
| Signal | dBm |
| Connected time | ✓ |
| AP name, model, firmware, uptime, CPU, memory | ✓ |
| Instant arrivals | ✓ (the controller's events) |
| [Fast departure](Troubleshooting#fast-departure) | ✓ (its disconnect and roam events) |

Until 0.12 this type read through Home Assistant's own UniFi Network integration, without
a login here. Home Assistant's review for the default HACS list asked custom integrations
not to borrow another integration's logged-in session, so it now logs in itself. See
[Coming from 0.11](#coming-from-011) below.

## The account

Use a **local** account on the controller, not a UniFi cloud account (those sign in with
two-factor codes, which a program can't answer). A read-only one is enough:

- **UniFi OS console** (Cloud Gateway, UDM, Cloud Key Gen2): **Admins & Users** → add an
  admin, **Restrict to local access only**, role **View Only** for the Network
  application.
- **Self-hosted Network application**: **Settings → Admins** → add an admin with a local
  login and the **Read Only** role.

## Setup

1. **Add access point → UniFi Network controller**.
2. The controller: its **address**, **port** (443 for a UniFi OS console, 8443 for a
   self-hosted Network application), the account, and the **site**: `default` for most
   setups, or the site's name as shown in the controller. **Check the controller's
   certificate** stays off unless your controller has a certificate your system trusts.
3. **Pick the access point** from the controller's list. One entry per physical AP; the
   APs already added are left out, and switches are never in it. Add each AP the same way
   (same login): they share one session and one read of the controller.
4. Put each AP's device in the right area: that is the area your tracked devices report.

Home Assistant's own UniFi Network integration can stay or go; the two are independent.

## How it reads

Each poll asks the controller once for its active client list (`stat/sta`) and its
devices (`stat/device`), and that one answer serves all of your UniFi access points. A
wireless client belongs to the AP whose MAC the controller lists for it; wired clients are
left out. The controller lists only connected clients, so a client is home while it is
listed on any of your access points. The session stays logged in between polls (a login
every minute would fill the controller's admin log) and logs in again when the controller
drops it.

An AP the controller reports as anything but connected (offline, upgrading,
provisioning, not adopted, ...) counts as unreadable: its sensors show unavailable and
its clients fall back to the grace period, as with any failing access point.

## Instant arrivals

The integration keeps the controller's event stream open (one websocket per controller):
when a client joins one of your UniFi access points, roams to it or changes radio, it
polls at once, so an arrival shows in seconds instead of up to a minute. **Configure** →
**Instant arrivals** turns it off. Departures wait for the grace period, or for
[fast departure](Troubleshooting#fast-departure) if it's on.

With debug logging on, each event that asks for a poll shows as
`UniFi <AP MAC>: EVT_WU_Connected for <client>, polling`.

## Coming from 0.11

**Breaking change in 0.12.** An access point added before 0.12 has no controller login: after the update it shows
unavailable, its devices count as away after the grace period, and a **repair notice**
(Settings → Repairs) names it. Open **Settings → Devices & services → Wi-Fi Association
Presence**, find it under the access points, choose **Reconfigure**, and enter the
controller's address, port, account and site; its MAC stays as it was. Tracked devices,
their history and the AP's area are kept: the AP gets a device of its own, starting in
the area of the UniFi integration's device for it.

## Help test it

Report in the [UniFi discussion](https://github.com/darek-margas/wifi-association-presence/discussions/13)
with your controller (UDM, Cloud Key, self-hosted Network application) and its version:
whether the login and the list of APs work, whether each AP's clients match its clients
list in the UniFi Network application, and how fast a phone shows home after its Wi-Fi
comes back on.

## Problems

| Symptom | What to check |
|---|---|
| `the controller rejected the user or password` | A local account (not a cloud one), typed exactly; on a UniFi OS console, that it may use the Network application. |
| `no site '…' on the controller; its sites: …` | Use one of the names listed. |
| `… Cannot connect to host …` | Address and port: 443 for a UniFi OS console, 8443 for a self-hosted application. |
| `the controller's certificate isn't trusted` | Turn **Check the controller's certificate** off, or give the controller a trusted certificate. |
| `the controller refuses logins for a while` | Too many failed logins (e.g. a wrong password tried repeatedly); wait a few minutes. |
| `… is not a device of site …` | The AP was removed from the controller, or is on another site. |
| `the controller reports the access point as …` | What the controller says, e.g. `disconnected`, `upgrading`; it recovers when the AP is back. |
| `this access point needs its controller's address and login since 0.12` | Added before 0.12: see [Coming from 0.11](#coming-from-011). |

Without a controller (UniFi APs managed elsewhere), reading each AP over SSH is on the
[roadmap](https://github.com/darek-margas/wifi-association-presence#roadmap): a report
with `wifi-ap-collect --profile unifi` helps.
