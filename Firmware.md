# Firmware
The [firmware source](https://github.com/ManchesterSpaceProgramme/pico-tracker/tree/master/firmware) is written in the C language and can be compiled and linked into the target flash file **pico.elf** using the [GNU ARM Embedded Toolchain](https://launchpad.net/gcc-arm-embedded) available for Windows, Mac and Linux.

>***
**Issue:** although the firmware can potentially be build under Windows the build rules file 'Makefile' currently only supports Mac or Linux. The file 'Makefile' in the firmware source root folder describes the commands necessary to transform the source files into the linked target file. The file has been largely written to support potability however only the OSX / Linux BASH specific commands are currently defined so it doesn't support Windows.
>***
**Issue:** the head of the master branch fails to build:
``` 
out/test/tmain.o: In function `analogue_read_tc':
/Users/Mike/workspace/pico-tracker/firmware/test/tc/analogue_read.h:42: undefined reference to `thermistor_voltage_to_temperature'
out/test/tmain.o: In function `thermistor_equation_tc':
/Users/Mike/workspace/pico-tracker/firmware/test/tc/thermistor_equation.h:37: undefined reference to `thermistor_voltage_to_temperature'
out/src//data.o: In function `collect_data':
/Users/Mike/workspace/pico-tracker/firmware/src//data.c:72: undefined reference to `thermistor_voltage_to_temperature'
collect2: error: ld returned 1 exit status
make: *** [out/pico.elf] Error 1
```
>***

## Building the firmware

### Prerequisite - Install the toolchain

[Download](https://launchpad.net/gcc-arm-embedded/+download) and install the toolchain directly 

**or**

Install the toolchain with a package manager to maintain the installation with the latest version:
* [[Homebrew - OSX|Toolchain-Homebrew]]

### Build the firmware - currently OSX and Linux only
Building head currently fails but you can build the firmware at a tag ie at a known release point, change to a suitable directory where you can create a new clone of the pico-tracker repository.
Then initiate the clone...
```
git clone  https://github.com/ManchesterSpaceProgramme/pico-tracker.git
Mikes-13-MacBook-Pro:builds Mike$ git clone  https://github.com/ManchesterSpaceProgramme/pico-tracker.git
Cloning into 'pico-tracker'...
remote: Counting objects: 3918, done.
remote: Total 3918 (delta 0), reused 0 (delta 0), pack-reused 3918
Receiving objects: 100% (3918/3918), 97.67 MiB | 4.30 MiB/s, done.
Resolving deltas: 100% (2566/2566), done.
Checking connectivity... done.
```
Change to the pico-tracker directory...
```
Mikes-13-MacBook-Pro:builds Mike$ cd pico-tracker
```
Switch to the files at the 'ubseds9' tag...
```
Mikes-13-MacBook-Pro:pico-tracker Mike$ git checkout ubseds9
Note: checking out 'ubseds9'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by performing another checkout.

If you want to create a new branch to retain commits you create, you may
do so (now or later) by using -b with the checkout command again. Example:

  git checkout -b <new-branch-name>

HEAD is now at eb1ad8d... UBSEDS9 pre-flight
```
Change to the firmware folder...
```
Mikes-13-MacBook-Pro:pico-tracker Mike$ cd firmware
```
Initiate the build...
```
Mikes-13-MacBook-Pro:firmware Mike$ make
```
The build is now running and generating compiler output.
Finally...
```
Linking out/pico.elf...
arm-none-eabi-gcc --specs=rdimon.specs -lrdimon -g3 -ggdb -Wl,--gc-sections -Wextra -mcpu=cortex-m0plus -mthumb -Tchip/samd20e17.ld -Tchip/sections.ld -Wl,-Map,out/pico.map -o out/pico.elf out/chip/system_samd20.o out/chip/startup_samd20.o out/test/tmain.o out/src//adc/adc.o out/src//analogue.o out/src//aprs.o out/src//ax25.o out/src//backlog.o out/src//contestia.o out/src//crc.o out/src//cron.o out/src//data.o out/src//geofence_aprs.o out/src//geofence_countries.o out/src//geofence_telemetry.o out/src//gps.o out/src//init.o out/src//location.o out/src//main.o out/src//memory.o out/src//mfsk.o out/src//rf_tests.o out/src//rsid.o out/src//rtty.o out/src//semihosting.o out/src//sercom/sercom.o out/src//sercom/spi.o out/src//sercom/usart.o out/src//si_trx.o out/src//spi_bitbang.o out/src//system/clock.o out/src//system/events.o out/src//system/extint.o out/src//system/gclk.o out/src//system/interrupt.o out/src//system/pinmux.o out/src//system/port.o out/src//system/wdt.o out/src//tc/tc_driver.o out/src//telemetry.o out/src//timer.o out/src//watchdog.o out/src//xosc.o

arm-none-eabi-size out/pico.elf
   text	   data	    bss	    dec	    hex	filename
 120864	   4184	   7136	 132184	  20458	out/pico.elf

tail: -: No such file or directory
tail: -: No such file or directory

Generating ETAGS...
```
pico.elf has been generated and can be used to flash-programme the hardware!

### Connect the pico-tracker to the programmer/debugger
Prerequisites
* [[Programmer debugger hardware]]
* [[Fitting pico-tracker with external connections]]

### Flash the pico-tracker hardware with the firmware

* [Using and Atmel-ICE programmer on windows|Flash-using-atmel-studio]
* [Using an atmel-ICE on OSX] - under development.

### Prerequisite - Fork and clone the repository

If you anticpate making changes to [ManchesterSpaceProgramme/pico-tracker](https://github.com/ManchesterSpaceProgramme/pico-tracker) files that you may want to commit to GitHub, make your [own fork](https://help.github.com/articles/fork-a-repo/) to work from and clone it from its home page on GitHub otherwise clone [ManchesterSpaceProgramme/pico-tracker](https://github.com/ManchesterSpaceProgramme/pico-tracker) directly

how-to clone the repository:
* [from a command prompt](https://help.github.com/articles/cloning-a-repository/)
* [using the github-desktop app](https://help.github.com/desktop/guides/contributing/cloning-a-repository-from-github-to-github-desktop/)



## Modifying the firmware.
* [Using Atmel Studio 7] - can be used to flash the firmware. firmware source-editing and debugging not yet supported.
* [Using Eclipse] - can be used to edit the files. A flashing and debugging configuration is being developed.


need to be complemented with their Windows alternatives selected with a comspec.
Also investigate using POSIX commands.



