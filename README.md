# ha-blueprints

Collection of Home Assistant Blueprints to assist in automation

## Sonoff SWV irrigation scheduler

[![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fsteve-hodgkiss%2Fha-blueprints%2Fblob%2Fmain%2Fsonoff-swv-irrigation.yaml)

Waters with a [Sonoff Zigbee Smart Water Valve](https://sonoff.tech/en-uk/products/sonoff-zigbee-smart-water-valve) through Zigbee2MQTT, using the valve's own cyclic timed irrigation.

- Runs once a day at the time you choose.
- A different number of cycles a day for each month.
- Skips watering below a low temperature, and adds extra cycles above a high one.

The Home Assistant device name has to match the valve's friendly name in Zigbee2MQTT, as the blueprint builds the MQTT topic from it.

## Freeview SD > HD channel switcher for London

Uses a media_player mapped to a TV to detect which channel is currently active.
If there is a better HD channel then automatically change to it.
Blueprint has Freeview channel mapping for London

| SD | HD | Channel |
|---|-----|---------|
| 1 | 101 | BBC One → BBC One HD |
| 2 | 102 | BBC Two → BBC Two HD |
| 3 | 103 | ITV → ITV HD |
| 4 | 104 | Channel 4 → C4 HD |
| 5 | 105 | Channel 5 → 5 HD |
| 9 | 106 | BBC Four → BBC Four HD |
| 201 | 203 | CBBC → CBBC HD |
| 202 | 204 | CBeebies → CBeebies HD |
