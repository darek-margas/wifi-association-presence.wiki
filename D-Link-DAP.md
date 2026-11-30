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
| Instant arrivals | ✓ (SNMP traps, once the DAP's trap server is set) |
| [Fast departure](Troubleshooting#fast-departure) | ✓ (trap 20, a client left) |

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

## Instant arrivals (SNMP traps)

A DAP can't be followed over SSH (its CLI has no way to watch for changes), but it sends
an **SNMP trap** the moment a client joins or leaves. With a trap server set to Home
Assistant's address, a join makes the integration poll that DAP about 3 seconds later
(once the client's key handshake is done), so an arrival shows in seconds instead of up
to a minute. The poll still decides who is there; a lost trap only means the regular
poll catches the arrival.

**On the DAP** (web UI, **Advanced Settings → SNMP**; the exact place varies by model):

- SNMP **enabled**, **Trap Status: enabled**;
- **Trap Server IP**: Home Assistant's address;
- trap version and community: anything (the integration accepts v1 and v2c and doesn't
  check the community).

**In Home Assistant**: **Instant arrivals** on (the default, in **Configure**). Nothing
else; the integration listens on UDP port **162** for every DAP and takes traps only from
the addresses of the DAPs you added.

What the traps say, seen on a DAP-2610 and checked against its log to the second:

| Trap | Meaning | Used for |
|---|---|---|
| enterprise `1.3.6.1.4.1.171.10.37.<model>.5.7.2`, specific **14** | a client associated | a poll 3 s later |
| same enterprise, specific **20** | a client left (deauthenticated, disassociated, aged out) | [fast departure](Troubleshooting#fast-departure), if on |

They name the access point (its MAC), not the client, which is all that's needed: the
poll finds out who joined.

### Port 162 on your installation

The DAP always sends to UDP port 162, which needs root to open. Where that is fine:

| Installation | What to do |
|---|---|
| **Home Assistant OS** | Nothing: Home Assistant runs with the host's network as root. |
| **Supervised** | Nothing, unless something on the Debian host already uses UDP 162 (e.g. `snmptrapd`): `sudo ss -lunp \| grep :162` shows it. Stop it, or forward the traps (below). |
| **Container** | With `network_mode: host` (the recommended setup): nothing. Without it, publish the port, `-p 162:162/udp` (in Compose: `ports: ["162:162/udp"]`). |
| **Core** (Python venv, not root) | Port 162 can't be opened by a normal user. Set **SNMP trap port** in **Configure** to e.g. `1162` and forward 162 to it on the host: `sudo iptables -t nat -A PREROUTING -p udp --dport 162 -j REDIRECT --to-ports 1162` (or allow low ports: `sudo sysctl net.ipv4.ip_unprivileged_port_start=162`). |

A firewall on the Home Assistant host must let UDP 162 in from the DAPs. If the port
can't be opened, the log says once: *Instant arrivals for … paused (cannot listen for
SNMP traps on UDP port 162: …)*; polling goes on as usual.

### Seeing the traps

With debug logging on (the integration's page → **Enable debug logging**), every trap
received is logged in full, from any sender, with its enterprise, trap number and
variables:

```
SNMP trap: 192.0.2.31 SNMPv1 community 'dmpublic' enterprise 1.3.6.1.4.1.171.10.37.59.5.7.2 generic 6 specific 14; 1.3.6.1.4.1.171.10.37.59.2.1.1.1.1.5 = f4:8c:eb:00:00:01
192.0.2.31: trap 14, a client joined: polling in 3 s
```

So a model that sends other numbers can be checked from the log; please open an issue
with those lines if your DAP's joins don't trigger a poll.

### Why not syslog

The DAP's syslog (**Wireless Activity**) names the client, but it sends one line about
every 21 seconds from a queue, so a join arrives 20-70 s late, and it drops lines when
busy. Traps arrive within the same second.

## Restart button (0.14.0)

The AP's device page has a **Restart** button (under Configuration). It logs in to the AP's web interface with the same username and password as the console, and presses the web interface's own Restart.

It doesn't use the console because the console can't do it: on a DAP-2610 with firmware v2.06, `reboot` prints `sh: can't open '/dev/null': Permission denied` and the AP stays up, whether sent by the integration or typed in an SSH session. SNMP's restart object (`deviceRestart` in D-Link's MIB) takes the value and ignores it too.

What it needs: the web interface reachable from Home Assistant over HTTP on port 80. If **Limit Administrator** is on, Home Assistant's address must be allowed.

If it fails, the dialog says why, and the log has `Restarting access point <name> failed: <reason>`.

Confirmed on a DAP-2610 (firmware v2.06): back in about 35 seconds, uptime reset. Confirmed on a DAP-3662 (firmware v2.01): web interface back in about 20 seconds, uptime reset.

The two models' pages differ, and other DAP models may differ again. The DAP-3662 failed with "web login rejected" until 0.14.0b4 (it only salts its login page for a session cookie like its own page's), and in b4 with "auth_key cookie has no counter" (it keys that cookie with the password, the DAP-2610 with a hash of it). If yours fails, open an issue with the log line, the model and the firmware. The login page (`http://<AP>/login.php`, no password needed to open it) is useful too: it holds the script the browser runs.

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
| Instant arrivals paused: `cannot listen for SNMP traps on UDP port 162: Address in use` | Something else on the host listens on UDP 162; see [Port 162](#port-162-on-your-installation). |
| `… Permission denied` | Home Assistant doesn't run as root (Core): use another port and forward 162 to it. |
| Joins don't poll | Trap server IP on the DAP; debug logging shows whether traps arrive and with which numbers. |
