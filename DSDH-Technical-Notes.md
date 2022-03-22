This page contains technical notes for deepsouthdh.github.io. This includes information about folder structure, jekyll themes, posts, etc.
***
## DeepSouth DH Technical Notes
***
deepsouthdh.dh.github.io is a [jekyll](https://jekyllrb.com/) site built using a unique theme, [startbootstrap-clean-blog](https://github.com/startbootstrap/startbootstrap-clean-blog). 

A few sporadic notes are below:

* Place images in assets directory
* The header of each individual markdown file contains information related to its title, layout, permalink, and background (header) image. Remember to include this information when creating a new page or post. See more detailed notes below.
* Look in home.html to edit number of posts that are displayed on home page
* Look in config.yml to edit things such as description, etc
* Because this site is a modified jekyll blog, google will solve most issues
* Remember to follow git commands (check which branch you are on before you pull or commit)
* PDFs do not generally display inline but png, jpegs, and tiffs should be fine. Also remember to check size before deployment.

***
To create a new post:
* Create a new .md file within deepsouthdh.github.io/_posts/ and title it "YYY-MM-DD-My-Post-Title.md"
* Ensure that the following header information is included:
```
---
title:  "My Post title"
date:   2021-12-15 20:51:21 -0500
author_profile: true
background: '/assets/images/test.png'
layout: post
---
```
Please feel free to change the background image and note that posts can be dated for the future or past.
***
To create a new page:
* Create a new .md file within deepsouthdh.github.io/ and title it "My-Page.md" 
* Ensure that the following header information is included:
```
---
title: "My Page"
permalink: /my-page/
layout: page
background: '/assets/images/mcj-photograph-EMPS-6-007.jpg'
alt: 'Sample alt text'
---
```
Please feel free to change the title, permalink, and background image.

* We'll also need to add the information for this new page to the `Navigation Bar` (aka nav-bar). To do so:
  * Navigate to `https://github.com/DeepSouthDH/deepsouthdh.github.io/blob/main/_includes/navbar.html` 
  * Within this html document, you'll notice a list of pages and an `href` link to each page. Simply copy and paste one of these nav-items and paste in your information. In the example above, we would have:
```
          <li class="nav-item">
            <a class="nav-link" href="{{"/my-page" | relative_url }}">My Page</a>
          </li>
```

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


