It is quite easy to use SparCraft in your own bot! You can simply link it to your existing bot, or you can compile it yourself.

If you want to learn more about integrating AI systems into BWAPI bots, you can read our AIIDE 2012 paper: 

  * [Incorporating Search Algorithms into RTS Game Agents](https://skatgame.net/mburo/ps/aiide12ws-search.pdf)

### Headers

To use SparCraft, you must include its headers. Make sure your project includes the `SparCraft/source` directory, and from within your program use the following:

    #include "SparCraft.h"

### Compiling - Prerequisites

To compile SparCraft as a standalone Windows exe, you must have the following:

  * [Visual Studio 2013](http://msdn.microsoft.com/en-ca/vstudio) (or 2013)
  * BWAPI 4.1.2

### Compiling - Step By Step Instructions

To build `SparCraft.lib`:

1. Install Visual Studio 2013
2. Set BWAPI_DIR environment variable to your BWAPI folder
3. Launch Visual Studio 2013
4. Open `SparCraft/VisualStudio/SparCraft.sln`
5. Change Configuration to `Release` (if it isn't already)
6. Build `SparCraft` project (creates `SparCraft.lib`)
7. Build your bot while linking to `SparCraft.lib`