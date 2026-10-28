TP-Link EAP access points that run **standalone**, without an Omada controller, are read
**over SNMP**, each EAP on its own. EAPs managed by a controller (software, OC200/OC300,
or a router with one built in) are better added as [TP-Link Omada](TP-Link-Omada): that
gives signal and band too.

**Confirmed** on an EAP670 (firmware 1.3.13) in Home Assistant: presence, the right AP,
and client counts matching the EAP's own list. Other models are likely to have the same
table; reports welcome in the
[Omada discussion](https://github.com/darek-margas/wifi-association-presence/discussions/4).

| | |
|---|---|
| Clients | ✓ (their MACs) |
| SSID, band, signal, connected time | — (the EAP's client table has none of them) |
| AP name, model | ✓ (system name; model from the system description) |
| Firmware, uptime, CPU, memory, location | — |
| Instant arrivals | — |
| [Fast departure](Troubleshooting#fast-departure) | — (polled only, no leave reports; departures follow the grace period) |

So it does presence and which AP a device is on; the signal and coverage sensors stay
empty for devices on these EAPs. A phone that walks out of range stays in the EAP's list
for a few minutes before the grace period starts: see
[Departures take longer than the grace period](Troubleshooting#departures-take-longer-than-the-grace-period).

## Setup

1. **On the EAP** (its web UI, standalone mode): **Management → SNMP**, enable SNMP. For
   v2c set a read-only community (the *Get Community*); for v3, a user with
   authentication and privacy. Use v3 if the network isn't trusted: v2c sends the
   community unencrypted.
2. Update to 0.11.0 or later and restart.
3. On this integration's page: **Add access point** → **TP-Link EAP, standalone (SNMP)**
   → the EAP's address, SNMP version and the community or the v3 user and keys. One
   entry per EAP.

## How it reads

Once a minute it walks four values in TP-Link's part of the SNMP tree and the standard
system group:

| OID | What |
|---|---|
| `1.3.6.1.4.1.11863.10.1.1.1.0` | the number of connected clients |
| `1.3.6.1.4.1.11863.10.1.1.2.1.2.<n>` | each client's MAC, as text |
| `1.3.6.1.2.1.1.5.0` | system name |
| `1.3.6.1.2.1.1.1.0` | system description (`Linux EAP670 ...`: the model) |

The EAP's SSH command line can't list clients (even after `enable`), so SNMP is the
only way without a controller.

## Help test it

Install the beta, add your EAPs, then check:

- the tracked devices show home and on the right EAP;
- the number of clients matches the EAP's own client list (its web UI);
- your EAP model and firmware.

Report in the [Omada discussion](https://github.com/darek-margas/wifi-association-presence/discussions/4).
If it fails with *no TP-Link EAP client table*, your model or firmware doesn't have this
table: please attach a report (**Collect access point report** → SNMP, then Download diagnostics).

## Problems

| Symptom | What to check |
|---|---|
| `No SNMP response received before timeout` | SNMP isn't enabled on the EAP, the address or port is wrong, or the community is wrong (v2c gets no answer at all with a wrong community). |
| `SNMPv3 user or keys rejected` | The v3 user, keys or algorithms don't match the EAP's. |
| `no TP-Link EAP client table ... on this device` | Another model or firmware without this table; a report helps add it. |
| `the EAP counts N client(s) but its client table gave no readable MAC` | The table didn't answer, or holds MACs in a form not known yet. The devices stay home within the grace period meanwhile. If it repeats, attach a report. |
