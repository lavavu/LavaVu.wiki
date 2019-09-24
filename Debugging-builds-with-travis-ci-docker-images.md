https://stackoverflow.com/a/49019950/866759
```
#This is latest xenial from here: https://hub.docker.com/r/travisci/ci-sardonyx/tags/
#(Bionic will be another name, replace the sardonyx with tag from worker-info output)
docker run --name travis-debug -dit travisci/ci-sardonyx:packer-1564753982-0c06deb6 /sbin/init


docker exec -it travis-debug bash -l

cat /etc/issue

apt update
apt install libgl1-mesa-dev

su - travis

#Select a venv, several python versions available
source ~/virtualenv/python2.7/bin/activate

git clone https://github.com/lavavu/LavaVu
cd LavaVu
git submodule update --init

python setup.py install

cd ..
git clone --depth 1 https://github.com/lavavu/Testing
cd Testing/
export GALLIUM_DRIVER="llvmpipe";
export LV_ECHO_FAIL=1;
export LV_ARGS="-v";

Xvfb :0 -screen 0 1600x1200x16&

python runall.py
```