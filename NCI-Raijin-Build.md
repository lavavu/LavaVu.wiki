```
module purge
#module load dot pbs gcc/5.2.0 hdf5/1.8.14p python/2.7.11 python/2.7.11-matplotlib openmpi/1.8.4
module load underworld/2.3.0

#Requires a mesa build with llvmpipe, see: https://github.com/OKaluza/LavaVu/wiki/Headless-rendering#building-mesa-llvmpipe-on-nci-raijin
#export OPENGL_LIB=/projects/Underworld/mesa-17.1.5/build/linux-x86_64/gallium/targets/libgl-xlib/
#export OPENGL_INC=/projects/Underworld/mesa-17.1.5/include/GL
export OPENGL_LIB=/home/565/olk565/mesa-17.1.5/build/linux-x86_64/gallium/targets/libgl-xlib/
export OPENGL_INC=/home/565/olk565/mesa-17.1.5/include/GL

git clone http://github.com/okaluza/LavaVu
cd LavaVu

make -j8

#Xvfb :0 -screen 0 1600x1200x16&

#Problems with Xvfb creating global lock files on /tmp, turbovnc does not have this issue
module load turbovnc
killall Xvnc
vncserver -localhost -nolisten tcp -depth 24 -geometry 1600x1000
#Example, above command outputs actual display required
export DISPLAY=:5

#lavavu/LavaVu -p8080 test
#http://raijin.nci.org.au:8080

#Setup a virtualenv
cd ~
pip install --user virtualenv
.local/bin/virtualenv python-default

#Activate venv and run IPython
source python-default/bin/activate
pip install jupyter runipy nbconvert
cd LavaVu/
jupyter notebook --no-browser --ip 0.0.0.0
#Copy token and go to
#http://raijin.nci.org.au:8888/?token=TOKEN
```