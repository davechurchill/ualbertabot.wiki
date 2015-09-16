### Download

* To download the source code, simply clone the repo to your machine

### Prerequisites

UAlbertaBot is currently being maintained using [Visual Studio 2013](https://msdn.microsoft.com/en-us/library/dd831853(v=vs.120).aspx), which is required to open the project file and build the source code. Visual Studio 2015 has been released, but UAlbertaBot has not yet been tested with it and the project file is still being actively maintained in Visual Studio 2013.

List of Prerequisites for Bot Compiling:
  * [Visual Studio 2013](https://msdn.microsoft.com/en-us/library/dd831853(v=vs.120).aspx) - [Direct Download Link](https://go.microsoft.com/fwlink/?LinkId=532506&clcid=0x409)
  * [BWAPI 4.1.2](https://github.com/bwapi/bwapi/releases/tag/v4.1.2)
  * [BWTA 2.2](https://bitbucket.org/auriarte/bwta2/downloads) - [Installation Instructions](https://bitbucket.org/auriarte/bwta2/wiki/Getting%20Started)

**Note**: I recommend installing BWAPI and BWTA to directories without spaces in the directory name. This is due to a Visual Studio error when including libraries from directories with spaces which come from windows environment variables. Please change the default BWAPI install location from `Program Files` to a folder that does contain any spaces. For ease of use I recommend creating a folder on your drive called `c:\libraries\` and installing both BWAPI and BWTA to that location.

The UAlbertaBot project files use Windows Environment Variables to point to its required BWAPI and BWTA libraries. You must edit your windows environment variables to point to the installation directories chosen for those libraries.

![Visual Studio Project Settings](images/project.jpg)

List of Required Windows System Environment Variables:
* `BWAPI_DIR` - BWAPI 4.1.2 installation root directory
* `BWTA_DIR` - BWTA 2.2 installation root directory

How to edit Windows environment variables

1. Right click `My Computer` (`This PC` in Windows 10)
2. Click `Properties`
3. Click `Advanced System Settings`
4. Click `Environment Variables`
5. Click `New...`
6. Enter the variable name on top and the associate directory on bottom

![Environment Variables](images/environment.jpg)

### How to compile

1. Open `UAlbertaBot/VisualStudio/UAlbertaBot.sln` in Visual Studio 2013
2. Select `Release` mode 
3. Build the UAlbertaBot project (all projects will be built)
4. Compiled .dll will go to the `UAlbertaBot/bin` directory

### How to run

1. Install [Starcraft: Broodwar](https://us.battle.net/shop/en/product/starcraft) and [upgrade it to version 1.16.1](https://us.battle.net/support/en/article/classic-game-patches)
2. Install BWAPI 4.1.2 from the link above.
3. Run `Chaoslauncher.exe` (comes with BWAPI) 
4. Modify Chaoslauncher's BWAPI config to point to the compiled `UAlbertaBot.dll`
  * In Chaoslauncher click the `BWAPI 4.1.2 Injector [RELEASE]` option and make sure that it is checked
  * Click the `Config` button near the bottom
  * Edit the `ai` parameter to point to your `path/to/UAlbertaBot.dll`
  * Make sure to save the text file after editing
5. Run StarCraft using Chaoslauncher
6. To test the bot, start a game using `Single Player` > `Expansion` > `Play Custom`, select any standard multiplayer map and use `Melee` settings to start. Note: The bot will not work with more than one opponent or in the single player campaign. Make sure to set the bot race to Protoss if you are using the default configuration.

Note: If you get an error message that `libgmp-10.dll` or `libmpfr-4.dll` as missing it's because you didn't copy the BWTA2 dll files into your Windows directory, go back and follow the installation instructions