# Jungle Run

Jungle Run is a 2D endless-runner game written in C++ with the iGraphics framework. Collect coins, avoid monsters, and try to beat the high score.

## Requirements

- Windows
- Visual Studio 2013, or a Visual Studio version that supports the Visual C++ v120 toolset
- The iGraphics, GLUT, OpenGL, and GLaux dependencies included in the `B` project folder

## Build and run

1. Open `B.sln` in Visual Studio.
2. Select the **Debug** configuration and **Win32** platform.
3. Build and run the `B` project.

The game loads images, audio, and `highscore.txt` by relative path. Run it with the `B` folder as its working directory so those files can be found.

## Controls

- **Up arrow**: jump
- **Left / Right arrows**: move
- **S**: fire
- **M**: toggle music
- **B**: return to the menu
