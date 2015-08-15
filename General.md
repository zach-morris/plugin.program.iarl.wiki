IARL General Help
==========================
Info
-------------

Are you interested in having a large game collection, but not interested in storing all that data on your computer?  _Then IARL is for you!_  The Internet Archive ROM Launcher sources game data from the internet and launches the games using Kodi as the front-end.

IARL uses xml files to provide the information for Games on the [Internet Archive](https://archive.org).  The database can also provide media for each Game (Fanart / Boxart / Snapshots / Trailer / etc).   You can use the xml files I've created or create your own.  Instructions on how to create your own lists, and where to put your files can be found here.

----------

IARL Addon Settings
-------------------
The following settings are available by selecting add-on settings in Kodi (pressing C or right-clicking on the add-on name within Kodi, then selecting Addon Settings)

- Cache ROM Lists After Parsing:  Recommended.  Enabling this setting will cache the archive list after it's loaded the first time.  This will save time after you browse the list later.

- Clean ROM Names:  Enabling this setting will get rid of spurious information in the ROM title (such as BETA, USA, JP, etc)

- Number of Items Per Page:  Changing this setting will allow you to change the number of items per page

- Default Action on Selecting ROM:  NOT YET IMPLEMENTED.  Changing this setting will allow you to change the default action after you select a ROM.

- Temporary Download Folder Size:  Changing this setting will allow you to modify how large the temporary ROM download folder is.  Note, this does not effect the size of other folders you select for downloading ROMs.  Selecting 0 will enable the addon to only download the necessary files for the game selected.


Game Archive XML Settings
-------------------
The following settings are available for each _individual_ Archive.  You can edit these options by selecting the desired Game Archive, then bringing up the context menu in Kodi (pressing C or right-clicking on the Archive XML name within Kodi).  Note that editing these values will actually write the option to your archive XML file.  For large XML files, this can take some time to edit, so be sure you want to change the value!

- Update Download Path:  This option will edit the save location for files you download from the Archive.

- Update Post DL Action:  This option will allow you to select specific actions that can be taken after a file is downloaded.  Current options for this are as follows:
         - Unzip:  If the file downloaded is a zip file, this option will unzip the file post download.

- Update Launcher:  NOT YET IMPLEMENTED.  This option will allow you to change the launcher used for launching games.  Default is utilizing RetroPlayer within Kodi, but you can select the option to use an external launcher as well.  If external launcher is selected, the External Launcher Command (See Optino Below) must be updated to define the external command.

- Update External Launcher Command:  If external launcher is selected (See Option Above), this option will allow you to setup the external launcher command to use in order to start the game.