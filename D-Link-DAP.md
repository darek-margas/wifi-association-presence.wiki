**D-Link DAP** business access points are read over their SSH console. **Tested** on
the DAP-2610 (firmware v2.06,
[report](https://github.com/darek-margas/wifi-association-presence/blob/main/docs/ap-reports/dlink-dap-2610-v2.06.txt))
and DAP-3662; other DAP models with the same CLI likely work.

| | |
|---|---|
| Clients, SSID, band | ✓ (2.4 and 5 GHz) |
| Signal | **percent** (0-100), not dBm |
| Connected time | ✓ |
| System name, location, firmware, hardware, uptime, CPU, memory | ✓ |
| Model | not over the CLI: enter it in the access point's settings here |

## Setup

1. On the AP: **Maintenance → Administration → Console Settings**, turn the console on
   with protocol **SSH**.
2. Limit who may manage it: **Limit Administrator**, with Home Assistant's address.
3. **Add access point → D-Link DAP (SSH console)**: address, port 22, user (`admin` by
   default) and password. The AP only supports password login.
4. Optionally enter the **model** (e.g. DAP-2610): the CLI doesn't report it.
5. Put the access point in its area.

## How it reads

The console lists clients per radio, so each poll logs in and runs:

```
config wlan 0          # 2.4 GHz
get clientinfo
config wlan 1          # 5 GHz
get clientinfo
```

`get clientinfo` gives one block per client (MAC, SSID label, RSSI in percent, time
connected). Note that `set band` does not change what it lists; `config wlan` does, and
it's missing from the AP's own `help` but documented in D-Link's CLI manuals. SSID labels
such as "primary SSID" or "Multi-SSID index 2" are turned into the names with `get ssid`
and `get multi-ssid <n>`, and those names, like the system name, location, firmware and
hardware, are re-read hourly. Uptime, CPU and memory are read every poll.

These units only offer old SSH algorithms (`diffie-hellman-group14-sha1`,
`diffie-hellman-group1-sha1`, `ssh-rsa`, CBC ciphers). The driver allows them for D-Link
only; every other type uses current algorithms.

## Testing

```
pip install -U wifi-ap-associations
wifi-ap-probe --type dlink_dap_ssh --host <ap> --username admin
```

## Problems

| Symptom | What to check |
|---|---|
| Connection fails with an algorithm error from another SSH tool | Expected: these APs need the old algorithms above; the driver allows them. |
| `no CLI prompt within …` | The console didn't answer as expected. If it repeats, attach a report (Collect access point report → SSH, command list **D-Link DAP**) to an issue. |
| Signal in percent next to dBm from other types | DAP reports percent. The coverage sensors compare every type on the same 0-100 scale (-100 dBm is 0, -50 dBm is 100). |
| The AP's MAC is missing | `get macaddress` fails on the tested firmware; nothing depends on it. |
