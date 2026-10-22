TP-Link Omada access points (EAP) are read **through their Omada controller**, with a
login of their own: the controller's address and a local account. Any EAP works that an
Omada controller manages (the software controller, an OC200/OC300, or a router with a
built-in controller), controller version 5 or later. EAPs running standalone, without a
controller: see [TP-Link EAP, standalone](TP-Link-EAP).

**Experimental:** the login, site and lists of 0.12 are checked against an Omada software
controller 5.15, but nobody has run it with access points yet. Testers wanted in the
[Omada discussion](https://github.com/darek-margas/wifi-association-presence/discussions/4).

| | |
|---|---|
| Clients, SSID, band | ✓ (2.4, 5 and 6 GHz from the radio) |
| Signal | dBm |
| Connected time | ✓ |
| AP name, model, firmware, uptime, CPU, memory | ✓ |
| Location | — |
| Instant arrivals | — (the controller has no event feed for them) |
| [Fast departure](Troubleshooting#fast-departure) | — (no leave reports either; departures follow the grace period) |

Until 0.12 this type read through Home Assistant's own TP-Link Omada integration, without
a login here. Home Assistant's review for the default HACS list asked custom integrations
not to borrow another integration's logged-in session, so it now logs in itself.

## The account

A **local** account on the controller (not a TP-Link cloud account): **Settings → Admin**
→ add an account with the **Viewer** role for the site with your access points (an
administrator works too).

## Setup

1. **Add access point → TP-Link Omada controller**.
2. The controller: its **address**, **port** (443 for an OC200/OC300 or a router, 8043
   for the software controller), the account, and the **site** as named in the
   controller (`Default` for most). **Check the controller's certificate** stays off
   unless your controller has a certificate your system trusts.
3. **Pick the access point** from the controller's list. One entry per EAP; the ones
   already added are left out. Add each EAP the same way: they share one session and one
   read of the controller.
4. Put each EAP's device in the right area: that is the area your tracked devices report.

## How it reads

Once a minute it asks the controller for the site's devices and its connected clients
(`/api/v2/sites/<site>/clients`, active only, in pages), one read for all access points
of a controller; the session stays logged in between polls. Each client record names
the AP it is on (`apMac`), the SSID, the radio (band), its signal (`rssi`) and how long
it has been connected. An AP the controller doesn't show as connected is *unavailable*.

## Coming from 0.11

**Breaking change in 0.12.** An EAP added before 0.12 has no controller login: after the update it shows unavailable
and a **repair notice** (Settings → Repairs) names it. **Reconfigure** it (Settings →
Devices & services → Wi-Fi Association Presence → the access point) with the
controller's address, port, account and site; its MAC stays. Its new device starts in the
area of the Omada integration's device for it.

## Help test it

Add your EAPs, then check:

- the tracked devices show home and on the right AP;
- each AP's clients match the controller's client list (Clients in the Omada web UI),
  including band and signal;
- with Wi-Fi 7 clients connected on several bands at once (MLO), what the AP shows.

Report in the [Omada discussion](https://github.com/darek-margas/wifi-association-presence/discussions/4)
with your controller (software, OC200/OC300, router) and its version.

## Problems

| Symptom | What to check |
|---|---|
| `doesn't answer as an Omada controller` | Address and port (8043 for the software controller, 443 for hardware); controllers before version 5 aren't supported. |
| `the controller rejected the user or password` | A local account, typed exactly. |
| `no site '…' on the controller; its sites: …` | Use one of the names listed. |
| `the controller's certificate isn't trusted` | Turn **Check the controller's certificate** off. |
| `… is not a device of site …` | The EAP was removed from the controller, or is on another site. |
| `the controller reports the access point as …` | What the controller says, e.g. `disconnected`, `heartbeat missed`; it recovers when the EAP is back. |
