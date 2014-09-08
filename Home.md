Welcome to the spinmob wiki!

Spinmob is designed as a quick interface for loading, saving, visualizing, and analyzing ascii data files.  It is free and cross-platform (Winodws, Mac and Linux). It can [analyze and plot 100's of data files](3. Plotting) on the same set of axes with a single command line, e.g.

```python
>>> import spinmob as s
>>> s.plot.xy.files(xscript="c(0)", yscript="cos(h('gain')*c(1)+c(2))")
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

Finally, there is a [host of time-saving shortcuts](5. Settings, Dialogs, Printing), and a [quick graphical interface builder](6. Easy GUI Generator (egg)).

The code is "self documented", meaning "if you use spyder you can learn by trying and reading the help() / code tips on the command line". If you would like to start using spinmob I recommend going through the [tutorial](1. Getting Started with Spinmob). Feel free to fix typos as you go!

We've moved development to git because [Andrew Jayich](http://www.google.ca/search?q=andrew+jayich) says it's the way to go and he has more time than [Jack Sankey](http://www.physics.mcgill.ca/~jack). You can find the old spinmob at google sites ([Old website](https://code.google.com/p/spinmob/)) for the time being, or in the Old_spinmob repository in this organization. 

Anyway, this is definitely written by us for us, but if it's useful, enjoy!