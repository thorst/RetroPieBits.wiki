I wanted an easy way to transfer the files to the pi as zips and then unzip over there. If they are zips then my transfer times would be minimal. Ideally it would place the file in a sub directory and delete the file once done. At least I would like sub directories if Emulation Station could display the associated image of the sub file. Because it cant I decided to move things to a flat structure.

To unzip all the files download [unzip.py](https://raw.githubusercontent.com/thorst/RetroPieBits/master/scripts/unzip.py)

I place the file in `/home/pi/RetroPie/roms/scripts/unzip.py`

You may need to install 7zip `sudo apt-get install p7zip-full`

Then execute `python /home/pi/RetroPie/roms/scripts/unzip.py`