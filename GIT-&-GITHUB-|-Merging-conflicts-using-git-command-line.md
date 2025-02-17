> [!TIP]
> **How to know that a conflict has occurred?** - Look towards the bottom of your pull request. If you have conflicts, you will this text on the UI: "This branch has conflicts that must be resolved". Also notice that the file(s) affected are mentioned too - That is where the conflict took place.

#

### What caused the conflict?

Someone who still had the version of the file(s) that contain old content, made changes to the same lines of code that you have changed in yours. Guess what? Maintainers of the original repo already added/merged that person's changes into the original repo's develop branch! - The reason why there's a conflict.

#

### Pull in new changes & sync your fork as usual

Switch to the develop branch:

````
git checkout develop
````

Pull in new changes from the upstream repo:

````
git pull upstream develop
````

Sync your fork:

````
git push origin develop
````

#

### Merge the conflicts

Switch/checkout back to your own branch, then run the command:

````
git merge develop
````

You should see something like this returned in your terminal:

````
... (branch-name | MERGING)

>>> Automatic merge failed; fix conflicts and then commit the result.
````

Go to the file(s) that have the conflict problem, edit as is needed.


#

### Add, commit and push your changes!

Add, commit and push as usual.


#

> [!TIP]
> Go back to your pull request, see that you no longer have "This branch has conflicts that must be resolved" on the UI.

