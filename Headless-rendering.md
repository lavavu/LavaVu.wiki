## Running LavaVu on clusters, cloud instances or other machines without a display/GPU:

If limited to a machine without graphics hardware: in order to gain the fastest possible software rendering, use a virtual X display with the Mesa llvmpipe build. This is available by installing the packages below, it will use all available CPU cores resulting in much faster output. Slower than a real GPU but much better then single-core OSMesa.

### Additional packages required: (debian/ubuntu packages shown)

    xvfb libgl1-mesa-dri libgl1-mesa-glx

### Create an offscreen X display with xvfb:

    Xvfb :0 -screen 0 1600x1200x16&
    export DISPLAY=:0

### Building Mesa llvmpipe

If only an old or single-core version of Mesa is enabled you can build one fairly easily

Here are my steps from installing dependencies/building on an Ubuntu system for reference
(see also: http://www.mesa3d.org/install.html)

Install dependencies (probably missing some here, see link above)

    sudo apt-get install autoconf scons libedit-dev llvm-dev 

Download and extract

    wget ftp://ftp.freedesktop.org/pub/mesa/11.0.7/mesa-11.0.7.tar.gz
    tar xvf mesa-11.0.7.tar.gz
    cd mesa-11.0.7

Builds our own libGL that works with X11/glx apps

    scons build=release libgl-xlib

Must be linked in directly when building LavaVu, eg:

    make -j4 LIBDIR=$HOME/mesa-11.0.7/build/linux-x86_64/gallium/targets/libgl-xlib/

### Headless testing on OS X
The user must be logged in to the local machine or OpenGL will not work, this is an OS X limitation and can't be worked around unfortunately.  

The error message if not logged in will be something like:
```
RegisterApplication(), FAILED TO establish the default connection to the WindowServer, _CGSDefaultConnection() is NULL.
```