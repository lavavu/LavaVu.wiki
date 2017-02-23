#LavaVu with IPython Notebooks install recipe  

First install pip if it is not already installed:

```
sudo easy_install pip
```

Using a python virtualenv (optional) keeps required packages isolated per project

```
pip install virtualenv
```

Create a virtual env called 'python-default' and activate it:

```
virtualenv python-default
source ~/python-default/bin/activate;
```

Install required packages, numpy and scipy are optional but recommended:

```
pip install ipython jupyter numpy scipy
```

Install Swig

**LINUX (Debian/Ubuntu)**

```
sudo apt-get install swig
```

**MAC**

(With Homebrew)
```
sudo brew install swig
```

(With Macports)
```
sudo port install swig
sudo port install swig-python
```

Install LavaVu and build with python bindings

```
git clone https://github.com/okaluza/LavaVu
cd LavaVu
make -j4
make swig
```

Test (ESC,ENTER to exit):

```
bin/LavaVu
```

Test with python (ESC,ENTER to exit):

```
python
> import lavavu
> lv = lavavu.Viewer()
> lv.test()
> lv.interactive()
```

Test with IPython in Jupyter, this will open the notebook interface in a web browser window
Example notebooks can be found in the 'notebooks' directory

```
jupyter notebook
```
(ctrl+c in terminal to exit)

Remember to activate the virtual env before using at a later time:
```
source ~/python-default/bin/activate;
cd ~/LavaVu
jupyter notebook
```