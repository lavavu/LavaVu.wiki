Package libosmesa6 in mesa-21.2.2 on Ubuntu 21.10 breaks OSMesa, also seems to be broken with latest updates on Ubuntu LTS 20.04

LavaVu will deadlock in OSMesaDestroyContext before exiting

Latest 21.3.0 seems to fix it

Workaround attempt for the automated builds
```
$ sudo add-apt-repository ppa:kisak/kisak-mesa
$ sudo apt update
$ sudo apt upgrade
$ apt-cache policy libosmesa6

libosmesa6:
  Installed: 21.2.5~kisak1~i
```

Still broken in this version

See test program https://gist.github.com/OKaluza/a05051fd63bdcffba91747c1771550cb

Issue: https://gitlab.freedesktop.org/mesa/mesa/-/issues/5643

Known working version in Ubuntu 20.04: (20.0.4)

```
sudo apt install libosmesa6=20.0.4-2ubuntu1 libosmesa6-dev=20.0.4-2ubuntu1 libglapi-mesa=20.0.4-2ubuntu1 mesa-common-dev=20.0.4-2ubuntu1 libglx-mesa0=20.0.4-2ubuntu1 libgl1-mesa-dri=20.0.4-2ubuntu1 libgl-dev=1.3.1-1 libglx-dev=1.3.1-1 libgl1=1.3.1-1 libglx0=1.3.1-1 libglvnd0=1.3.1-1
```



