The Bristol-SEDS pico-tracker has been adopted by the Manchester Space Programme as the base design of the next-generation payload.

The board and firmware is currently under development. This documentation will reflect the current development status and issues.

## Sharing and maintaining the source files

pico-tracker is a complex project with many components parts defined by its source files. Even a single, very minor change to a file can have catastrophic effect on the functionality of the completed unit.

Like the parent Bristol-seds project we use GitHub and its processes to to share and coordinate changes between developers. Git maintains a history of every change traceable to its originator and provides mechanisms to tag snap-shots of the repository files at points in time so important software builds can be reproduced.

If you aren't familiar with Git, [Learn Git and GitHub without any code!](https://guides.github.com/activities/hello-world/)

## Repository location

The active project is maintained in [ManchesterSpaceProgramme/pico-tracker](https://github.com/ManchesterSpaceProgramme/pico-tracker) (Master branch)

## Programmer debugger hardware

A programmer & debugger is required to flash-programme the pico-tracker firmware and assist with its development: 

[[Programmer & debugger hardware]]

## Pico-tracker external connections

pico-tracker needs to be fitted with external connections to supply power and connect to the programmer and debugger. Details here: 

[[Fitting pico-tracker with external connections]]

## Building the firmware

The pico-tracker GitHub repository contains the source files for the firmware however this needs to be built to generate the pico.elf flash file: 

[[Build the firmware]] - currently Mac & Linux only.

## Flash programming the firmware

Programme the hardware with pico.elf flash file:

[[Flash programme pico-tracker from Windows]] - current from MS Windows only.

## Editing and debugging the firmware

* [[Editing the firmware using the Eclipse IDE]] - work in progress
* [[Editing the firmware using Atmel Studio]] (MS Windows only) - not currently supported.

