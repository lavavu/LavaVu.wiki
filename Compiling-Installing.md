#Compiling LavaVu

##Dependencies
OpenGL: make sure you have up-to-date graphics drivers with development headers installed

Other dependencies are included or optional so shouldn't require installation

##Basic release build

    make -j4

The main executable is built in the ./bin subdirectory
It can be run with

    bin/LavaVu

##Build options

*LIBPNG=1*

* Use libpng instead of built in routines for PNG image read/write

*TIFF=1*

* Build with TIFF image read/write support (requires libtiff)

*VIDEO=1* 

* Build with MP4 video output support (requires libavcodec,libavformat,libavutil,libswscale from ffmpeg/libav)

*CONFIG=debug* 

* Debug build

*LIBDIR=/path/to/libs* 

* Adds lib path, can be used to point to a specific libGL location to use

##Python bindings
First you must install **Swig**, then run:

    make swig

Then you can load it from Python:
    
    python
    > import lavavu
    > lv = lavavu.Viewer()
    > lv.test()
    > lv.display()

To allow access from outside the install directory, add it to your python path, eg:

    export PYTHONPATH=${PYTHONPATH}:${HOME}/LavaVu

##IPython

To use the IPython notebook integration features of LavaVu you need to install a few python packages

 - pip install ipython jupyter

Optional but recommended:

 - pip install numpy scipy 

More detailed instructions here [[LavaVu and IPython Install Recipe]]
