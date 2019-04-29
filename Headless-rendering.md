# Running LavaVu on clusters, cloud instances or other machines without a display/GPU:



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

### Building Mesa llvmpipe on NCI Raijin

This is what worked for me with Mesa 17.1.5:
```bash
wget https://mesa.freedesktop.org/archive/mesa-17.1.5.tar.xz
tar xvf mesa-17.1.5.tar.xz 
cd mesa-17.1.5
module load gcc/5.2.0
module load scons
module load python/2.7.11
pip install --user Mako

LLVM_BASE=/apps/llvm/4.0.0-gcc520
CPLUS_INCLUDE_PATH=${LLVM_BASE}/include:${CPLUS_INCLUDE_PATH}
LIBRARY_PATH=${LLVM_BASE}/lib:${PATH}
LD_LIBRARY_PATH=${LLVM_BASE}/lib:${LD_LIBRARY_PATH}
CPATH=${LLVM_BASE}/include:${CPATH}
PATH=${LLVM_BASE}/bin:${PATH}
LLVM_ROOT=${LLVM_BASE}
C_INCLUDE_PATH=${LLVM_BASE}/include:${C_INCLUDE_PATH}
LD_RUN_PATH=${LLVM_BASE}/lib:${LD_RUN_PATH}
LLVM_VERSION=4.0.0

scons build=release libgl-xlib
```

### Mesa 18
The Scons build no longer appears to support the target libgl-xlib...
```
ftp://ftp.freedesktop.org/pub/mesa/mesa-18.0.2.tar.gz  
sudo apt-get install autoconf scons libedit-dev llvm-dev bison flex python-mako pkg-config libexpat1-dev
./configure --enable-glx=gallium-xlib --with-gallium-drivers=swrast --disable-dri --disable-gbm --disable-egl
```

### Mesa 19
The Scons build seems to have been fixed so it's back to like before:
```
wget https://mesa.freedesktop.org/archive/mesa-19.0.3.tar.gz
tar xzvf mesa-19.0.3.tar.gz
cd mesa-19.0.3
sudo apt install scons libedit-dev llvm-dev bison flex python-mako pkg-config libexpat1-dev
scons build=release libgl-xlib -j5
ls build/linux-x86_64/gallium/targets/libgl-xlib/
```


