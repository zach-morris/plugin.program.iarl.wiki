General Help
==========================



IARL Addon Settings
-------------------
The following settings are available by selecting add-on settings in Kodi (pressing C or right-clicking on the add-on name within Kodi, then selecting Addon Settings)
![Settings #1](https://raw.githubusercontent.com/zach-morris/plugin.program.iarl/master/support/media/settings_image_1.jpg)

- Cache ROM Lists After Parsing:  Recommended.  Enabling this setting will cache the archive list after it's loaded the first time.  This will save time when you browse the list later.  However, if you change a setting for an individual archive, you'll need to re-parse the list as the settings are stored for each archive when the list is parsed and cached.

- Clean ROM Names:  Enabling this setting will get rid of spurious information in the ROM title (such as BETA, USA, WORLD, JP, etc).  If you see a ROM with the same name in the list, it's most likely because there's two versions in the archive that are shown (ex USA and JP).

- Number of Items Per Page:  Changing this setting will allow you to change the number of items per page

- Default Action on Selecting ROM:  _NOT YET IMPLEMENTED_.  Changing this setting will allow you to change the default action after you select a ROM.

- Temporary Download Folder Size:  Changing this setting will allow you to modify how large the temporary ROM download folder is.  Note, this does not effect the size of other folders you select for downloading ROMs.  Selecting 0 will enable the addon to only download the necessary files for the game selected.

- External Launchers>Retroarch Executable:  Setting to point to the [RetroArch](http://www.libretro.com/index.php/downloads/) installation on the current computer.  This is used for launching games with the external program.


Game Archive XML Settings
-------------------
The following settings are available for each _individual_ Archive.  You can edit these options by selecting the desired Game Archive, then bringing up the context menu in Kodi (pressing C or right-clicking on the Archive XML name within Kodi).  Note that editing these values will actually write the option to your archive XML file.  For large XML files, this can take some time to edit, so be sure you want to change the value!
![Setting #2](https://raw.githubusercontent.com/zach-morris/plugin.program.iarl/master/support/media/settings_image_2.jpg)

- Update Download Path:  This option will edit the save location for files you download from the Archive.

- Update Post DL Action:  This option will allow you to select specific actions that can be taken after a file is downloaded.  Current options for this are as follows:
  - Unzip:  If the file downloaded is a zip file, this option will unzip the file post download.

- Update Launcher:  _PARTIALLY IMPLEMENTED_. This option will allow you to change the launcher used for launching games.  Default is utilizing RetroPlayer within Kodi, but you can select the option to use an external launcher as well.  If external launcher is selected, the External Launcher Command (See Optino Below) must be updated to define the external command.

- Update External Launcher Command:  _PARTIALLY IMPLEMENTED_.  If external launcher is selected (See Option Above), this option will allow you to setup the external launcher command to use in order to start the game.