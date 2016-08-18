# Welcome to the RetroPieBits wiki!
This isn't meant to duplicate of confuse issues, rather to summarize my experiences and hopefully get you running faster. I was having issues finding out what people were running and how they set everything up.

## RetroPie
To understand retropie you need to understand the layers. Like any modern project its a collection of independent projects.
* Emulation Station - A GUI allowing you to select emulators and respective roms
* Retroarch / Liberto - A standard api for emulators to expose in order to allow controller support and standard features such as Save/Load state
* The chosen Emulator - Many of the emulators have been adapted to the Liberto api. This allows for a unified set of inputs and outputs
* Raspberrian - A branch of Debian intended of the pi

## Important files
### /opt/retropie/configs/all/emulationstation/es_input.cfg
The es input config file allows you to customize the controllers and how they manipulate Emulation Station. I had to modify this file in order to get my controllers the have the bottom button be "select" and the right button be "back".

### /opt/retropie/configs/all/retroarch-joypads/*
The retroarch files for your controllers. If you want to monkey with your settings, change the respective file and then reboot emulations stations

## Shell (linux) Commands
### Command Line
To enter the command line press F4 on your keyboard
### Emulation Station
From the command line to start Emulation Station again simply type `emulationstation`
### Reboot
`sudo reboot`

