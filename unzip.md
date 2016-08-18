I wanted an easy way to transfer the files to the pi as zips and then unzip over there, so that my transfer times were minimal. Ideally it would delete the file once done and then potentially place in a sub directory.

You may need to install 7zip `sudo apt-get install p7zip-full`

I place the file in `/home/pi/RetroPie/roms/unzip.py`

Then execute `python /home/pi/RetroPie/roms/unzip.py`