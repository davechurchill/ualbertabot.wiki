### UAlbertaBot Configuration File

A sample UAlbertaBot Configuration File can be seen here: [Sample Configuration File] (https://github.com/davechurchill/ualbertabot/blob/master/UAlbertaBot/bin/UAlbertaBot_Config.txt)

Most of the parameters in the configuration file are self explanatory. Some notes:

* UAlbertaBot will load its default settings if the config file is not found
* Edit [UAlbertaBotModule.cpp](https://github.com/davechurchill/ualbertabot/blob/master/UAlbertaBot/Source/UAlbertaBotModule.cpp)'s onStart() function to point to your config file location. If you use a relative file path, it will be relative to the Starcraft installation folder.
* The config file is written in JSON and must have [valid JSON syntax](http://jsonlint.com/) to be parsed correctly. An error will be shown in-game and logged as an error if it cannot be read or parsed correctly.

Many of the options in the config file can also be set in real-time while running the game by using the command: `/set VariableName value`. For example you can set the `UseAutoObserver` value by typing `/set UseAutoObserver true`. Please note that `Strategy` options cannot be set in this way.