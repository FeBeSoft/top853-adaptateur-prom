[Français](reglages.md) | **English**

# Switch settings

Board v1-01R0. Each row gives the positions to set to ON; all the others stay OFF. The 22 settings were checked by calculation against the PCB connections. The board is being manufactured and nothing has been measured yet.

Only one switch may be closed for any given socket contact. Two closed switches on the same contact can short a supply.

## The 22 parts

The "Pin 1" column gives the ZIF socket (J3) contact that takes pin 1 of the chip.

| Part | Organisation | Package | Pin 1 | SW1 | SW2 | SW3 | SW4 | SW5 |
|---|---|---|---|---|---|---|---|---|
| 82S123 | 32 x 8 | DIP-16 0.3" | 13 | 4, 6, 8 | - | 2, 5, 8 | - | - |
| 82S129 | 256 x 4 | DIP-16 0.3" | 6 | 1, 3 | 3, 5 | 6 | 2, 3, 6 | 2, 4 |
| 82S131 | 512 x 4 | DIP-16 0.3" | 6 | 1, 3 | 3, 8 | 6 | 2, 3, 6 | 2, 4 |
| 82S135 | 256 x 8 | DIP-20 0.3" | 6 | 2, 3, 5, 7 | 1, 7 | 1, 5, 8 | 1, 4, 8 | 2, 4 |
| 82S137 | 1024 x 4 | DIP-18 0.3" | 6 | 1, 3, 6 | 3, 8 | 3, 6 | 2, 3, 7 | 2, 4 |
| 82S141 | 512 x 8 | DIP-24 0.6" | 3 | 1, 3, 5 | 3, 4 | 3, 8 | 1, 4, 5 | 1, 5 |
| 82S147 | 512 x 8 | DIP-20 0.3" | 6 | 2, 3, 5, 7 | 2, 8 | 1, 5, 8 | 1, 4, 7 | 2, 4 |
| 82S181 | 1024 x 8 | DIP-24 0.6" | 3 | 1, 3, 5 | 3, 4 | 3, 8 | 1, 4, 5 | 1, 5 |
| 82S185 | 2048 x 4 | DIP-18 0.3" | 6 | 1, 3, 6 | 3, 8 | 3, 7 | 2, 3, 7 | 2, 4 |
| 82S191 | 2048 x 8 | DIP-24 0.6" | 3 | 1, 3, 5 | 3, 4 | 3, 8 | 1, 4, 5 | 1, 7 |
| 82S195 | 4096 x 4 | DIP-20 0.3" | 6 | 2, 3, 5, 7 | 1, 8 | 1, 4, 7 | 2, 3, 7 | 2, 4 |
| 82S321 | 4096 x 8 | DIP-24 0.6" | 3 | 1, 3, 5 | 3, 8 | 3, 8 | 1, 4, 5 | 1, 7 |
| 82S641 | 8192 x 8 | DIP-24 0.6" | 3 | 1, 3, 5 | 3, 8 | 3, 8 | 1, 4, 7 | 1, 7 |
| CY7C261 | 8192 x 8 | DIP-24 0.3" | 3 | 1, 3, 5 | 3, 8 | 3, 8 | 1, 4, 7 | 1, 7 |
| CY7C263 | 8192 x 8 | DIP-24 0.3" | 3 | 1, 3, 5 | 3, 8 | 3, 8 | 1, 4, 7 | 1, 7 |
| CY7C264 | 8192 x 8 | DIP-24 0.6" | 3 | 1, 3, 5 | 3, 8 | 3, 8 | 1, 4, 7 | 1, 7 |
| CY7C291 | 2048 x 8 | DIP-24 0.3" | 3 | 1, 3, 5 | 3, 4 | 3, 8 | 1, 4, 5 | 1, 7 |
| 2516 | 2048 x 8 | DIP-24 0.6" | 3 | 1, 3, 5 | 3, 7 | 3, 8 | 1, 4, 6 | 1, 4 |
| 2532 | 4096 x 8 | DIP-24 0.6" | 3 | 1, 3, 5 | 3, 7 | 3, 8 | 1, 4, 8 | 1, 4 |
| 2564 | 8192 x 8 | DIP-28 0.6" | 1 | 1, 3, 5 | 3, 7 | 3, 8 | 1, 4, 8 | 1, 8 |
| 2708 | 1024 x 8 | DIP-24 0.6" | 3 | 1, 3, 5 | 3, 6 | 3, 8 | 1, 4, 6 | 1, 6 |
| TMS2716 | 2048 x 8 | DIP-24 0.6" | 3 | 1, 3, 5 | 3, 6 | 3, 8 | 1, 4, 6 | 3, 6 |

## 2708 and TMS2716 power sequence

These two parts need +12 V and -5 V, and the -5 V must be there before the other voltages. The board makes it from the 12 V, so it comes up slightly late. SW2 no. 6 is what gives the right order.

1. With everything unplugged, set JP1 to PROG and set the switches, except SW2 no. 6, which stays OFF. Insert the chip.
2. Connect 12 V to J2 and measure the -5 V between contacts 35 and 2: it must be between -4.75 and -5.25 V.
3. Set SW2 no. 6 to ON and start the read.
4. Wait until the programmer has switched off the +5 V, set SW2 no. 6 back to OFF, unplug J2 and remove the chip.
5. Set SW5 no. 6 back to OFF.

A 2716 that runs on +5 V only uses the 2516 setting. With the TMS2716 setting, it would very probably be destroyed.

## What each switch does

"Contact" is the ZIF socket contact number, "Connected to" is the link made when the switch is ON.

| Position | Contact | Connected to |
|---|---|---|
| SW1 no. 1 | 30 | D6 |
| SW1 no. 2 | 30 | GND |
| SW1 no. 3 | 28 | D4 |
| SW1 no. 4 | 28 | +5 V |
| SW1 no. 5 | 27 | D3 |
| SW1 no. 6 | 27 | GND |
| SW1 no. 7 | 26 | D7 |
| SW1 no. 8 | 26 | A7 |
| SW2 no. 1 | 31 | GND |
| SW2 no. 2 | 31 | A10 |
| SW2 no. 3 | 31 | D7 |
| SW2 no. 4 | 33 | +5 V |
| SW2 no. 5 | 33 | GND |
| SW2 no. 6 | 33 | +12 V |
| SW2 no. 7 | 33 | A10 |
| SW2 no. 8 | 33 | A11 |
| SW3 no. 1 | 15 | GND |
| SW3 no. 2 | 15 | D3 |
| SW3 no. 3 | 14 | GND |
| SW3 no. 4 | 14 | A8 |
| SW3 no. 5 | 14 | D6 |
| SW3 no. 6 | 13 | GND |
| SW3 no. 7 | 13 | A6 |
| SW3 no. 8 | 13 | D2 |
| SW4 no. 1 | 12 | D1 |
| SW4 no. 2 | 12 | A7 |
| SW4 no. 3 | 11 | A10 |
| SW4 no. 4 | 11 | D0 |
| SW4 no. 5 | 32 | +5 V |
| SW4 no. 6 | 32 | GND |
| SW4 no. 7 | 32 | A12 |
| SW4 no. 8 | 32 | A11 |
| SW5 no. 1 | 34 | GND |
| SW5 no. 2 | 34 | A9 |
| SW5 no. 3 | 34 | A10 |
| SW5 no. 4 | 35 | +5 V |
| SW5 no. 5 | 35 | GND |
| SW5 no. 6 | 35 | -5 V |
| SW5 no. 7 | 35 | A10 |
| SW5 no. 8 | 35 | A12 |
