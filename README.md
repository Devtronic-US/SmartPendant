# Devtronic SmartPendant

A touchscreen pendant with a handwheel for **grblHAL** CNC machines. It lets you jog, probe, run programs from an SD card and generate G-code from scripts without a PC, and makes everyday work at the machine more convenient.

**[Buy assembled (US)](https://devtronic.square.site/)** · **[Firmware](https://github.com/nickshl/SmartPendant)** · **[Latest firmware release](https://github.com/nickshl/SmartPendant/releases/latest)** · **[Support the project](#support)**

This repository holds the **hardware**: PCB files, BOM, schematic and the 3D printed case. The firmware, its features and setup instructions are in [nickshl/SmartPendant](https://github.com/nickshl/SmartPendant). The matching controller board is [Devtronic CNC Controller](https://github.com/Devtronic-US/CNC-Controller).

![Image](Media/Devtronic_SmartPendant_1.png "Devtronic SmartPendant")
![Image](Media/Devtronic_SmartPendant_2.png "Devtronic SmartPendant")

# Case versions

Versions with "Raft" in the name have a solid first layer, and all openings have to be opened with a knife.
This gives a more uniform surface. For the front part, it is recommended to turn on tree support for the encoder opening.

The cable relief should be printed with TPU. After printing, the groove has to be opened by cutting and pulling the material.
The cable relief is designed for a 4 mm cable. If your cable is different, generate a new one: the function CableReliefCircular(X) accepts the cable diameter in mm.

# Firmware

Source code and ready to load firmware are in **https://github.com/nickshl/SmartPendant**.

The latest firmware HEX and BIN files are attached to the [latest release](https://github.com/nickshl/SmartPendant/releases/latest). Flashing instructions are in the [firmware README](https://github.com/nickshl/SmartPendant#precompiled-firmware).

# PCB files

Files for PCB version 1.5a are in the [PCB](PCB) folder: Gerber, BOM and Pick and Place files, as well as EasyEDA schematic and PCB json files.

# Parts

To make this project yourself, you will need these essential parts:

* [WeAct BlackPill F411 8M HSE:](https://s.click.aliexpress.com/e/_DC6TlGd)
Note: 25M will work too, but may have problems entering the bootloader with the BOOT button. In this case try to heat up the MCU with a hair dryer before trying to enter bootloader mode. If the board is programmed, bootloader mode can be accessed by holding the MPG button during power cycle.

* One of these displays:
  [3.5" Display with touchscreen based on ILI9488 LCD controller and FT6236 touch controller](https://www.aliexpress.us/item/3256804935586911.html) - select option ILI9488 FT6236
  [3.5" Display with touchscreen based on ILI9488 LCD controller and FT6236 touch controller](https://www.aliexpress.us/item/3256801122874433.html) - select option ILI9488 FT6236 or IPS ILI9488 FT6236 (in my opinion regular looks better)
  [3.5" Display with touchscreen based on ILI9488 LCD controller and FT6236 touch controller](https://www.aliexpress.us/item/3256803764398718.html) - select option ILI9488 FT6236 or IPS ILI9488 FT6236 (in my opinion regular looks better)

* [60 mm 6 pin 100 PPR handwheel](https://s.click.aliexpress.com/e/_DCFuJHr)

* [5x5x1.5mm Momentary Panel PCB Surface Mounted Devices SMT Mount 4 Pins Push Button SPST Tactile Tact Switch](https://s.click.aliexpress.com/e/_c3amv5Ub)

* [805 SMD LEDs: green, yellow, red and blue](https://s.click.aliexpress.com/e/_c3RvuM13)

# Case

![Image](Media/Devtronic_SmartPendant_Case.png "Devtronic SmartPendant Case")

The [3D_Print](3D_Print) folder of this repo contains the 3D files (OpenSCAD and STLs) of the case.

## Dimensions

**160** mm x **65** mm x **20** mm (55 mm with handwheel and handle)
Approx. 6-3/8" x 2-5/8" x 3/4"

# Schematic

Schematic version 1.6:
![Image](Media/Schematic_Smart_Pendant_v1_6.png "Devtronic SmartPendant Schematic")

Schematic version 1.3:
![Image](Media/Schematic_Smart_Pendant_v1_3.png "Devtronic SmartPendant Schematic")

Schematic version 1.1:
![Image](Media/Schematic_Smart_Pendant_v1_1.png "Devtronic SmartPendant Schematic")

# Off the shelf version

It is possible to assemble the pendant from off the shelf components, with a lot of soldering, by using this display:

[3.5-inch TFT LCD Module Serial Port SPI Drive ILI9488 with capacitive Touch RGB320 * 480](https://www.aliexpress.us/item/3256804935586911.html)

The file SmartPendant_off-the-shelf.scad has the code to generate the case that was used during the prototype stage.

# Assembly instructions videos

English:

[![English](https://img.youtube.com/vi/WytGEaL6THc/0.jpg)](https://youtu.be/WytGEaL6THc)

Russian:

[![Russian](https://img.youtube.com/vi/hrBeEUsN1O0/0.jpg)](https://youtu.be/hrBeEUsN1O0)

# Support

The SmartPendant firmware is open source, and these hardware files are free for personal use. If you like what I do and want to support my effort, you can do it using these links:

* [GitHub Sponsors](https://github.com/sponsors/nickshl)
* [Buy Me a Coffee](https://www.buymeacoffee.com/nickshl)
* [PayPal](https://paypal.me/nickshl)

# License

The hardware files in this repository are licensed under **[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)**, see [LICENSE](LICENSE). You are welcome to build a pendant for yourself, change the design and share your changes under the same license, but not to sell boards or pendants made from these files. The firmware is open source under its own license in [nickshl/SmartPendant](https://github.com/nickshl/SmartPendant).

Want to manufacture the pendant for sale? Contact me through the contact form in the [store](https://devtronic.square.site/). I can also provide a version of the board that doesn't need the BlackPill module.
