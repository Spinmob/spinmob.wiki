Welcome to the spinmob wiki!

Spinmob is designed as a high-level, concise, and easy-to-navigate library for acquiring, saving, loading, visualizing, and analyzing ascii data files. For example, the following nonlinear fit: 

![example](https://github.com/Spinmob/spinmob/wiki/4.-Fitting/background.PNG)

is produced with 3 lines of code. 

As with all python goodness, spinmob is free and cross-platform. Check out the "chapters" on the right-hand side of this page to get a feel for what it can do (and learn a bit about python itself if you're new).

### Installing spinmob from its [pypi repository](https://pypi.python.org/pypi/Spinmob)

Spinmob requires python 2.7 or higher. If you've installed [Anaconda Python](https://store.continuum.io/cshop/anaconda/) or "pip", you can easily install spinmob from your operating system's terminal ("cmd.exe" in Windows or "Terminal" in OSX / Linux) with this command:

```
pip install spinmob
```
Spinmob also requires additional packages, as described in the "Getting Started" chapter. Anaconda includes everything you need but the latest pyqtgraph (version 0.10 or higher), which should also be installed with pip:
```
pip install pyqtgraph
```

You should now have the latest version of everything. When it is time to upgrade to the latest, you can type
```
pip install spinmob --upgrade --no-cache-dir
```
or, if you're [Thomas](http://www.physics.mcgill.ca/~brunner/), you can try
```
python -m pip install --upgrade --no-cache-dir
```



### Less-fancy, old method

If pip doesn't work for some reason, this is a sure-fire method: Create a "spinmob" folder in python's [site-packages directory](https://github.com/Spinmob/spinmob/wiki/0.-Python-Bootcamp#modules) and either clone the spinmob repository there or download / unzip. We highly recommend using a git client as described on the [contributing](https://github.com/Spinmob/spinmob/wiki/7.-Github-Clients-&-Contributing) page.
