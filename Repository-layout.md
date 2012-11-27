On this page a collection of branches in the repository. Each branch has its own purpose, so please keep the following information in mind, if you work with them.

## master
Master branch contains the latest stable version of CubeViz. You should use **this**, if you need a stable and well tested version. This includes functionality- and browser tests too. For information about supported browsers, have a look [Supported-browsers](https://github.com/AKSW/cubeviz.ontowiki/wiki/here). In general, we merge a stable develop-branch state into master branch. 

Git command to switch to this branch:
```
git checkout master
```

## develop
This branch contains the latest development version. It is (not fully!) tested, but contains cutting edge features, maybe you want to test. Would you like to play around with new hot features, than use this version. The develop branch is the origin for the master and release-extension branch, that means, that we develop and organize all files in here, and after it is well tested, we merge develop into master respectively release-branch. 

Git command to switch to this branch:
```
git checkout develop
```

## release-extension
Contains required scripts to build archives to provide installation packages. For further information, please look [here](https://github.com/AKSW/cubeviz.ontowiki/wiki/About-branch-release-extension).

Git command to switch to this branch:
```
git checkout release-extension
```

## Outdated branches

These tags provided outdated branch states and are only for the history-books. There is **no** further development in here!

Tag: **archive/refactoredPrototype**

Backup of the version from Open Data Portal project

Tag: **archive/serverSidePrototype**

Backup of the version from Tom-Michael Hesse, for his master thesis.