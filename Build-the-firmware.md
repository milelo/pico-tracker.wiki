### Prerequisite - Install the toolchain

[Download](https://launchpad.net/gcc-arm-embedded/+download) and install the toolchain directly 

**or**

Install the toolchain with a package manager to maintain the installation with the latest version:
* [[Installing the toolchain Homebrew - OSX|Installing the toolchain Homebrew]]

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
List the tags...
```
Mikes-13-MacBook-Pro:builds Mike$ git tag -l
help
ubseds8
ubseds9
ubuseds6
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
**pico.elf** (Executable and Linkable Format) has been generated. Use this to flash-programme the hardware!

