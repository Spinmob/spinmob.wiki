Spinmob has some high-level functions to help it plot things quickly with pylab. You can also access all of it by typing "s.plot." and "s.tweaks" or "s.plot.tweaks" (same thing). All of pylab is also available via "s.pylab".

For example, if you want to quickly load a bunch of data files and plot column 0 versus column 2 on the same set of axes,

```python
>>> s.plot.xy.files(0,2)
```

will do the trick. If you want to quickly load a hundred data files and plot some scripted combination of columns and header elements, you could use something like

```python
>>> s.plot.xy.files('c(0)*1000', 'c(2)*cos(c(3))+h("Gain")')
```

(provided columns 0 through 3 exist, are the same length, and the header element "Gain" is a number)

If you have a bunch of files and want to plot one data point per file, this is also possible, with scripts like

```python
>>> s.plot.xy.files('max(d[0])','h(0)',marker='o')
```

Check out help(s.plot.xy.files) to learn about the various options. In fact, use help() for everything. This is where the bulk of the documentation lives.

## General Plotting 

Under s.plot there are a few other plotting functions I wrote to get things done quickly. It is possible to plot functions in 1d or 2d, data arrays in 1d or 2d, and more. 1d functions are relatively straightforward:

```python
>>> s.plot.xy.function('sin(x)')
>>> s.plot.xy.function(['sin(x)','5*cos(x*3)','sqrt(x)'], -1, 10)
```

It is possible to change the dependent variable using the kwarg 'p'. You can also define your own functions:

```python
>>> def my_f(x): return x**2
>>> s.plot.xy.function([my_f,'arcsin(x)'])
```

Similarly, in 2d

```python
>>> s.plot.image.function('sin(x*y)')
```

or define your own.

Once you have data plotted, there are a whole mess of functions to tweak these plots (most apply to 1d plots) found in 

```python
>>> s.plot.tweaks
```
or
```python
>>> s.tweaks
```
for short. Try, for example, set_all_line_attributes(), or shift(). 