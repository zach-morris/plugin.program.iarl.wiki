Archive XML
==========================

Overview
-------------------
You can create your own game lists for use with this addon by following the xml format below.  After you've created your file, simply save it to the following location:
/PATH_TO_KODI_ADDONS/addons/plugin.program.iarl/resources/data/dat_files/

The list will show up in Kodi the next time the addon is started.

Schema
-------------------
The xml files which define what games are listed for each archive follow the standard MAME listxml format, but it adds a lot of extra media information used only by this plugin.  In order to create your own list, it's probably easiest to start with one of the [available xml files](https://github.com/zach-morris/plugin.program.iarl/tree/master/resources/data/dat_files) and edit as you see fit.  The schema used, along with information for each xml tag is as follows:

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
						<videoid>Game Release Date</videoid>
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

| XML Tag        | Required / Optional           | Description  |
| :------------- |:-------------| :-----|
| emu_name      | Required | The name of the game system / emulator |
| emu_parser      | Required | The xml parser to use to parse the xml file.  The two currently available are  the [No Intro](https://github.com/zach-morris/plugin.program.iarl/blob/master/resources/data/NoIntro_parser.xml) parser, and [MAME](https://github.com/zach-morris/plugin.program.iarl/blob/master/resources/data/MAME_parser.xml) parser|
| emu_description | Required | Description of the game system / emulator |