# UAlbertaBot

**Major Update: September 16th, 2015:**
* Upgraded UAlbertaBot to BWAPI 4.1.2 / BWTA 2.2
* Added a [configuration file](UAlbertaBot-Configuration-File) which lets you change bot options and build orders without having recompile every time
* Implemented a new strategy system so it's easier to add new strategies to the bot
* Added an auto-observer mode which focuses the camera on 'interesting' positions so you can just sit back and watch the bot play
* Improved building placement so there shouldn't be any more time-outs
* Added unit HP / progress bars to the interface for better viewing experience
* Added much improved debug options

UAlbertaBot is a StarCraft:BroodWar playing bot written in C++ with [BWAPI: The BroodWar API](https://code.google.com/p/bwapi/). It has competed in most major StarCraft AI Competitions since 2010 and won the 2013 AIIDE StarCraft AI Competition. It is written by [David Churchill](http://webdocs.cs.ualberta.ca/~cdavid/), PhD student in [Computing Sciences](https://www.cs.ualberta.ca/) at the [University of Alberta](http://www.ualberta.ca/) and co-organizer of the [AIIDE StarCraft AI Competition](http://webdocs.cs.ualberta.ca/~cdavid/starcraftaicomp/).

* [Installation & Compilation Instructions](Installation-Instructions)
* [Artificial Intelligence Systems used in UAlbertaBot](Artificial-Intelligence)
* [Bot Design and Architecture](Design-and-Architecture)
  * [How to Use the UAlbertaBot Configuration File](UAlbertaBot-Configuration-File)
  * [How to Modify Build Orders & Unit Production](UAlbertaBot-Build-Orders)
  * [How to Modify Combat Logic and Unit Micromanagement](UAlbertaBot-Unit-Micro)
  * [How to Modify Worker Jobs and Allocation](UAlbertaBot-Worker-Allocation)
  * [How to Modify Path Finding](UAlbertaBot-Path-Finding)

[![](http://img.youtube.com/vi/RRZ4Y5iuZsc/maxresdefault.jpg)](http://www.youtube.com/watch?v=RRZ4Y5iuZsc)

# SparCraft

SparCraft is an open source StarCraft combat simulation package for Windows and Linux. It can be used to create standalone combat simulations or be imported into an existing BWAPI-based StarCraft bot to provide additional AI functionality. UAlbertaBot currently uses SparCraft for combat simulation and combat decision making. 

  * [Introduction](SparCraft-Introduction)
  * [How to Download, Compile & Run] (SparCraft-Installation-Instructions)
    * [Compiling in Windows as part of a BWAPI StarCraft bot](SparCraft-Windows-Bot-Compilation)
    * [Compiling in Windows as a standalone executable](SparCraft-Windows-Standalone-Compilation)
    * [Compiling in Linux as a standalone executable](SparCraft-Linux-Standalone-Compilation)
  * [Run Experiments Now - Standalone Windows Executable](SparCraft-Standalone-Executable)
    * [Simulation Settings Instructions](SparCraft-Simulation-Settings)
  * [Artificial Intelligence Methods in SparCraft](SparCraft-Artificial-Intelligence)
  * [Simple SparCraft Coding Tutorial](SparCraft-Tutorial)

Here is a video (click to play) of a sample SparCraft experiment playing for battles of size 32 vs. 32 units. The visualization is written in OpenGL and is included in the SparCraft download:

[![](http://img.youtube.com/vi/Xpjp0sm2reE/maxresdefault.jpg)](http://www.youtube.com/watch?v=RRZ4Y5iuZsc)
[![](http://img.youtube.com/vi/Xpjp0sm2reE/0.jpg)](http://www.youtube.com/watch?v=Xpjp0sm2reE)

# BOSS

The StarCraft Build Order Search System (BOSS) is a StarCraft: BroodWar build order search and simulation package used to plan all build orders in UAlbertaBot. Its documentation is incomplete.

[![](http://img.youtube.com/vi/GhUUUVQBFRg/0.jpg)](http://www.youtube.com/watch?v=GhUUUVQBFRg)