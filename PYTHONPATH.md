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
_**pitfall warning:**_ 

If you have spaces around the "=" this will not work

