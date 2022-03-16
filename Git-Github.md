This page includes information about git and github. It contains information about using the command line interface, branching, and some information about merging.
***
## Git / Github
***
If you're new to Git and Github, Github has put together robust [documentation](https://github.com/git-guides) for getting started on various systems. I also like this [git guide](http://rogerdudler.github.io/git-guide/) as it visually explains concepts such as pulling, branching, and merging.

The following document will walk through the basic git commands and should act as a refresher. Google is your friend here but please feel free to reach out if you get stuck.

### Cloning / Pulling
* If starting fresh, you'll want to clone a new repository with `git clone "your repo" `
* If you already have a repo that you are working on, then you'll want to check your branch (`git branch -a`). If you are on the `main` or desired branch then you should be OK. If you'd like to switch to the main branch then you will type `git checkout main`
* Once you are on the desired branch you will type `git pull`. This will pull down and update your code with that from github. 

You can now make changes to your code, however, best practice is to make a branch. This is done with `git branch -b mynewbranch`

### Pushing / Merging

Once you are done with the feature or bug you are working on, you are ready to push your code back into the main branch. To do so, `git add .` to add your updated code, `git commit -m "my message"` to tag your code, and `git push origin mynewbranch` to push your code to your branch. 

You can then go to the github page and merge the branch manually via their interface. 