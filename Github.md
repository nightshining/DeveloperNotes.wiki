## Github Submodules
* When adding code to a git repo you might be referencing some addons that you’re keep locally. In my case I’m working with addons specifically made to work with openframeworks.

Git users are constantly updating their projects with different versions and branches so it can be hard to remember exactly which branch you were using if you go back to try an build your code at a later date.

Submodules are very useful for this purpose. You can basically add a reference to other git repos within your own git repo. The code won’t actually live within your repo but it’s the reference for the git repo will be there for you to iniate later in time.

The following steps show how to do so:

**_Create Submodules:_**

* Go to directory of_v0.9.8_osx_release/apps/myNewapp
git submodule add [https://github.com/kylemcdonald/ofxCv.git](https://href.li/?https://github.com/kylemcdonald/ofxCv.git) addons/ofxCv
Now you should see a folder you just created with the code from the repo inside!
Install Submodules from fresh Clone:

* Go to directory you want clone git clone myReposCloneAddress
* Go to the base directory of the repo myReposCloneAddress
* Now while in the base directory:
* git submodule init
* git submodule update

You should now have all your addon folders filled with the code from the repos you made into submodules in the previous steps.

## Github Cloning
