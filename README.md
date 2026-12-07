# py-sma-modbus

<!-- links:start -->
[![Support me on Ko-fi](https://malura.de/assets/badge/kofi.svg)](https://malura.de/go/kofi?ref=py-sma-modbus)
[![Check out my page](https://malura.de/assets/badge/malura.svg)](https://malura.de/go/site?ref=py-sma-modbus)
[![Join the Discord](https://malura.de/assets/badge/discord.svg)](https://malura.de/go/discord?ref=py-sma-modbus)
<!-- links:end -->

## Installation

```sh
git clone git@github.com:maluramichael/py-sma-modbus.git
cd py-sma-modbus
pip install -r requirements.txt
```

Bugs, questions, ideas: come to the [Discord](https://malura.de/go/discord?ref=py-sma-modbus).

## Usage

```sh
usage: main.py [-h] [-d] [-i INTERVAL] -a ADDRESS -p PORT -u UNIT
               [-t {tripower,sbstorage,sbxx-1av-41}]
               registers [registers ...]

Gather data of your sma inverter

positional arguments:
  registers             list of register numbers

optional arguments:
  -h, --help            show this help message and exit
  -d, --daemon          keep polling
  -i INTERVAL, --interval INTERVAL
                        time between polls
  -a ADDRESS, --address ADDRESS
                        modbus ip
  -p PORT, --port PORT  modbus port
  -u UNIT, --unit UNIT  modbus unit
  -t {tripower,sbstorage,sbxx-1av-41}, --type {tripower,sbstorage,sbxx-1av-41}
                        inverter type (default: tripower)
```

The registers differ per inverter model. `tools/registers_html_to_code.py` converts the
Modbus register listing of an SMA device (HTML from the SMA download page, section
"Background Knowledge") into the code for a new inverter type.

## Examples

```sh
$ python main.py -i10 -a"192.168.178.46" -p502 -u3 30775
Namespace(address='192.168.178.46', daemon=False, interval=10, port=502, registers=[30775], unit=3)
30775 GridMs.TotW (Leistung) added
30775 GridMs.TotW (Leistung) => 4186
```

```sh
$ python main.py -d -i1 -a"192.168.178.46" -p502 -u3 30775
Namespace(address='192.168.178.46', daemon=True, interval=1, port=502, registers=[30775], unit=3)
30775 GridMs.TotW (Leistung) added
30775 GridMs.TotW (Leistung) => 4193
30775 GridMs.TotW (Leistung) => 4194
30775 GridMs.TotW (Leistung) => 4194
30775 GridMs.TotW (Leistung) => 4193
30775 GridMs.TotW (Leistung) => 4194
30775 GridMs.TotW (Leistung) => 4190
```

```sh
$ python main.py -d -i5 -a"192.168.178.46" -p502 -u3 30775 30529
Namespace(address='192.168.178.46', daemon=True, interval=5, port=502, registers=[30775, 30529], unit=3)
30775 GridMs.TotW (Leistung) added
30529 Metering.TotWhOut (Gesamtertrag Wh) added
30529 Metering.TotWhOut (Gesamtertrag Wh) => 2410952
30775 GridMs.TotW (Leistung) => 4190
30529 Metering.TotWhOut (Gesamtertrag Wh) => 2410958
30775 GridMs.TotW (Leistung) => 4186
30529 Metering.TotWhOut (Gesamtertrag Wh) => 2410964
30775 GridMs.TotW (Leistung) => 4189
```
