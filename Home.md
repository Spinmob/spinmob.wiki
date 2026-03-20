Welcome to the spinmob wiki!

Spinmob is designed as a high-level, easy-to-navigate library for acquiring, saving, loading, visualizing, and analyzing data. For example, the following nonlinear fit: 

![Example fit](https://github.com/Spinmob/spinmob/wiki/Home/fit.png)

is produced with the following commands:

```Python
# Import the library
import spinmob

# Create a fitter object
f = spinmob.data.fitter()

# Set the functions
f.set_functions('a*x*cos(b*x)+c', 'a=-0.2, b, c=3')

# Supply the data
f.set_data([1, 2, 3, 4, 5], [1.7, 2, 3, 4, 3], 0.115, xlabel='Time (s)', ylabel='Pants (mV)')

# Fit!
f.fit()
```

Check out the "chapters" on the right-hand side of this page to get a feel for what it can do (and learn a bit about python itself if you're new). By far the most popular features for new users are the fitting object (Chapter 4), the databox object (Chapter 2), and the GUI builder (Chapter 6). There are also a bunch of plotting shortcuts (Chapter 3) and a mess of random / potentially useful functions in spinmob.fun. All the code's documentation is readily accessible inside Spyder or your favorite IDE.

## Recommended method for installing everything

### 1. Install Python

**Windows:** Install Python 3 from the built-in Microsoft store. You can get it from [python.org](https://python.org) but then you have to mess with environment variables.

**Linux:** Linux usually comes with at least one Python3 environment installed. You can see which version you have with the command `python3 --version`. If you want to use a different version, you'll have to read about how to do this for your specific Linux distribution. You will also want to make sure the Python packages `venv` and `pip` are installed, so you can create virtual environments and install python packages. In Debian/Ubuntu variants, e.g., this is achieved with `sudo apt-get install python3-venv python3-pip`. 

### 2. Create Environment

At this point, it is a *very* good idea to create a new virtual environment, so that anything you do beyond this point will not affect the default Python installation. To create a virtual environment, open a command prompt and type something like
```
python3 -m venv my_new_environment
```
where `my_new_environment` can be replaced with whatever you like, e.g., `Python3_Spinmob`. This will create a directory of the same name with a fully self-contained python environment inside. If you want to remove this environment, just delete the folder.


### 3. Activate Your Environment
To interact with this environment on the command prompt, you need to "activate" it, every time:

 * **Windows:** From the command prompt (`cmd.exe`, not powershell), run the `activate` script with `path\to\my_new_environment\Scripts\activate.bat` (appropriately editing the path). From powershell, you must run `activate.ps1` in the same folder.
   * If you get a security error about running scripts being disabled, you may have to first unlock this with the command 
     `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`.
   * I so often want to activate my python environment that I created a windows shortcut pointing to `C:\Windows\System32\cmd.exe /K "C:\path\to\my\Activate.bat"` (and add it to my start menu / pin it there).

 * **Linux:** From the terminal, use the command `source my_new_environment/bin/activate` (appropriately editing the path). If you always want to use this Python environment in the terminal, you can add a similar command to your `.bashrc` script (or equivalent for non-Ubuntu-like distributions).

If it works, you will see the name of your activated environment in parenthesis before your prompt. 

### 4. Update `pip` and Get `wheel`

Sometimes an old version of pip is installed, and this can cause problems. It's a good idea to run 

```python -m pip install --upgrade pip``` 

to make sure it's at the latest version. It is also a good idea to make sure the Python package `wheel` is installed with 

```
pip install wheel
```

### 5. Install Spinmob and PyQt5

You can then install packages with `pip`. To get spinmob running, use
```
pip install spinmob
```
This will download and install spinmob and all its dependencies _except_ for the finicky "PyQt", which is responsible for creating graphics. We intentionally left this choice up to you, because you cannot have more than one installed at a time, and many people have their own preferred version. If you do not have a PyQt variant installed, you can install one as follows:
```
pip install PyQt5
```
On some (linux) systems importing spinmob will still fail, despite PyQt5 being present, complaining about libg or something. To rectify this, you may have to install `glib2-devel` or equivalent using `apt` or `zypper` or your distribution's package manager. Or dump your console's output into [claude](https://claude.ai) and ask it what happened. :)

You can quickly test if spinmob is installed properly by typing
```
python
```
then
```
>>> import spinmob
>>> spinmob.plot.xy.function()
```
which should pop up a plot of sin(x).


## Configuring VSCode (under construction)

I have found [VSCode](https://code.visualstudio.com/) to be the best development environment for all things Python. It is a general-purpose tool, however, so it takes a little initial effort to get it configured for Python.

### 1. Install Python / Jupyter Extensions & ipykernel

After installing VSCode, install the Python and Jupyter Extensions (published by Microsoft). The easiest way to do this is to click the extensions button, search for and install "Python" and "Jupyter", as shown below (the other related packages will be installed at the same time).

<img width="300" alt="extensions selector" src="https://github.com/user-attachments/assets/f28dd060-94b6-4620-9898-7a852be16f5c" />

Then, from your environment-activated console (see above), install `ipykernel` with

```
pip install ipykernel
```

### 2. Choose a Python interpreter

In order to run python scripts or commands, you need to tell VSCode which python environment to use. There are many ways to do this (e.g., `ctrl`-`shift`-`p` to bring up the command list, then start typing "interpreter" and look for a useful option), but here are some solid options:

#### Option 1: Set a default environment

Navigate the menus File -> Preferences -> Settings -> Extensions -> Python -> Default interpreter, and paste in the path to your favorite environment's python executable.

#### Option 2: Choose it every time

Before trying to run a script or create an interactive terminal (discussed below), you can choose your environment by clicking the little "Python" area at the bottom right of VSCode:

<img width="400" alt="python selector" src="https://github.com/user-attachments/assets/4ca1c5fa-522c-40cc-b884-0ca510bf212b" />


### 3. Shortcuts!

I highly recommend configuring some nice shortcut keys to launch interpreters, execute scripts, etc. To do so, navigate the menus File -> Preferences -> Keyboard Shortcuts. I would set up easy shortcuts for at least these commands:

 * Jupyter: Create Interactive Window
 * Jupyter: Run Current File in Interactive Window
 * Jupyter: Restart Kernel (resets all variables)

From an interactive window, you can import libraries and play with different python objects in real time, with code-completion tips. It's a beautiful thing and a great way to learn the language. :)



## Upgrading Spinmob

To upgrade Spinmob:
```
pip install spinmob --upgrade --no-cache-dir
```
or, if you're [Thomas](http://www.physics.mcgill.ca/~brunner/):
```
python -m pip install --upgrade --no-cache-dir
```


## Git clone / direct Installation

Spinmob is designed to work when cloned directly into site-packages. To help with development or get the bleeding-edge version, you can create a "spinmob" folder in python's [site-packages directory](https://github.com/Spinmob/spinmob/wiki/1.-Python-Boot-Camp#modules) and clone the spinmob repository there or download / unzip. We highly recommend using a git client as described on the [contributing](https://github.com/Spinmob/spinmob/wiki/8.-Github-Clients-&-Contributing) page. 
