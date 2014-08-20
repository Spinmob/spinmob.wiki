# Installing and Running

#### 1. Install all the packages.

**All-in-one:** If you don't care about long downloads or hard drive space, you can also get all of the necessary packages with [Python(x,y)](https://code.google.com/p/pythonxy/). 

**Individual downloads:** Download and install [Python2.7](http://www.python.org/), [scipy and numpy](http://www.scipy.org), [matplotlib / pylab](http://matplotlib.sourceforge.net matplotlib), and [Spyder](https://bitbucket.org/spyder-ide/spyderlib Spyder).

**Installing spinmob:** Finally make a "spinmob" folder in python's site-packages or dist-packages directory and either clone the spinmob repository there or download / unzip.

#### 2. Start a Python shell.

I can't recommend the standard python shell that came with Spyder highly enough. IPython is coming along, but there are strange bugs and freezes for some reason in Spyder; we're working on this for sure.

#### 3. From the command line, import spinmob and start playing:
```python
>>> import spinmob as s
```

In general, the module is designed so that there are fewer, high-level functions organized in a heirarchy, and the library is meant to be learned by exploration on the command line. After importing, type "s." and see what pops up in the shell. To play with data-related functionality, type "s.data." and see what pops up. For plotting, "s.plot.", and so on. There is additional functionality hidden in the underscore libraries but I have not finished testing these functions and / or they are very low-level or weird. 

When I have just finished a new install, my first test is always this command:

```python
>>> s.plot.magphase.function()
```

This should pop up a magnitude and phase plot for the supplied (default) complex function 1/(1+1j*x). If it popped up, spinmob & all its dependencies are correctly installed.

