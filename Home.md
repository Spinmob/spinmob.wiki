Welcome to the spinmob wiki!


Spinmob is designed as a quick interface for loading, saving, visualizing, and analyzing text-based data files.  It is free and cross-platform (Winodws, Mac and Linux). One can analyze and plot 100's of data files on the same set of axes with a single command line, e.g.

```python
>>> import spinmob as s
>>> s.plot.xy.files(xscript="c(0)", yscript="h('gain')*cos(c(1)+c(2)*a) where a=3")
```

will pop up a file dialog to select some data files, then plot some processed combination of data columns c() and header elements h() from each data set on the same set of axes. There is also a nonlinear fit routine for simultaneously fitting multiple datasets to a single set of parameters that you can test with this code:

```python
>>> f = spinmob.data.fitter()
>>> f.set_data()
>>> f.fit()
```

It will plot as you go. 

The code is "self documented", meaning "if you use spyder you can learn by trying and reading the help() / code tips on the command line". Andrew also promised he'll start writing a tutorial, but he should really focus on his postdoc.

If you would like to start using spinmob go through the tutorial [here](1. Getting Started)


We've moved development to git because [Andrew Jayich](http://www.google.ca/search?q=andrew+jayich) says it's the way to go and he has more time than [Jack Sankey](http://www.physics.mcgill.ca/~jack). You can find the old spinmob at google sites ([Old website](https://code.google.com/p/spinmob/)) for the time being, and the state of the old code is the Old_spinmob repository in this organization. The google site's wiki will give you an idea how stuff works, but there are API changes and other improvements underway.

Old website:



Anyway, this is definitely written by us (99.99% Jack Sankey) for us, but if it's useful, enjoy!
