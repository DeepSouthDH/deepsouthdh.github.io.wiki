This is a guide to get up and running with both deepsouthdh.github.io and smithpapers.github.io. It is intended for new users and setting up a new computer.
***
### Set Up Guide
***
If this is your first time setting up deepsouthdh or the smithpapers, ensure that you have the following installed on your machine:

* Ruby (programming language necessary for Jekyll)
* Git (version control system)
* A Text editor

The Collection Builder team has put together robust documentation for installing the various software dependencies (namely Ruby and Git). Please check them out [here](https://collectionbuilder.github.io/cb-docs/docs/software/). 

A text editor is a program will allow us to make inline edits to our code. We suggest using Microsoft's [Visual Studio Code](https://code.visualstudio.com/) as it is open source and contains a number of useful features that streamline file organization, integration with git, and a command line interface. VS Code also provides a number of [tutorial videos](https://code.visualstudio.com/docs/getstarted/introvideos) which might be useful in getting started.

If you encounter any issues, Google is your friend! 

Feel free to reach out and we will try to help debug!
***
To begin, [navigate](http://www1.cs.columbia.edu/~sedwards/classes/2017/1102-spring/Command%20Prompt%20Cheatsheet.pdf) to the working folder of your choice and clone either the deepsouthdh.github.io or smithpapers.github.io repos, navigate into that folder, install the bundler gem, and install the remaining necessary gems. We will then start jekyll. 

The commands will look something like this:
```
cd /mydirectory/
git clone https://github.com/DeepSouthDH/deepsouthdh.github.io.git
cd deepdouthdh.github.io.git
gem install bundler
bundle install
bundle exec jekyll serve
```

At this point the jekyll site should be running at `http://127.0.0.1:4000/`. This is our "local instance" or "local server," it acts a "local" webpage where we can test, debug, and preview our website locally before its live. The changes made and saved to the jekyll code in our text editor will be reflected on this local page.

Please note, we only need to run `gem install bundler` and `bundle install` upon first cloning the repo. Otherwise we can simply run `bundle exec jekyll serve`

You are now free to make edits to the code. As stated above, these changes will be reflected on your local intance. Once you are happy with your changes, please refer to our [git page](https://github.com/DeepSouthDH/deepsouthdh.github.io/wiki/Git-Github) for best deployment practices.