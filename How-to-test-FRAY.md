* Use Dolphin's "Extract DVD Filesystem" to a directory of your choice
* Run make to produce a main.dol and main.elf
* Rename the original main.dol from the game's "sys" directory and place the new one in the directory, or simply use main.elf if using Dolphin Debug as it contains debug symbols for identifying functions and variables.
* Set your default ISO as your copy of Melee (Either the one in this directory, or the original. This makes Dolphin think it's in the DVD drive.)

That will trick Dolphin into running the Apploader and setting the GAME ID as GALE01, as well as providing access to the disc as though it were in the drive.
