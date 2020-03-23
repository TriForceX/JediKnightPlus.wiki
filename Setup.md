Before start is highly recommend to use [JK2MV](https://jk2mv.org/downloads) to play the game and host dedicated servers, specially because **JK2MV** has multi-version support, lots of game improvements and fixes. For mod setup follow the next steps:

### Get the mod
1. Download the lastest mod **release** [here](https://github.com/TriForceX/JediKnightPlus/releases)
1. Go to `GameData` (the directory which holds `jk2mp.exe` or `jk2ded.exe` in the main game folder)
1. Unpack the `JediKnightPlus` folder into `GameData` directory
1. Now you are ready to play and host **Jedi Knight Plus Mod**

**Developer note:** You can compile the mod yourself just generating the project files and selecting `Build QVMs` solution on Windows Visual Studio, or using the `build-unix-qvms.sh` for Linux/OSX

### Server setup
1. To configure mod options edit the files which starts with `jkplus_<name>.cfg` for example `jkplus_server.cfg`
1. For *Windows* you can launch the server using the file `jkplus_launcher.exe` and follow the steps on it
1. Or you can launch the server in-game using **server setup** or using the **console** in *Windows*, *Linux* or *OSX*
1. For *Windows* use the following parameters: 
   - `C:\<path to jk2>\GameData\jk2mvded.exe +set fs_game JediKnightPlus +exec jkplus_server.cfg`
1. For *Linux* or *OSX* use the following parameters: 
   - `./jk2mvded +set fs_game JediKnightPlus +exec jkplus_server.cfg`
1. You can use any JK2 dedicated server binary on the previous steps: `jk2mp`, `jk2ded` or `jk2mvded`
1. That's it! Your server is now ready to host a **Jedi Knight Plus Mod** server