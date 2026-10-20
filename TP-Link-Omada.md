TP-Link Omada access points (EAP) are read **through Home Assistant's own
[TP-Link Omada](https://www.home-assistant.io/integrations/tplink_omada/) integration**:
no login here, as for UniFi. Any EAP works that an Omada controller manages (the
software controller, an OC200/OC300, or a router with a built-in controller), as long as
that integration is set up and connected to it. EAPs running standalone, without a
controller: see [TP-Link EAP, standalone](TP-Link-EAP).

**Experimental** (0.11.0b3): written from the data Home Assistant's Omada integration is
tested with, not yet run on a real controller. Testers wanted in the
[Omada discussion](https://github.com/darek-margas/wifi-association-presence/discussions/4).

| | |
|---|---|
| Clients, SSID, band | ✓ (2.4, 5 and 6 GHz from the radio) |
| Signal | dBm |
| Connected time | ✓ |
| AP name, model, firmware, uptime, CPU, memory | shown on the Omada integration's own device for the AP (its area is what tracked devices report) |
| Location | — |
| Instant arrivals | — (the controller has no event feed for them) |

## Setup

1. Set up the **TP-Link Omada** integration (Settings → Devices & services) if it isn't
   yet, with the site that has your access points.
2. Install 0.11.0b3 (in HACS, *Show beta versions*) and restart.
3. On this integration's page: **Add access point** → **TP-Link Omada (via the TP-Link
   Omada integration)** → pick the access point from the list. One entry per EAP.
4. Give the EAP's device (the one the Omada integration made) an area, and the tracked
   devices on it report that area.

## How it reads

The Omada integration itself refreshes its client list only every 5 minutes, so this
integration asks the controller for its connected clients once a minute, through that
integration's logged-in session: one request for all access points of a controller.
Each client record names the AP it is on (`apMac`), the SSID, the radio (band), its
signal (`rssi`) and how long it has been connected. An AP the controller doesn't show
as connected is *unavailable*.

## Help test it

Install the beta, add your EAPs, then check:

- the tracked devices show home and on the right AP;
- each AP's clients match the controller's client list (Clients in the Omada web UI),
  including band and signal;
- with Wi-Fi 7 clients connected on several bands at once (MLO), what the AP shows.

Report in the [Omada discussion](https://github.com/darek-margas/wifi-association-presence/discussions/4) with your controller (software, OC200/OC300,
router) and its version. If something is off, the Omada integration's **Download
diagnostics** file holds its client list (anonymised); please attach it.

## Problems

| Symptom | What to check |
|---|---|
| The list of access points is empty | The TP-Link Omada integration isn't set up or loaded, or all its EAPs are already added. The list comes from that integration's device list, refreshed every 5 minutes. |
| `… is not managed by a loaded TP-Link Omada integration` | The Omada integration was removed or reloaded, or the EAP was removed from the controller. |
| `the controller reports the access point as …` | What the controller says, e.g. `disconnected`, `heartbeat missed`; it recovers when the EAP is back. |
