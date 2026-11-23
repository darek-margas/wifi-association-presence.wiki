**Wi-Fi Association Presence** is a Home Assistant integration that tells who is home from
your Wi-Fi access points' own lists of connected clients. A phone that sleeps stays
connected, so presence doesn't flap the way ping or ARP based trackers do, and each
access point's area tells you which room someone is in.

The [README](https://github.com/darek-margas/wifi-association-presence#readme) has the
overview, installation, setup and the per-type notes. This wiki has the guides that are
too long for it.

## Access points

How each type is set up, what it reads and what to check:

- [UniFi](UniFi): through the UniFi Network controller, with a local account.
- [OpenWrt](OpenWrt): over SSH, from hostapd on ubus.
- [D-Link DAP](D-Link-DAP): over the SSH console.
- [MikroTik RouterOS](MikroTik-RouterOS): over SSH, and CAPsMAN with one
  access point per CAP.
- [Cisco Catalyst 9800](Cisco-Catalyst-9800): lightweight Cisco APs through their
  controller, over SSH or SNMP.
- [TP-Link Omada](TP-Link-Omada): through the Omada controller, with a local account
  (experimental).
- [TP-Link EAP, standalone](TP-Link-EAP): EAPs without a controller, over SNMP.

## Cars

- [Parking spots](Parking-spots) (beta): a sensor over each parking space keeps a sleeping
  car home and says which spot it's in. With the ESP32 and ultrasonic sensor we use.

## Help

- [Troubleshooting](Troubleshooting): what the error messages mean and what to check.
- [Discussions](https://github.com/darek-margas/wifi-association-presence/discussions): one per type of access point, with news, betas to test and
  questions: [UniFi](https://github.com/darek-margas/wifi-association-presence/discussions/13), [OpenWrt](https://github.com/darek-margas/wifi-association-presence/discussions/14), [MikroTik](https://github.com/darek-margas/wifi-association-presence/discussions/9),
  [Cisco](https://github.com/darek-margas/wifi-association-presence/discussions/5), and [TP-Link Omada](https://github.com/darek-margas/wifi-association-presence/discussions/4) (experimental, testers wanted).

## Elsewhere

- [Supported access points](https://github.com/darek-margas/wifi-association-presence#supported-access-points)
  and [what each type reports](https://github.com/darek-margas/wifi-association-presence#what-each-type-reports)
- [Help add your access point](https://github.com/darek-margas/wifi-association-presence#help-add-your-access-point):
  collecting a report for a model that isn't supported yet
- [Coverage dashboard](https://github.com/darek-margas/wifi-association-presence/blob/main/docs/coverage-dashboard.md)
- [Roadmap](https://github.com/darek-margas/wifi-association-presence#roadmap)
- The access point drivers are a separate library,
  [wifi-ap-associations](https://github.com/darek-margas/wifi-ap-associations), usable
  without Home Assistant.
- [Issues](https://github.com/darek-margas/wifi-association-presence/issues): bugs,
  questions and new access point models.

## Contributing

- [Writing a driver](https://github.com/darek-margas/wifi-ap-associations/wiki/Writing-a-driver),
  in the library's wiki: the driver interface, controller drivers, testing against a
  report and releasing.
- [Adding a driver](https://github.com/darek-margas/wifi-association-presence#adding-a-driver):
  what a new driver needs in this integration (labels, data sources).
