# Community Add-on to the Adafruit_nRF52_Arduino Board Support Package

## What is it?

The **Community Add-on nRF52 Board Support Package** is an extension to Adafruit's nRF52 Arduino Core.

## Why do we need it?

The Adafruit nRF52 Board support package only includes Adafruit's boards.  Although the bootloader repository has several more boards included, for the simple reason that they won't support boards they don't have, they will not add any boards from the community.  This Board Support Package is a clone of Adafruit's BSP and will be kept up to date on releases. It however includes 3rd party boards and 3rd party tools that are not included in Adafruit's nRF52 Core.

## Boards

| Maker    | Board | 
| ----     | ----  |
| Adafruit | [Adafruit Feather nRF52 Bluefruit LE - nRF52832](https://www.adafruit.com/product/3406) |
| Adafruit | [Adafruit Feather nRF52840 Express](https://www.adafruit.com/product/4062)|
| jpconstantineau | [BlueMicro840](http://nrf52.jpconstantineau.com/docs/bluemicro840_v1) |
| jpconstantineau | [BlueMacro840](http://nrf52.jpconstantineau.com/docs/bluemacro840_v1) |
| Nordic   | [nRF52840 DK (PCA10056)](https://www.nordicsemi.com/Software-and-Tools/Development-Kits/nRF52840-DK) |
| Nordic   | [nRF52840 Dongle (PCA10059)](https://www.nordicsemi.com/Software-and-tools/Development-Kits/nRF52840-Dongle)|
| Nice Keyboards| [nice!nano](https://docs.nicekeyboards.com/#/nice!nano/) |



## Tools

The following additional tools are included:

* Flash Bootloader using a Black Magic Probe
* Unlock and Erase using a Black Magic Probe
* Unlock using a Segger J-Link
