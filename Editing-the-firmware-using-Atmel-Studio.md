**Work in progress** - not currently supported

Atmel supply their Atmel-studio currently version 7 as their supporting software for the Atmel-ICE programmer & debugger. This only runs on Windows. Additionally the software mainly expects that the firmware has been developed in this IDE, it provides little support for externally developed source-code like the pico-tracker firmware.

It is very likely that it is possible to develop a configuration that is compatible with the pico-tracker firmware however initial attempts have been unproductive:

* Blocking issue 1 - It is necessary to import the pico-tracker files into Atmel-studio, files can be individually imported however how to bulk import all files and dependencies is far from clear. Some googling yielded some clues about how this could be achieved however A bug in version 7.0.943 of Atmel Studio prevented access to the possible mechanism; as reported to Atmel:

> With all projects including newly created, Studio 7 Solution Explorer - Show all files button created a dialogue reporting "Could not find part of the path." the path it gives duplicates the project name so is incorrect.

* Blocking issue 2 - Although the firmware can potentially be build under Windows, the build rules file 'Makefile' currently only supports Mac or Linux. The file 'Makefile' in the firmware source root folder describes the commands necessary to transform the source files into the linked target file. The file has been largely written to support potability however only the OSX / Linux BASH specific commands are currently defined so it doesn't support Windows.

* Blocking Issue 3 - Again it is far from clear how to configure Atmel Studio with all the necessary dependances. It may be possible just to configure the build to invoke the build rules file one the other issues are resolved. Failing this another would be to create a simple Atmel-native project to say flash the pico-tracker led, once working the project configuration could be reverse-engineered and gradually migrated to the existing pico-tracker configuration.
