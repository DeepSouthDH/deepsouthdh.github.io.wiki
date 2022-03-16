This page includes information to get up and running with the smithpapers.github.io.
***
## Smith Family Papers Installation
***
smithpapers.github.io is a jekyll site that utilizes the (Collection Builder)[https://collectionbuilder.github.io/] theme to allow us to create digital collections. Please refer to the [Smith Papers technical notes](https://github.com/DeepSouthDH/deepsouthdh.github.io/wiki/smithpapers-Technical-Notes) for more information about Collection Builder and intricacies of the site. 

To install smithpapers.github.io [navigate](http://www1.cs.columbia.edu/~sedwards/classes/2017/1102-spring/Command%20Prompt%20Cheatsheet.pdf) to the working directory of your choice and clone the smithpapers.github.io repo, navigate into that directory, install the bundler gem, and install the remaining necessary gems. We will then start jekyll. 

The commands will look something like this:
```
cd /mydirectory/
git clone https://github.com/SmithPapers/smithpapers.github.io.git
cd smithpapers.github.io.git
gem install bundler
bundle install
bundle exec jekyll serve
```

At this point the jekyll site should be running at `http://127.0.0.1:4000/`

Please note, we only need to run `gem install bundler` and `bundle install` upon first cloning the repo. Otherwise we can simply run `bundle exec jekyll serve`

You are now free to make edits to the code. These changes will be reflected on your local instance. Once you are happy with your changes, please refer to our [git page](https://github.com/DeepSouthDH/deepsouthdh.github.io/wiki/Git-Github) for best deployment practices.