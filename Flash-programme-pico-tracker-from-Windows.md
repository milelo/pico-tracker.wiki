##Prerequisite - install Atmel Studio 7
[Download](http://www.atmel.com/tools/atmelstudio.aspx#download) and install Atmel Studio 7. MS Windows only.
##Connect the programmer
![Programming setup](programming-setup.jpg)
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
  * Select the 'Flash' file location
  * Click the 'Program' button
The flash file should write to the pico-tracker and verify...

![Memories](AS7Memories.png)