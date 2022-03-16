This is a guide to get up and running with both deepsouthdh.github.io and smithpapers.github.io. It is intended for new users and setting up a new computer.
***
### Set Up Guide
***
If this is your first time setting up deepsouthdh or the smithpapers, ensure that you have the following installed on your machine:

* Ruby (programming language necessary for Jekyll)
* Git (version control system)
* A Text editor (we have a number of recommendations in our software section)

The Collection Builder team has put together robust documentation for installing the various software dependencies. Please check them out [here](https://collectionbuilder.github.io/cb-docs/docs/software/). 

If you encounter any issues, Google is your friend! 

Feel free to reach out and we will try to help debug!
***
To begin, [navigate](http://www1.cs.columbia.edu/~sedwards/classes/2017/1102-spring/Command%20Prompt%20Cheatsheet.pdf) to the working directory of your choice and clone either the deepsouthdh.github.io or smithpapers.github.io repos, navigate into that directory, install the bundler gem, and install the remaining necessary gems. We will then start jekyll. 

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