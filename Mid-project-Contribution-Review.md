Alex
- Experimented and implemented a co-ordinate systems based on indices of an array of pointers (to game objects) with the intention of making collision detection more efficient and to support efficient self-organising behaviour of bees

- Programmed procedural map generator, non-evenly distributed randomness, putting graphics on the screen, and generating a corresponding pointer array (see above about co-ordinate system) exploring different options for transparency (colorkeys and png support)

- Fixed an existing "outofbounds" bug (width and height values of programmableWorker were being cropped by the blit function. Created and passed a tempRect to resolve this)

- Made the world navigatable by pressing up down left and right keys 

- Pair programming session with Tony to implement pause functionality. Game can now be paused by pressing the P key and unpaused by pressing the P key again


Jamie
- Organised focus group at school to tailor product to target market

- Equal contribution to Powerpoint for first and second presentation

- Extensive recording of meeting notes in this wiki

- Creation of original art asset bee.png, and redrawing of existing bmps to reduce fringing in compensation for Matthew's script for 1-bit alpha channel implementation

- Produced a CMakeList for Mac OS allowing Mac OS building and development in an IDE and specified it to use only absolute paths for cross-platform compatibility. Perfectly utilises all desired libraries

- 2-3 days work on makefiles and libraries such as SDL_TTF and SDL_Image, allowing proper cleaning of built files, automatic moving of assets into bin folders (and with it, a more streamlined reorganisation of the repository's file structure), Windows 7 compatibility (due to backslash-based directories), linking of aforementioned libraries on Mac OS and Windows (port to lab machines aborted after hours of unresolved issues on Wed 11th Nov trying to integrate on Alex's Ubuntu system and lack of install permissions on lab machines)

- Fully integrated SDL_Image into game.c, making wrapper functions to error-check whether all files used by our project were loading correctly. Also set up debugging messages reporting absolute and relative directories. This feature aborted after time sink involved in setting up on all development platforms

Matt

Sam

Sarah

Tony

