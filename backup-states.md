I have a couple issues here. 
1. I don't like 90 files in the same directory
2. I didn't like the ease at which I accidentally overwrote my files

For #1, I tried to place the psx files into sub directories but then the cover art doesn't show. Si Moved everything to the root of the psx folder. The problem then is there is the bin, cue, srm, and state files. To clean this up I: 

* created a folder `/home/pi/RetroPie/roms/states`
* then `sudo nano /opt/retropie/configs/all/retroarch.cfg`
* modify to read `savestate_directory = "/home/pi/RetroPie/roms/states"`

For #2, I found out that in rgui, retroarchs gui, you can undo a saved state, if you overwrote yours by accident.