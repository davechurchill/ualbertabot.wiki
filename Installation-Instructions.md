### Download

* To download the source code, simply clone the repo to Desktop

### Prerequisites

UAlbertaBot is currently being maintained using [Visual Studio 2013](http://msdn.microsoft.com/en-us/library/dd831853.aspx), which is required to open the project file and build the source code.

List of Prerequisites for Bot Compiling:
  * [Visual Studio 2013](http://msdn.microsoft.com/en-us/library/dd831853.aspx) (to open project files)
  * [Visual Studio 2010](http://www.microsoft.com/visualstudio/eng/downloads) and [Visual Studio 2008](http://www.microsoft.com/visualstudio/eng/downloads) (required for VS2013 to get v90 support) Note: For some systems, only one of these is necessary, but if one doesn't work try installing both. I know this is annoying, sorry
  * [BWAPI 4.0.2?](http://code.google.com/p/bwapi/)
  * [BWTA2](https://bitbucket.org/auriarte/bwta2/downloads) 

The UAlbertaBot project files use Windows Environment Variables to point to their required libraries.

![Visual Studio Project Settings](images/project.jpg)

List of Required Windows System Environment Variables:
* BWAPI_DIR - BWAPI root directory
* BWTA_DIR - BWTA2 root directory

To edit these in Windows 7 right click "My Computer" > Properties > Advanced System Settings > Environment Variables:

![Environment Variables](images/environment.jpg)

NOTE: These variables **CANNOT CONTAIN SPACES**! (Visual Studio limitation)

### How to compile

1. Open `UAlbertaBot/VisualStudio/UAlbertaBot.sln` in Visual Studio 2013
2. If prompted, choose not to upgrade the projects (bwapi requires v90)
3. Select Release mode 
4. Ensure that the "Configuration Properties" > "General" > "Platform Toolset" for all projects is set to "v90"
5. Build the UAlbertaBot project (all projects will be built)
6. Compiled .dll will go to the UAlbertaBot/bin directory

### How to run

1. Install the [BWAPI tools and libraries](http://code.google.com/p/bwapi/wiki/UsingBWAPI)
  * If the installer doesn't work (probably caused by python versioning), simply extract the zip file to a folder, copy the contents of the BWAPI/WINDOWS folder to Windows/System32, and the contents of the BWAPI/Starcraft folder to your Starcraft folder
2. Run Chaoslauncher.exe (obtained from BWAPI project) 
3. Modify Chaoslauncher config to point to the compiled UAlbertaBot.dll
4. Run StarCraft using Chaoslauncher
5. To test the bot, start a game using Single Player-> Expansion-> Play Custom, select any standard multiplayer map and use "Melee" settings to start. Note: The bot will not work under any other settings or in the single player campagin