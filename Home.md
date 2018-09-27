Welcome to the spinmob wiki!

Spinmob is designed as a high-level, concise, and easy-to-navigate library for acquiring, saving, loading, visualizing, and analyzing ascii data files. For example, the following nonlinear fit: 

![example](https://github.com/Spinmob/spinmob/wiki/4.-Fitting/background.PNG)

is produced with 3 lines of code. 

As with all python goodness, spinmob is free and cross-platform. Check out the "chapters" on the right-hand side of this page to get a feel for what it can do (and learn a bit about python itself if you're new).

### Installing Spinmob from scratch

The most reliable means of installing everything from scratch can be found in the [Python Bootcamp](https://github.com/Spinmob/spinmob/wiki/0.-Python-Boot-Camp) of this wiki. 

### Installing Spinmob into an existing python environment
If you have a working python installation and just want to install Spinmob (and its dependencies), you can do so with "pip" from your system's command line ("Terminal" in OSX/Linux, "cmd.exe" in Windows):
```
pip install numpy scipy matplotlib pyqtgraph spinmob
```
I do not recommend this approach, as system python installs are finicky and often your system relies on them in weird ways. You may also want to install spyder IDE, as discussed in the bootcamp.

### Upgrading Spinmob

When it is time to upgrade to the latest, you can type
```
pip install spinmob --upgrade --no-cache-dir
```
or, if you're [Thomas](http://www.physics.mcgill.ca/~brunner/), you can try
```
python -m pip install --upgrade --no-cache-dir
```



### Less-fancy, old method

If pip doesn't work for some reason, this is a sure-fire method: Create a "spinmob" folder in python's [site-packages directory](https://github.com/Spinmob/spinmob/wiki/0.-Python-Bootcamp#modules) and either clone the spinmob repository there or download / unzip. We highly recommend using a git client as described on the [contributing](https://github.com/Spinmob/spinmob/wiki/7.-Github-Clients-&-Contributing) page.
