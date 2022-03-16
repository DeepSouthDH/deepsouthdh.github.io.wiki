This page contains information for getting up and running with deepsouthdh.github.io. It also contains information for pushing, branching, and merging.
***
## DeepSouth DH Installation
***
At its core, deepsouthdh.github.io is a jekyll site with a customized theme that gives it a unique feel. Please refer to the [DSDH technical notes](https://github.com/DeepSouthDH/deepsouthdh.github.io/wiki/DSDH-Technical-Notes) for more information about the theme and making changes to the site. 

To install deepsouthdh.github.io [navigate](http://www1.cs.columbia.edu/~sedwards/classes/2017/1102-spring/Command%20Prompt%20Cheatsheet.pdf) to the working directory of your choice and clone either the deepsouthdh.github.io or smithpapers.github.io repos, navigate into that directory, install the bundler gem, and install the remaining necessary gems. We will then start jekyll. 

The commands will look something like this:
```
cd /mydirectory/
git clone https://github.com/DeepSouthDH/deepsouthdh.github.io.git
cd deepdouthdh.github.io.git
gem install bundler
bundle install
bundle exec jekyll serve
```

At this point the jekyll site should be running at `http://127.0.0.1:4000/`

Please note, we only need to run `gem install bundler` and `bundle install` upon first cloning the repo. Otherwise we can simply run `bundle exec jekyll serve`

You are now free to make edits to the code. These changes will be reflected on your local instance. Once you are happy with your changes, please refer to our [git page](https://github.com/DeepSouthDH/deepsouthdh.github.io/wiki/Git-Github) for best deployment practices.