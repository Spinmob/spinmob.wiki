Generally useful information about spinmob development.


### Code Structure


### Sourcetree
For OSX and Windows SourceTree is a nice GUI for working with git.  Unfortunately it doesn't exist for linux.

Download [SourceTree](http://www.sourcetreeapp.com/)

There are slight differences in how menu items are arranged between the mac and Windows versions of sourcetree.  On Mac a lot of the actions are hidden in the menu.  We'll follow the Windows convention below (search the menus if you can't find the corresponding button on OSX).

To start working on spinbmob you want to create a new repository.  Do this by pressing "New/Clone".   For the origin of this repository you want to copy the spinmob url from github:

https://github.com/Spinmob/spinmob.git

For the destination directory on your local computer you can select any directory that is in your pythonpath and create a spinmob folder to hold the spinmob git repository.

You can then start editing the code, making new branches, etc.  

After you have made edits that you would like to keep go back to SourceTree.  You should see a list of the files that you have modified (including new files that are created with a "?" symbol next to them).  You can then drag these files into the list of staged files.  Then press "Commit" and provide comments on the code edits.  To get the code back to the github repository press "Push".



### Editing spinmob code in a git directory created a while ago
Before  editing spinmob code on a branch that other people are working on (or are potentially working on) it is usually best to go to SourceTree and press "Pull" to get the latest code from the GitHub repository before making your new edits.

Really, branches, pull requests and merges are the next level here that will completely minimize conflicts.


### Branches



### Testing
