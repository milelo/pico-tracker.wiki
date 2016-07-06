##Prerequisite - install Atmel Studio 7

[Download](http://www.atmel.com/tools/atmelstudio.aspx#download) and install Atmel Studio 7. MS Windows only.
##Connect the programmer

![Programming setup](programming-setup.jpg)

**Note:** 
* The double AA battery pack is only is only fitted with a single cell supplying ~1.5V.
* Pin 1 from the SAM connector (red wire from the ICE SAM connector) is oriented upwards.
* The ICE **red** LED should light to indicate a **USB connection**.
* The ICE **green** LED should light to indicate it has detected **power from the target module**.
* The pico-tracker LED is likely to be off if it hasn't already been programmed.

##Programme pico-tracker

* Start Atmel Studio
* From the toolbar menu select: 'Tools' > 'Device Programming'
* In programming window complete the fields:
  * Tool: Atmel-ICE
  * Device: ATSAMD20E17
  * Interface: SWD
  * Click the 'Apply' button
  * Click the 'Device signature' 'Read' button
  * Click the 'Target Voltage' 'Read' button
  * Select the 'Tool information' page...

![Tool information](AS7tool-info.png)
  * Select the 'Memories' page
  * Select the 'Flash' file location of your pico.elf file
  * Click the 'Program' button
The flash file should write to the pico-tracker and verify...

![Memories](AS7Memories.png)

  * Cycle the power to the pico-tracker, it's LED indicator should illuminate to indicate its initialising, it extinguishes when initialisation completes. If initialisation doesn't complete the LED will remain illuminated.