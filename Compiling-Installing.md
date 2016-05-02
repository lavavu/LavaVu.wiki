#Compiling LavaVu

##Dependencies
OpenGL: make sure you have up to date graphics drivers with development headers installed

Other dependencies are included or optional so shouldn't require installation

##Basic release build

    make -j4

The main executable is build in the ./bin subdirectory
It can be run with

    bin/LavaVu

##Build options

*PNG=1*

* Build with PNG image read/write support (requires libpng)

*TIFF=1*

* Build with TIFF image read/write support (requires libtiff)

*VIDEO=1* 

* Build with MP4 video output support (requires libavcodec,libavformat,libavutil from ffmpeg/libav)

*CONFIG=debug* 

* Debug build

*LIBDIR=/path/to/libs* 

* Adds lib path, can be used to point to a specific libGL location to use

