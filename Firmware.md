# Firmware
The [firmware source](https://github.com/ManchesterSpaceProgramme/pico-tracker/tree/master/firmware) is written in the C language and can be compiled and linked into the target flash file **pico.elf** using the [GNU ARM Embedded Toolchain](https://launchpad.net/gcc-arm-embedded) available for Windows, Mac and Linux.

>Issue: although the firmware can potentialy be build under Windows the build rules file 'Makefile' currently only supports Mac or Linux. The file 'Makefile' in the firmware source root folder describes the commands nessesary to transform the source files into the linked target file. The file has been largely written to support potability however only the OSX / Linux BASH specific commands are currently defined so it doesn't support Windows.

>Issue: the head of the master branch fails to build:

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

>I can't see any obviouse problem however I haven written any C for a very long time.

## Installing the toolchain

[Download](https://launchpad.net/gcc-arm-embedded/+download) and install the toolchain directly 

or

Install the toolchain with a package manager to maintain the installation with the latest version:
* [[Homebrew - OSX|Toolchain-Homebrew]]

## Using GitHub

pico-tracker is a complex project with many components parts defined by its source files. Even a single, very minor change to a file can have catastrofic effect on the functionality of the completed unit. Using github and its processes to control these files ensures that every change can be traced to its originator and documented with a full history. This is esential to maintain communication between developers.

If you aren't familiar with Git, [Learn Git and GitHub without any code!](https://guides.github.com/activities/hello-world/)

## Fork and clone the repository

If you anticpate making changes to [ManchesterSpaceProgramme/pico-tracker](https://github.com/ManchesterSpaceProgramme/pico-tracker) files that you may want to commit to GitHub, make your [own fork](https://help.github.com/articles/fork-a-repo/) to work from and clone it from its home page on GitHub otherwise clone [ManchesterSpaceProgramme/pico-tracker](https://github.com/ManchesterSpaceProgramme/pico-tracker) directly

how-to clone the repository:
* [from a command prompt](https://help.github.com/articles/cloning-a-repository/)
* [using the github-desktop app](https://help.github.com/desktop/guides/contributing/cloning-a-repository-from-github-to-github-desktop/)

## Building the firmware
**Prerequisits:**
* GNU ARM Embedded Toolchain installed
* A local clone of the firmware

open a command window and change directory to the firm

## Connecting the pico-tracker to the programmer/debugger

* [[Programmer debugger hardware]]

## Flashing pico-tracker hardware with the firmware

* [Using and Atmel-ICE programmer on windows|Flash-using-atmel-studio]
* [Ising an atmel-ICE on OSX] - under development.

## Modifying the firmware.
* [Using Atmel Studio 7] - can be used to flash the firmware. firmware source-editing and debugging not yet supported.
* [Using Eclipse] - can be used to edit the files. A flashing and debugging configuration is being developed.


need to be complemented with their Windows alternatives selected with a comspec.
Also investigate using POSIX commands.



