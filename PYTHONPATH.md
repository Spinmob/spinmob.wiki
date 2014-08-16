Setting environment variables can be a tricky business.

# Windows


# OSX
One convenient way to set the path is to edit your .bash_profile to include a PYTHONPATH environment variable.  There are some syntax pitfalls to be aware of, but if you install spinmob in your site-packages directory.  

### Bash Setup

Go to your home directory in the Terminal
```bash 
$ cd 
```

See if you have a .bash_profile file
```bash
$ ls -al
```

If not, make one
```bash
$ touch .bash_profile
```

### Edit .bash_profile
If spinmob is installed in your site-packages folder (or elsewhere) we want to make sure that the directory is seen by your python path.  Edit your .bash_profile by adding the following lines (example for Python2.7 on OSX)

```bash
export PYTHONPTH=$PYTHONPATH:/usr/local/lib/python2.7/site-packages
```
For these changes to take effect you need to open a new Terminal window (or tab). This is because scripts in your .bash_profile are run when you open a new shell.  


### Checks
To see you indeed have set the correct path from your shell you can
```bash
$ echo $PYTHONPATH
```
Which should output something similar to this
```bash
/usr/local/lib/python2.7/site-packages
```

You can also open a python shell and look for the path that you have set in the list output from the following
```python
>>> import sys
>>> sys.path

```


_**pitfall warning:**_ 

If you have spaces around the "=" this will not work

