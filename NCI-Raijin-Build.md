(work in progress 7/2019)
```
module purge
module load gcc/5.2.0 python3/3.6.7 mesa/11.2.2

#Setup a virtualenv
cd ~
pip install --user virtualenv
.local/bin/virtualenv -p python3 python3-default

#Activate venv
source python3-default/bin/activate

export OPENGL_LIB=/apps/mesa/11.2.2/lib/
export OPENGL_INC=/apps/mesa/11.2.2/include/

git clone http://github.com/okaluza/LavaVu
cd LavaVu

make -j8 OSMESA=1

---

#lavavu/LavaVu -p8080 test
#http://raijin.nci.org.au:8080

#Activate venv and run IPython
source python3-default/bin/activate
pip install jupyter runipy nbconvert
cd LavaVu/
jupyter notebook --no-browser --ip 0.0.0.0
#Copy token and go to
#http://raijin.nci.org.au:8888/?token=TOKEN
```