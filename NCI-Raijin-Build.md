```
module purge
module load gcc/5.2.0 python3/3.6.7 mesa/11.2.2

#Setup a virtualenv
cd ~
pip3 install --user virtualenv
.local/bin/virtualenv -p python3 python3-default

#Activate venv
source python3-default/bin/activate

pip install numpy

export OPENGL_LIB=/apps/mesa/11.2.2/lib/
export OPENGL_INC=/apps/mesa/11.2.2/include/

git clone http://github.com/okaluza/LavaVu
cd LavaVu

make -j8 OSMESA=1

---
time lavavu/LavaVu test image
time lavavu/LavaVu -z1 voltest image

#Activate venv and run IPython
source python3-default/bin/activate
pip install jupyter
export PYTHONPATH=${HOME}/LavaVu:$PYTHONPATH

jupyter notebook --no-browser --ip 0.0.0.0

#Copy port + token and go to
#http://raijin.nci.org.au:PORT/?token=TOKEN
```