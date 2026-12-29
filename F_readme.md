## Installation instructions

Note: We do not support AI mod managers and installers for this mod. If you use a mod manager to install this mod that has been programmed with AI, we provide no guarentee that it will work, either for the base mod or especially for the addon packages. We urge you to install the mod through the official method provided here, especially if you experience any issues with the installation through a manager.

1. Go to your War Thunder folder and open the file called config.blk.

2. Find the section titled "debug" within config.blk.

3. Within the debug section, add the line "testLocalization:b=yes". This must be a new line. It can be anywhere in the section, but adding it at the end is preferable. For example, this is what the debug section in my config.blk file looks like (you shouldn't copy this, this is just an example):

debug{
  screenshotAsJpeg:b=yes
  512mboughttobeenoughforanybody:b=yes
  enableNvHighlights:t="auto"
  netLogerr:b=yes
  testLocalization:b=yes
}

4. Launch the game. Once you have launched the game, a folder called lang will appear in your War Thunder folder.

5. Drop every file ending in .csv and the file localization.blk from this mod's Mod files folder that you dowloaded into that lang folder. It will tell you that this is replacing an existing file. THIS IS OKAY. This modified localization.blk file does not remove any of the things already in the base file. It simply adds this mod's files to the end of the load order so they will be read after the base game files, allowing the mod to work.

6. Launch the game. The mod should now be installed and working.

7. This step is optional. One of the files you added is called userlang.csv. This file exists for you to add anything you add or change anything you want about the mod. Want to rename a vehicle? Go for it. An engine? You can do that too. A weapon or a menu text? Sure! It's all doable. This file exists at the end of the load order, so even if a text entry for what you are changing already exists in a different file, your change will apply. It is recommended that you find the text you are trying to change in either the WTHLM files or the base files, copy that line into userlang.csv, and then make your change.

## Installing packages

This mod has additional packages you can install to modify vehicle names and put vehicles and weapons in their original languages for non-Latin scripts. To install these packages, do the following:

1. Find the packages you want from this mod's Packages folder.

2. Drop the package folders you select into your lang folder. That's it! You're done.

Available packages:
- Language packages:
  - Farsi:
    - This package puts Iranian vehicles and weapons into Farsi.
  - Farsi + Russian:
    - This is a combination package for crossover between Farsi and Russian text (needs base Farsi to work).
  - Hebrew:
    - This package puts Israeli vehicles and weapons into Hebrew.
  - Hebrew + Russian:
    - This is a combination package for crossover between Hebrew and Russian text (needs base Hebrew to work).
  - Japanese:
    - This package puts Japanese vehicles and weapons into Japanese.
  - Mandarin:
    - This package puts Chinese vehicles and weapons into Chinese.
  - Mandarin + Russian:
    - This is a combination package for crossover between Chinese and Russian text (needs base Mandarin to work).
  - Full Mandarin:
    - This is a package for fully Mandarin names (e.g. 歼7II instead of J7II) (needs base Mandarin to work).
  - Full Mandarin + Russian:
    - This is a combiantion package for crossover between fully chinese and Russian text (needs base Mandarin, Full Mandarin, and Mandarin + Russian to work).
  - Québécois French:
    - This package puts Canadian vehicles into Québécois French as an alternative to the default English.
  - Serbian:
    - This package puts Serbian vehicles and weapons into Serbian.
  - Thai:
    - This package puts Thai vehicles and weapons into Thai.
  - Ukrainian:
    - This package puts Ukrainian vehicles and weapons into Ukrainian.
  - Thai + Ukrainian:
    - This package corrects crossover between the Thai and Ukrainian packages, allowing you to have Thai and Ukrainian running together in crossover cases (e.g. the long name of the Th.Lak 57).
  - Walloon:
    - This package puts Belgian vehicles into Walloon as an alternative to the default Flemish.
- Other packages:
  - Alternate F/A-18 Names:
    - This package replaces the name FA-18 (named according to the MDS standard documents AF 16-401 and DoD 4120.15-L) with F/A-18 (common standard in manuals).
  - Full Ammunition Names:
    - This package introduces the full names of ammunition that may be too long to be convenient for use.
  - Full Ammunition Names Mandarin:
    - This package introduces the full names of ammunition in Chinese (needs base Full Ammunition Names to work).
  - Full Ammunition Names Full Mandarin:
    - This package introduces fully Chinese names for the full ammo package (e.g. 飞豹-10 instead of FB-10) (needs base Full Ammunition Names and Full Ammunition Names Mandarin to work).
  - Full Ammunition Names Mandarin + Russian:
    - This is a crossover package for combination names between Chinese and Russian text (needs base Full Ammunition Names and Full Ammunition Names Mandarin to work).
  - Full Ammunition Names Full Mandarin + Russian:
    - This is a crossover package for combination names between fully Chinese and Russian text (needs base Full Ammunition Names, Full Ammunition Names Mandarin, Full Ammuntion Names Mandarin + Russian, and Full Ammunition Names Full Mandarin (i.e. the previous 4 Full Ammunition Names package) to work).
  - Full Ammunition Names Ukrainian:
    - This package introduces the full names of ammunition in Ukrainian (needs base Full Ammunition Names to work).
  - Finnish Ps. Designators:
    - This package makes the short names of Finnish ground vehicles their Ps. designations.
  - Original Country Names:
    - This package gives every country its native name instead of any exonyms, transliterating from non-latin writing systems (e.g. Germany becomes Deutschland, China becomes Zhōngguó, etc.).
  - Original Country Names:
    - This package gives every country its native name instead of any exonyms, including in languages that use non-latin writing systems (e.g. Germany becomes Deutschland, China becomes 中国, etc.).