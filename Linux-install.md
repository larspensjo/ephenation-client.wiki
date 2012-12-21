The following packages are needed. In Ubuntu 12.04, most of them are available directly through the package manager. Sometimes, the graphics drivers are not the latest. Make sure the proprietary drivers are enabled from NVIDIA or ATI/AMD. For example, use jockey-kde or jockey-gtk.

* g++
* OpenGL (don't remember the package name, freeglut will bring most of them)
* yajl (libyajl-dev)
* tinyxml (libtinyxml-dev)
* Alut (libalut-dev)
* libvorbis, libogg (libvorbis-dev)
* libXmu-dev
* libxi-dev
* fluid, libfltk1.3-dev
* glew 1.6.0+ (libglew-dev) (dowloaded separately) http://sourceforge.net/projects/glew/files/glew/1.6.0/
* glfw 2.7.1+ (libglfw-dev) (dowloaded separately) http://www.glfw.org/download.html
* libassimp-dev 2.0.863+dfsg-2 (with previous version of Ubuntu, this is not included)
* FreeType6 (libfreetype6-dev), used by libRocket.

Download libRocket from https://github.com/lloydw/libRocket.   
`cmake .`   
`make`   
`sudo make install`   
I had to do a `sudo ldconfig` also, to make sure the dynamically linked files were found.

Go back to ephenation-client/Source, and then do "make" to build (using Makefile). There is also a predefined project for Code::Blocks.