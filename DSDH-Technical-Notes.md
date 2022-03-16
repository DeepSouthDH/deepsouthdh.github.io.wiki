This page contains technical notes for deepsouthdh.github.io. This includes information about folder structure, jekyll themes, posts, etc.
***
## DeepSouth DH Technical Notes
***
deepsouthdh.dh.github.io is a [jekyll](https://jekyllrb.com/) site built using a unique theme, [startbootstrap-clean-blog](https://github.com/startbootstrap/startbootstrap-clean-blog). 

A few sporadic notes are below:

* Place images in assets directory
* Look in home.html to edit number of posts that are displayed on home page
* Look in config.yml to edit things such as description, etc
* Because this site is a modified jekyll blog, google will solve most issues
* Remember to follow git commands (check which branch you are on before you pull or commit)

***
A truncated tree (snapshot taken on 3/16/22) is below:

```
├── 404.html
├── Gemfile
├── Gemfile.lock
├── README.md
├── _config.yml
├── _includes
│   ├── footer.html
│   ├── google-analytics.html
│   ├── head.html
│   ├── navbar.html
│   ├── read_time.html
│   └── scripts.html
├── _layouts
│   ├── default.html
│   ├── home.html
│   ├── page.html
│   └── post.html
├── _posts
│   ├── 2021-12-15-Smith-Papers.md
│   └── 2022-2-23-workshop-post.md
├── _sass
│   └── styles.scss
├── _site
├── about.md
├── assets
│   ├── images
│   ├── main.scss
│   ├── scripts.js
│   └── vendor
│       ├── bootstrap
│       └── startbootstrap-clean-blog
├── contact.html
├── events.md
├── index.html
├── posts
│   └── index.html
├── projects.md
└── resources.md
```


