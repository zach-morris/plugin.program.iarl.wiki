Archive XML
==========================

Overview
-------------------
You can create your own game lists for use with this addon by following the xml format below.  After you've created your file, simply save it to the following location:
/PATH_TO_KODI_ADDONS/addons/plugin.program.iarl/resources/data/dat_files/

In order to create your own list, it's probably easiest to start with one of the [available xml files](https://github.com/zach-morris/plugin.program.iarl/tree/master/resources/data/dat_files) and edit as you see fit.

The list will show up in Kodi the next time the addon is started.

Schema
-------------------
The xml files which define what games are listed for each archive follow the standard MAME listxml format, but it adds a lot of extra media information used only by this plugin.

The schema used, along with information for each xml tag is as follows:

	`		<datafile>
				<header>
					<emu_name>Name of Game Archive</emu_name>
					<emu_parser>xml_parser_file_to_use.xml</emu_parser>
					<emu_description>Description of Game Archive</emu_description>
					<emu_category>Category of Game Archive</emu_category>
					<emu_version>Unique Version of Game Archive</emu_version>
					<emu_date>Date Released of Game Archive</emu_date>
					<emu_author>Your Name Here</emu_author>
					<emu_homepage>Homepage for info on the archive</emu_homepage>
					<emu_baseurl>https://archive.org/path_to_the_archive/</emu_baseurl>
					<emu_launcher>retroplayer</emu_launcher>
					<emu_ext_launch_cmd>none</emu_ext_launch_cmd>
					<emu_downloadpath>default</emu_downloadpath>
					<emu_postdlaction>none</emu_postdlaction>
					<emu_comment>Comment for the archive, will show up as plot info in Kodi</emu_comment>
					<emu_thumb>http://path_to_emulator_thumbnail</emu_thumb>
					<emu_banner>http://path_to_emulator_banner</emu_banner>
					<emu_fanart>http://path_to_emulator_fanart</emu_fanart>
					<emu_logo>http://path_to_emulator_logo</emu_logo>
					<emu_trailer>YouTube ID for emulator trailer</emu_trailer>
				</header>
				<game name="ROM NAME">
						<description>ROM Description</description>
						<rom name="Rom Filename" size="Rom Filesize"/>
						<emu_command>Unique Command for ROM</emu_command>
						<videoid>Youtube ID</videoid>
						<plot>Game Plot</plot>
						<genre>Game Genre</genre>
						<nplayers>Number of Players</nplayers>
						<studio>Game Studio</studio>
						<releasedate>Game Release Date</releasedate>
						<boxart1>http://path_to_boxart_image_1</boxart1>
						...
						<boxart10>http://path_to_boxart_image_10</boxart10>
						<snapshot1>http://path_to_game_snapshot_image_1</snapshot1>
						...
						<snapshot10>http://path_to_game_snapshot_image_1</snapshot10>
						<banner1>http://path_to_game_banner_image_1</banner1>
						...
						<banner10>http://path_to_game_banner_image_1</banner1>
						<clearlogo1>http://path_to_game_logo_image_1</clearlogo1>
						...
						<clearlogo10>http://path_to_game_logo_image_10</clearlogo10>
				</game>
		</datafile>`

Tag definitions are as follows.  Note some tags are required within the file:


Emulator XML Tags:

| XML Tag        | Required / Optional           | Description  |
| :------------- |:-------------| :-----|
| emu_name      | Required | The name of the game system / emulator |
| emu_parser      | Required | The xml parser to use to parse the xml file.  The two currently available are  the [No Intro](https://github.com/zach-morris/plugin.program.iarl/blob/master/resources/data/NoIntro_parser.xml) parser, and [MAME](https://github.com/zach-morris/plugin.program.iarl/blob/master/resources/data/MAME_parser.xml) parser|
| emu_description | Required | Description of the game system / emulator |
| emu_category | Required | Categorization of the game system / emulator, used for sorting within Kodi |
| emu_version | Required | Version value for your xml file - no specific format required |
| emu_date | Required | Date value for your xml file - mm/dd/yyyy |
| emu_author | Required | Author for the xml file or the internet archive |
| emu_homepage | Required | Web URL for the xml file author or the internet archive |
| emu_baseurl | Required | This is the base URL for the rom files.  For example, if the full web URL to a ROM within the archive is:  http://archive.org/download/GAME%20COLLECTION/GAME%20COLLECTION.zip%2FGAME_ROM.zip, then the base URL would be:  http://archive.org/download/GAME%20COLLECTION/GAME%20COLLECTION.zip%2F   Note the URL quoting should match exactly what the archive provides in a normal web browser |
| emu_launcher | Required | Default is:  retroplayer, secondary option is:  external, however this value can be modified within the addon |
| emu_ext_launch_cmd | Required | Default is:  none, secondary option would be the command line text used to launch the ROM using the desired program.  Further wildcard values available for the external command are:  %APP_PATH% - the path to the executable on your computer replaced when executed in the addon, %ROM_PATH% - the ROM path variable, replaced when executed in the addon |
| emu_downloadpath | Required | Default is:  default, secondary option is the path location on the computer to save files to.  This value can be modified within the addon |
| emu_postdlaction | Required | Default is:  none, secondary option is set within the addon |
| emu_comment | Required | Comment viewed as plot in Kodi for the archive |
| emu_thumb | Required | Thumbnail image used for the archive |
| emu_banner | Required | Banner image used for the archive |
| emu_fanart | Required | Fanart image used for the archive |
| emu_logo | Required | Logo image used for the archive |
| emu_trailer | Required | YouTube ID value for the trailer used for the archive |



ROM XML Tags:
ROM XML Tags
| XML Tag        | Required / Optional           | Description  |
| :------------- |:-------------| :-----|
| game name="ROM NAME"      | Required | The name of the game |
| description    | Required | The name or a description of the game to be listed in the archive |
| plot    | Optional | Game description / plot to be listed on the game preview page |
| genre    | Optional | Game genre to be listed on the game preview page |
| studio    | Optional | Game studio to be listed on the game preview page |
| players    | Optional | Max number of players for the game to be listed on the game preview page |
| releasedate    | Optional | Game release date in MM/DD/YYYY format to be listed on the game preview page |
| videoid    | Optional | Youtube video ID for game trailer or preview |
| emu_command    | Optional | Unique command to be utilized by the addon in launching the game _NOT YET IMPLEMENTED_ |
| boxart1 to boxart10    | Optional | Game Art:  Boxarts show up in Kodi list and on the game preview page |
| snapshot1 to snapshot10    | Optional | Game Art:  Game screenshots show up on the game preview page |
| fanart1 to fanart10    | Optional | Game Art:  Game fan arts show up on the game preview page |
| banner1 to banner10    | Optional | Game Art:  Game banners _NOT YET USED_ |
| clearlogo1 to clearlogo10    | Optional | Game Art:  Game clear logos _NOT YET USED_ |