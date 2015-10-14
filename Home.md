Welcome to the spinmob wiki!

Spinmob is designed as a quick interface for loading, saving, visualizing, and analyzing ascii data files.  It is free and cross-platform (Winodws, Mac and Linux). It can [analyze and plot 100's of data files](3. Plotting) on the same set of axes with a single command line, e.g.

```python
>>> import spinmob
>>> spinmob.plot.xy.files(xscript="d[0]", yscript="cos(h('gain')*d[1]+d[2])")
```

This will pop up a file dialog to select some data files, and then plot some processed combination of data columns c() and header elements h() from each file on the same set of axes. 

There is also a [nonlinear fitting object](4. Fitting) for simultaneously fitting multiple data sets to a single set of parameters that you can test with code like this:

```python
>>> import spinmob as s
>>> f = s.data.fitter()
>>> f.set_data()
>>> f.fit()
```

It will plot as you go. 

Finally, there is a [host of time-saving shortcuts](5. Settings, Dialogs, Printing), and a [quick graphical interface builder](6. Easy GUI Generator (egg)) based on [pyqtgraph](http://www.pyqtgraph.org/).

The code is "self documented", meaning "if you use spyder you can learn by trying and reading the help() / code tips on the command line". If you are new to python, check out the [Python Bootcamp](0. Python Bootcamp), and if you would like to start using spinmob check out the [tutorial](1. Getting Started with Spinmob). Feel free to fix typos as you go!