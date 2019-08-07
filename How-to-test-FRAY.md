* Install devkitPro and devkitPPC
* Use Dolphin's "Extract DVD Filesystem" to a directory of your choice
* Open MSYS that comes with devkitPro, change to the directory the source code is in using Ex. "cd D:/MeleeRE/" 
* Run "make," which will produce a main.dol and main.elf
* Navigate to where you extracted the ISO and rename the original main.dol from the game's "sys" directory and place the new one in the directory, or simply use place main.elf as it contains debug symbols for identifying functions and variables in Dolphin's debugger.
* Set your default ISO as your copy of Melee (Either the one in this directory, or the original. This makes Dolphin think it's in the DVD drive.)

Following these steps will trick Dolphin into running the Apploader and setting the GAME ID as GALE01, as well as providing access to the disc as though it were in the drive.