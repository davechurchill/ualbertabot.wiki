### UAlbertaBot Installation & Tutorial Video

Here you will find step-by-step instructions to install and use UAlbertaBot

### Download

* To download the source code, simply clone the repo, or download it as a .zip file

### Prerequisites

UAlbertaBot is currently being maintained using Visual Studio 2019, which is required to open the project file and build the source code. 

List of Prerequisites for Bot Compiling:
  * [Visual Studio 2019](https://visualstudio.microsoft.com/vs/)
  * [BWAPI 4.4.0](https://github.com/bwapi/bwapi/releases/tag/v4.4.0)

**Note**: Install BWAPI **after** you have installed and patched Starcraft to version 1.16.1. The BWAPI installer copies files to the Starcraft directory which are required to run BWAPI bots, and this will not be performed if you install it first. You can also download the BWAPI zip file, and extract the files manually.

**Note**: I recommend installing BWAPI to a directory without spaces in the directory name. This is due to a Visual Studio error when including libraries from directories with spaces which come from windows environment variables. Please change the default BWAPI install location from `Program Files` to a folder that does contain any spaces. For ease of use I recommend creating a folder on your drive called `c:\libraries\` and installing BWAPI to that location.

The UAlbertaBot project files use Windows Environment Variables to point to its required BWAPI libraries. You must edit your windows environment variables to point to the installation directories chosen for those libraries.

List of Required Windows System Environment Variables:
* `BWAPI_DIR` - BWAPI installation root directory (example: c:\libraries\BWAPI_440)

How to edit Windows environment variables

1. Right click `My Computer` (`This PC` in Windows 10)
2. Click `Properties`
3. Click `Advanced System Settings`
4. Click `Environment Variables`
5. Click `New...`
6. Define the `BWAPI_DIR` variable to be the BWAPI install directory

### How to Compile

1. Compiling BWAPI 4.4.0
   1. Download and install or extract BWAPI to a folder with no spaces in its name
   2. Open the `ExampleProjects.sln` VS solution file in VS2019
   3. Right click each project in the solution, choose 'General', and change 'Platform Toolset' to VS2019 (v142)
   4. Right click and Compile the BWAPILIB and BWAPIClient projects. This will produce the required LIB files that UAlbertaBot will link against
   5. Complete steps 3 and 4 for both `Release` and `Debug` versions (select left of Win32 in VS)

2. Compiling UAlbertaBot
  1. Open `UAlbertaBot/VisualStudio/UAlbertaBot.sln` in Visual Studio 2019
  2. Select `Release` or `Debug` mode 
  3. Build the UAlbertaBot project (all projects will be built)
  4. The Compiled client .exe will go to the `UAlbertaBot/bin` directory

### How to Run

1. Install [Starcraft: Broodwar](https://us.battle.net/shop/en/product/starcraft) and [upgrade it to version 1.16.1](http://ftp.blizzard.com/pub/broodwar/patches/PC/BW-1161.exe)
2. Install BWAPI from the link above. 
3. Ensure `Chaoslauncher.exe` and `Starcraft.exe` are set up to run as Administrator. Right click the .exe file, select `Properties` > `Compatibility` > check `Run as Administrator`
4. Run `Chaoslauncher.exe` (from the Chaoslauncher folder of BWAPI) 
5. Edit the [UAlbertaBot configuration file](UAlbertaBot-Configuration-File) to your liking
6. Ensure that the "BWAPI 4.4.0 Injector Release" option is checked
7. Run `UAlbertaBot.exe` either from VS or by double-clicking the .exe file, it will wait for StarCraft to start
8. Click "Start" in Chaoslauncher to run StarCraft, UAlbertaBot will connect when the game starts
9. To test the bot, start a game using `Single Player` > `Expansion` > `Play Custom`, select any standard multiplayer map and use `Melee` settings to start. Note: The bot will not work with more than one opponent or in the single player campaign. Make sure to set the bot race to Protoss if you are using the default configuration. You can edit the BWAPI.ini file to choose these for you using AUTO_MENU if you wish

### How to Debug

Debugging errors in a BWAPI bot can be very challenging. Luckily you can make use of Visual Studio's debugger to set break points and step through your code when errors occur. To debug UAlbertaBot simply compile and run the bot in `Debug` mode from visual studio, and the debugger will automatically be attached. You can set breakpoints in VS.

  