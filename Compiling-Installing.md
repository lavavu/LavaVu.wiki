#Compiling LavaVu
##Basic release build

    make -j4

The main executable is build in the ./bin subdirectory
It can be run with

    bin/LavaVu

##Build options

*PNG=1*

* Build with PNG image output support (requires libpng)

*VIDEO=1* 

* Build with MP4 video output support (requires libavcodec,libavformat,libavutil (ffmpeg))

*CONFIG=debug* 

* Debug build

*LIBDIR=/path/to/libs* 

* Adds lib path, can be used to point to a specific libGL location to use

