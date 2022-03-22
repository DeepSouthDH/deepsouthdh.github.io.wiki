This page includes information about git and github. It contains information about using the command line interface, branching, and some information about merging.
***
## Git / Github
***
If you're new to Git and Github, Github has put together robust [documentation](https://github.com/git-guides) for getting started on various systems. We would also like this [git guide](http://rogerdudler.github.io/git-guide/) as it visually explains concepts such as pulling, branching, and merging.

Github is useful as it allows us to work collaborative and across devices. Multiple members of the team and community can work in tandem on the code without the fear of overwriting previous versions. It also allows us keep a log of changes to the code. We can go back in time if errors are made and 'revert' back to previous versions of our project if problems arise.

The following document will walk through the basic git commands and should act as a refresher. Google is your friend here but please feel free to reach out if you get stuck. However, Github has also put together a useful [cheatsheet](https://education.github.com/git-cheat-sheet-education.pdf) to help keep their terms in order.

### Cloning / Pulling
* If starting fresh, you'll want to clone a new repository with `git clone "your repo" `
* If you already have a repo that you are working on, then you'll want to check your branch (`git branch -a`). If you are on the `main` or desired branch then you should be OK. If you'd like to switch to the main branch then you will type `git checkout main`
* Once you are on the desired branch you will type `git pull`. This will pull down and update your code with that from github. 

You can now make changes to your code, however, best practice is to make a branch. This is done with `git branch -b mynewbranch`

### Pushing / Merging
Once you are done with the feature or bug you are working on, you are ready to push your code back into the main branch. 
* `git add .` to add your updated code.
* `git commit -m "my message"` to tag your code.
* `git push origin mynewbranch` to push your code to your branch. 

You can then go to the github page and [merge the branch manually via the web](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/merging-a-pull-request)

***
Github has put together a useful page for [creating a site with Jekyll](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/creating-a-github-pages-site-with-jekyll). We've outlined the steps below, however, please consult the official documentation if you run into problems.

If you'd like to change URLs or create a new site (i.e. mynewsite.github.io):
* Create a new github account with your desired url (i.e. mynewsite)
* Create a new repo titled `mynewsite.github.io`
* Clone that repo locally and manually copy / paste the Collection Builder code into that folder (this will give you a stock CB site). Alternatively, you can paste in Smith builder code to get our flavor of CB.
* Go through the `gem install bundle` / `bundle install` / `bundle exec jekyll serve` steps to ensure that everything looks OK.
* Change the site URL in the _config.yml 
* Push your changes to git and follow steps 18-23 on the above guide.

Please feel free to reach out to me (Dan) if you run into problems with this!

