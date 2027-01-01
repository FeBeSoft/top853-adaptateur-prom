[Français](README.md) | **English**

# Bipolar PROM and vintage EPROM adapter for the TOP853

<p align="center">
  <img src="images/carte-v1-01R0.png" alt="Adapter circuit board, component side" width="800">
</p>

> **IN TESTING. Board v1-01R0 is being manufactured and has not been tested yet.** The settings were checked by calculation against the PCB connections. No chip has been read with this board so far.

The TOP853 programmer cannot read old bipolar PROMs, nor EPROMs such as the 2708. This adapter plugs into it and presents the chip as a 2764. Five DIP switch blocks route the pins for each part. It is for reading only, never for programming.

## Supported parts

| Family | Parts |
|---|---|
| Bipolar PROMs | 82S123, 82S129, 82S131, 82S135, 82S137, 82S141, 82S147, 82S181, 82S185, 82S191, 82S195, 82S321, 82S641 |
| CMOS PROMs | CY7C261, CY7C263, CY7C264, CY7C291 |
| EPROMs | 2516, 2532, 2564, 2708, TMS2716 |

The switch positions are in [docs/settings.en.md](docs/settings.en.md). Three documents are in French only, but their drawings and tables are easy to follow:

- the [PDF report](docs/adaptateur-prom.pdf), with one sheet and pinout per part
- the [interactive page](https://graveocraft.fe-be.fr/adaptateur-prom/), which shows the settings on a drawing. It also reorders the files you read, because the small PROMs come out with their data scrambled.
- the [wiring diagram and settings](docs/schema-de-cablage-et-reglages.pdf)

## Before you use it

- In TopWin6, select a 2764 and disable the device ID check, which can put about 12 V on a pin. In GravéoCraft, select the CAT28C64 until the 2764 is available there. Never start a write or an erase.
- For the 2708 and TMS2716, SW2 no. 6 (+12 V) is closed last and opened first. The full sequence is in the [settings](docs/settings.en.md#2708-and-tms2716-power-sequence).
- A 2716 that runs on +5 V only uses the 2516 setting, not the TMS2716 one.
- Nearly all parts return their ground current through a single switch, up to 175 mA. Check what your DIP switches can handle.
- If the TOP853 cannot supply enough current, set jumper JP1 to EXT to use the on-board regulator, fed with 12 V DC through J2.

## Building the board

100 x 75 mm, two layers, through-hole parts. The archive to send to the board house is in [gerber](gerber/). It holds the Gerber and drill files of the version sent to production on 1 January 2027.

The exact parts used for the prototype are in [docs/parts-list.en.csv](docs/parts-list.en.csv), also available as an [ODS spreadsheet](docs/parts-list.en.ods).

| Ref. | Qty | Part |
|---|---|---|
| R1 to R13 | 13 | 100 Ω, 1/4 W |
| R14 | 1 | 1 Ω, 1/4 W |
| R15 | 1 | 1.2 kΩ, 1/4 W |
| R16, R17 | 2 | 1.8 kΩ, 1/4 W |
| RS1 | 1 | Resistor network, 4 x 10 kΩ, bussed |
| RS2 | 1 | Resistor network, 5 x 10 kΩ, bussed |
| C1, C2, C3, C5, C11 | 5 | 100 nF, 5.08 mm pitch |
| C10 | 1 | 330 nF, 5.08 mm pitch |
| C9 | 1 | 470 pF ceramic |
| C4 | 1 | 22 µF, 16 V, radial electrolytic |
| C6 | 1 | 10 µF, 25 V, radial electrolytic |
| C7 | 1 | 100 µF, 16 V, radial electrolytic |
| C8 | 1 | 470 µF, 16 V, radial electrolytic |
| D1 | 1 | 1N5819 |
| L1 | 1 | 100 µH, radial |
| F1 | 1 | 200 mA resettable fuse, RXEF020 |
| IC1 | 1 | MC34063A in DIP-8, with socket |
| IC2 | 1 | 7805 in TO-220, with a small heatsink |
| J1, J4 | 2 | 20-pin male header, 2.54 mm pitch, mounted under the board |
| J2 | 1 | 2-way terminal block, 5.08 mm pitch |
| J3 | 1 | Universal 40-pin ZIF socket that accepts both narrow and wide packages |
| JP1, JP2 | 2 | 3-pin header and jumper, 2.54 mm pitch |
| SW1 to SW5 | 5 | 8-way DIP switch |

## Repository contents

- `altium/`: Altium Designer schematic, PCB and project
- `gerber/`: manufacturing archive
- `docs/`: PDF schematic, settings, parts list, report and interactive page

The links to personal libraries were removed from the Altium project file. All parts are still present in the schematic and the PCB.

The board can also be [ordered from its PCBWay page](https://www.pcbway.com/project/shareproject/%5BIN_TESTING%5D_TOP853_PROM_and_vintage_EPROM_adapter_6f4afd60.html). It is still in testing: if you order it now, you do so at your own risk.

## License and credits

Designed by Emmanuel FIRRE (FeBe) and released under [Creative Commons BY-NC-SA 4.0](LICENSE): you may share and adapt it if you credit the author, for non-commercial use, under the same license.

The idea of a single adapter for these memories comes from the [BPROM Read Adapter v0.2 by Team Europe](https://team-europe.blogspot.com/2022/06/bprom-read-adapter-v02-21in1.html). The wiring of this board is different.

Website: [graveocraft.fe-be.fr](https://graveocraft.fe-be.fr) - Contact: graveocraft@fe-be.fr
