# Programmer & debugger hardware

The [Atmel-ICE](http://www.atmel.com/webdoc/atmelice/index.html) is currently identified as the most suitable programmer and debugger for the pico-tracker. Available from [Farnell](http://uk.farnell.com/atmel/atatmel-ice-basic/debugger-atmel-arm-avr-basic-kit/dp/2407172?selectedCategoryId=&exaMfpn=true&categoryId=&searchRef=SearchLookAhead&searchView=table&iscrfnonsku=false) and [RS](http://uk.rs-online.com/web/p/products/8112283/?grossPrice=Y&cm_mmc=UK-PLA-_-google-_-PLA_UK_EN_Semiconductors-_-Semiconductor_Development_Kits&mkwid=sLOv24dMp_dc|pcrid|88057061283|pkw||pmt||prd|8112283&gclid=Cj0KEQjw4827BRDJvpbVuKvx-rIBEiQA2_CzsI-0A72fRkTHMCsTBl2-SNxlsZmTw9Fv06SJgQIbuW4aAvgy8P8HAQ).

The pico-tracker requires a custom connection to the programmer. The 6 pin 100mil berg-type header shell terminating the supplied ICE cable can be rewired to simplify connection of the pico-tracker U$74 pads to the Atmel-ICE SAM connector.

| U$74	| Signal        | SAM | Note |
|-------|---------------|-----|---------|
| 1	| GND		| 3   |
| 2	| EXTRESET	| 10 | splice new pin into cable (yellow sleeve)
| 3	| 1.8V out	| 1   |
| 4	| SWDIO		| 2   |
| 5	| SWDCLK	| 4   |
|       |               | 6   | leave disconnected (blue sleeve)
|       |               | 9   | leave disconnected (blue sleeve)

Table - re-wiring of the Atmel-ICE 6 pin connector for pico-tracker compatibility

![Repurposed 6 pin connector](ICE-cntr.jpg)

## Atmel-ICE software
Atmel supply their Atmel-studio currently version 7 as their supporting software. This only runs on Windows. Additionally the software mainly expects that the firmware has been developed in this IDE, it provides little  support for externally developed source-code like the pico-tracker firmware.

## Background
pico-tracker uses the [Atmel SAM D20](http://www.atmel.com/microsite/samd/) microcontroller, an ARM cortex M0 based device.

The programming device primarily needs to support:
* SWD (Serial Wire Debugger) interface
* A device voltage of 1.8v (the pico-tracker's internal supply voltage)

The ARM core doesn't support the simple ISP (In-system Programming) compatible programmers familiar to users of Arduino microcontrollers.

The pico tracker documentation references the [blackmagic debug probe](https://github.com/bristol-seds/pico-tracker/blob/master/firmware/README-samd20-gcc-blackmagic.md). This is primarily firmware, it has native hardware but this has [very limited availability](http://1bitsquared.com/products/black-magic-probe) V2 of the hardware is required to support our target voltage. There may be some potential to use this as a low cost programmer debugger by using the firmware on a more general hardware platform. eg [STM32F103C8T6 Cortex-M3 Minimum System Development Board](http://www.ebay.co.uk/itm/STM32F103C8T6-Cortex-M3-Minimum-System-Development-Board-For-Arduino-NEW-TE435-/272234478549?hash=item3f62707bd5:g:DLMAAOSwSWJXQq0~) but this will need further investigation and probably a lot more work on the interfacing and setup.


