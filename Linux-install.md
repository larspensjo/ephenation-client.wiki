The following packages are needed. In Ubuntu 12.04, most of them are available directly through the package manager.

* g++
* OpenGL (don't remember the package name, freeglut will bring most of them)
* yajl
* tinyxml
* libalut
* libvorbis, libogg
* libXmu-dev
* libxi-dev
* fluid, libfltk1.3-dev
* libglew-dev 1.6.0 (dowloaded separately) http://sourceforge.net/projects/glew/files/glew/1.6.0/
* glfw 2.7.1 (dowloaded separately) http://www.glfw.org/download.html
* libassimp-dev 2.0.863+dfsg-2

Download libRocket from https://github.com/lloydw/libRocket.   
`cmake .`   
`make`   
`sudo make install`   

Then do "make" to build (using Makefile). There is also a predefined project for Code::Blocks.