From 0.13.0.

<img src="https://raw.githubusercontent.com/darek-margas/wifi-association-presence/main/docs/images/parking-spot-sensor.jpg" alt="Our parking spot sensor on the garage door opener's rail" width="300" align="right">

A parking spot keeps a car home while it sleeps off the Wi-Fi, and says which spot it is in. It reads Home Assistant entities, so any occupancy sensor works; below is the one we built.

## The sensor we use

- **ESP32-C3 Super Mini** and an **HC-SR04** ultrasonic sensor, in the ceiling about 3 m above the floor, one per spot.
- **Echo divider:** the HC-SR04's echo is 5 V. It goes through 10k on top and 20k to GND into GPIO3.
- **GPIO3, not GPIO2.** The box's original diagram uses GPIO2, a strapping pin of the C3: the divider's 20k to GND holds it low at power-up, which could upset boot. GPIO3 is the next pin on the same side.

<img src="https://raw.githubusercontent.com/darek-margas/wifi-association-presence/main/docs/images/parking-spot-wiring.svg?sanitize=true" alt="Wiring: 5V to Vcc, GND to Gnd, GPIO5 to Trig, Echo through 10 kOhm to GPIO3, 20 kOhm from GPIO3 to GND" width="640">

- **The box:** polle87's [Universal Distance Sensor for Home Assistant](https://makerworld.com/en/models/3368970) on MakerWorld. It isn't ours; its page lists the parts and has three lids (insert nuts, screws, or tape).
- **Bluetooth:** the same ESP32 scans the cars' adverts with one `ble_rssi` sensor per car. Cars advertise for the phone key even asleep, and listening doesn't disturb a Tesla BLE connection.

ESPHome config, ready to flash once your secrets are filled in: [examples/esphome/parking-spot.yaml](https://github.com/darek-margas/wifi-association-presence/blob/main/examples/esphome/parking-spot.yaml). Notes from ours:
- **The C3 shares one radio between Wi-Fi and Bluetooth.** The scan runs about 9 % of the time (interval 320 ms, window 30 ms). 211/120 took 57 % and Wi-Fi suffered.
- **Lower Wi-Fi power.** `output_power: 8.5dB`: the Super Mini's antenna layout made full power worse, not better.
- **It reads short.** Ours read 272 cm for a floor tape-measured at 280 cm, so the distance is scaled by 102.9 %. Measure yours and adjust.
- **Missed echoes:** a sloped windscreen loses some. The median of 5 pings ignores them.
- **Filters on Car Present:** it turns on 5 s after the distance drops (people walking underneath) and off after 30 s.
- **Wi-Fi range:** the ESP32 needs an access point within a few metres.

## Setup

1. **Enable the RSSI sensors.** In ESPHome they are diagnostic and disabled by default. Enable each car's RSSI sensor on the spot's ESP32.
2. **Mark the cars.** Reconfigure each car's tracked device and turn on **Car: placed by parking spots**. Its Wi-Fi MAC stays as it is; a car that never joins the Wi-Fi can be added by typing its Bluetooth MAC.
3. **Add the spot.** **Add parking spot** on the integration page:
   - **Occupancy sensor:** `binary_sensor.<name>_car_present`.
   - **Distance sensor:** `sensor.<name>_distance`. Optional, but without it a ladder or a bin counts as a car.
   - **Floor distance:** what Distance reads with the spot empty (280 for ours).
   - **Lowest car / Highest car:** the height band, 135–195 cm by default. A Model 3 is about 144 cm tall, a Model Y L about 167, a Model X 168.
   - **Weakest RSSI** (−85 dBm) and **RSSI margin** (6 dB): the strongest car must be above the first and beat the next one by the second.
   - **<car> RSSI:** that car's sensor on this spot's ESP32. Not needed with one car.
4. **Repeat** for each spot.
5. **Optional, for cars parked outside:** Reconfigure the car and set its **Presence sensor**: for a Tesla, the Present sensor of the Tesla BLE ESP32 that hears it outside. While it's on, the car is home and `outside` even asleep and off the Wi-Fi.
6. **Check the area.** The spot's device starts in the occupancy sensor's area. Move it if the cars should show another area.

## What you get

- **Tracker:** home while the car is in a spot, with `parking_spot`, the spot as `access_point`, and the spot's `area`, even when the car is off the Wi-Fi. With a presence sensor on, the same with the sensor's device and area.
- **Parking** (per car): `in_spot`, `outside` (home by Wi-Fi but in no spot), `away`, or `home` when a spot can't tell.
- **Occupant** (per spot): the car's name, `empty`, `other` or `unsure`.

A spot keeps the car it identified until it is empty. An open tailgate or a weak advert doesn't move it out.

From 0.14.0b3, a sensor that stops reporting (its ESP32 restarts, or Home Assistant does) is not a departure: the car stays home for the grace period, and a restart continues the visit with the same `arrived_at`. Before that version, a sleeping car turned away and arrived again each time.

## When it reads wrong

- **Occupant `other` with your car in the spot.** The height is outside the band: check the floor distance against the Distance sensor with the spot empty. A bonnet (about 200 cm from a 280 cm ceiling) is too low for the band. The spot waits for the roof, which normally comes within seconds as the car drives in.
- **Occupant `other`, height fine.** No car was heard above the weakest RSSI: the RSSI sensor is disabled, unavailable, or for the wrong MAC. In diagnostics, `parking.spots.<name>.cars_with_rssi` lists the cars that have one.
- **Occupant `unsure`.** Two cars are within the margin. It decides once one is clearly ahead; if it never does, move the ESP32 closer to the middle of the spot, or lower the margin.
- **A car `away` on the driveway.** It's asleep, off the Wi-Fi and in no spot. Give it a presence sensor (step 5).
- **A car `outside` that is in the garage.** The spot didn't identify it: see Occupant above.

Download diagnostics on the integration page shows what each spot sees (kind, car, height, settings) and where each car is placed.

## Tesla BLE Fleet

[Tesla BLE Fleet](https://github.com/darek-margas/tesla-ble-fleet) has the same parking logic, for Tesla owners who don't run this integration, and answers which car is outside, for the horn. Set up a spot in one of the two, not both, or the car gets two Parking sensors that disagree for a few minutes after it leaves.
