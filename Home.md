# Welcome to the RetroPieBits wiki!
This isn't meant to duplicate of confuse issues, rather to summarize my experiences and hopefully get you running faster. I was having issues finding out what people were running and how they set everything up. If other users want to add their tips and their personal setup (under User Setups) I think that would help users. This was done for the community as much as a reminder for myself.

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

## Switch Discs

## Tweaking boarders
I have a tv with 1080i and 720p. It tends to go to 720, I'm guessing that's the reason I had unacceptable boarders. Play with the file via ftp or ssh and then remotely issue reboots. While your playing with it you will go off the screen and not be able to see the entire file to modify it.

## Controller Commands
Hotkeys | Action | Non-Snes Controller Button
| :---: | :---: | :---: |
Select+Start | Exit | Select+Start
Select+Right Shoulder | Save | Select+Right Shoulder
Select+Left Shoulder | Load | Select+Left Shoulder
Select+Right | Input State Slot Increase | Select+Right Shoulder
Select+Left | Input State Slot Decrease | Select+Right Shoulder
Select+X | RGUI Menu | Select+Y
Select+B | Reset | Select+A