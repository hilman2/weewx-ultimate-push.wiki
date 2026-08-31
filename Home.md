# weewx-ultimate-push

A WeeWX driver for more than one weather station at once.

It started with hardware that pushes its readings instead of waiting to be polled. Six
protocols share one port, an upload is recognised by what is in it, and roughly 900 raw
field names are mapped.

It also runs the drivers WeeWX ships with. A Vantage on a serial port and an Ecowitt
gateway on the network are one station in one database, rather than two WeeWX
instances.

New here? [Installation](Installation) is twenty lines and ends with a working
station.

The wiki is in three parts. **Using it** is for running a station. **How it works** is
for understanding the machine behind it. **Development** is for changing it.

## Using it

- **[Installation](Installation)** — install, point the hardware at it, start
- **[Hardware](Hardware)** — every device that uploads, and what it takes to reach it
- **[Web interface](Web-interface)** — see what a station sends, and place a field without a restart
- **[Stations](Stations)** — setting one up, roles, and column ownership
- **[Several stations](Several-stations)** — growing the file, and saying which reading comes from which station
- **[Hosted hardware](Hosted-hardware)** — a Vantage or a USB console beside the stations that upload
- **[Sensors this driver asks](Polled-sources)** — a PurpleAir and anything else with a local API
- **[Database columns](Database-columns)** — which columns a station needs, and how to add them
- **[Configuration](Configuration)** — every option, with worked examples
- **[Diagnostics](Diagnostics)** — one command that answers most questions
- **[Troubleshooting](Troubleshooting)** — symptoms and what they mean
- **[Keeping strangers out](Security)** — path, token, addresses, TLS
- **[Reporting a new sensor](New-sensors)** — exactly what to send

## One page per protocol

Setting each kind up by hand, with everything that is only its own.

- **[Acurite](Protocol-Acurite)**
- **[Davis AirLink](Protocol-Airlink)**
- **[Ambient](Protocol-Ambient)**
- **[Ambient Weather (ambientweather.net)](Protocol-Ambient-cloud)** — the same hardware read back from the account it uploads to
- **[Ecowitt](Protocol-Ecowitt)**
- **[Ecowitt gateway API](Protocol-Ecowitt-gateway)** — the same hardware asked rather than pointed, with nothing set on the console
- **[Home Assistant](Protocol-Homeassistant)** — anything Home Assistant can read
- **[Lacrosse](Protocol-Lacrosse)**
- **[PurpleAir](Protocol-Purpleair)**
- **[rtl_433](Protocol-Rtl433.md)** — cheap radio sensors, with an RTL-SDR stick
- **[Weatherflow](Protocol-Weatherflow)**
- **[Wunderground](Protocol-Wunderground)**

## One page per driver this machine can read

Generated from the drivers installed here, so they cannot describe a version nobody has.

- **[AcuRite](Driver-AcuRite)**
- **[CC3000](Driver-CC3000.md)**
- **[FineOffsetUSB](Driver-FineOffsetUSB)**
- **[Simulator](Driver-Simulator)**
- **[TE923](Driver-TE923.md)**
- **[Ultimeter](Driver-Ultimeter)**
- **[Vantage](Driver-Vantage)**
- **[WMR100](Driver-WMR100.md)**
- **[WMR300](Driver-WMR300.md)**
- **[WMR9x8](Driver-WMR9x8.md)**
- **[WS1](Driver-WS1.md)**
- **[WS23xx](Driver-WS23xx.md)**
- **[WS28xx](Driver-WS28xx.md)**

## How it works

- **[Protocols](Protocols)** — what each protocol sends, and how they are told apart
- **[Field map](Field-map)** — from raw field to database column
- **[Ecowitt sensors](Ecowitt-sensors)** — every raw field the Ecowitt catalog knows, by sensor
- **[Unknown fields](Unknown-fields)** — what happens to a field the catalog misses
- **[Catalogs](Catalogs)** — where the field names come from, and who decided their places
- **[Architecture](Architecture)** — the modules, and why they are cut this way

## Development

- **[Contributing](Contributing)** — what helps, and what a pull request needs
- **[Conventions](Conventions)** — formatting, types, comments, documentation, commits
- **[Development](Development)** — the source, the tests, the tools, releasing

## Which page answers which question

| | |
|---|---|
| Will it read my hardware? | [Hardware](Hardware) for hardware that uploads, [Hosted hardware](Hosted-hardware) for hardware on a cable |
| How do I set up my particular hardware? | its own page, under the two lists below |
| Nothing arrives | [Troubleshooting](Troubleshooting) |
| A sensor is missing from my reports | [Troubleshooting](Troubleshooting), then [Field map](Field-map) |
| A reading is out by a factor | [Troubleshooting](Troubleshooting) |
| Where does `tf_ch1` go? | [Field map](Field-map), and [Ecowitt sensors](Ecowitt-sensors) for the full list |
| The driver says it cannot place a field | [Unknown fields](Unknown-fields), then [Reporting a new sensor](New-sensors) |
| I have a second console | [Several stations](Several-stations) |
| I have an air quality sensor | [Sensors this driver asks](Polled-sources) |
| I have cheap 433 MHz sensors | [rtl_433](Protocol-Rtl433.md) |
| My sensor is already in Home Assistant | [Home Assistant](Protocol-Homeassistant) |
| My Ambient console cannot be pointed here | [Ambient Weather (ambientweather.net)](Protocol-Ambient-cloud) |
| My station is on a cable, not the network | [Hosted hardware](Hosted-hardware) |
| A reading vanishes at the archive interval | [Database columns](Database-columns) |
| This port is on the internet | [Keeping strangers out](Security) |
