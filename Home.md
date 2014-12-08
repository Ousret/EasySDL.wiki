ESDL is for EasySDL.
In order to use ESDL you need to have:

SDL, SDL_ttf, SDL_images, SDL_mixer lib installed.

ESDL work with Linux and Unix system such as Mac OS X and Ubuntu..
To build and install ESDL, follow these steps.

`make`
`sudo make install`

To build your code with ESDL, you need to add in yourfile.c

`#include <ESDL.h>`

And in your makefile set CFLAGS as
``sdl-config --libs --cflags` -lSDL_image -lSDL_ttf -lSDL_mixer -lESDL`
