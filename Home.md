#Welcome to the LavaVu wiki!

## Running LavaVu on clusters, cloud instances or other machines without a display/GPU:

If limited to a machine without graphics hardware: in order to gain the fastest possible software rendering, use a virtual X display with the Mesa llvmpipe build. This is available by installing the packages below, it will use all available CPU cores resulting in much faster output. Slower than a real GPU but much better then single-core OSMesa.

###Additional packages required: (debian/ubuntu packages shown)

    xvfb libgl1-mesa-dri libgl1-mesa-glx

###Create an offscreen X display with xvfb:

    Xvfb :0 -screen 0 1600x1200x16&
    export DISPLAY=:0