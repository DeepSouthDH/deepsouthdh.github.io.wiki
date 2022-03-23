This page contains technical notes about smithpapers.github.io. It contains information about collection builder, the folder structure, our code, etc.
***
## Smith Papers Technical Notes
***
The Smith Papers is a [jekyll](https://jekyllrb.com/) page that utilizes the [Collection Builder](https://collectionbuilder.github.io/) theme. Specifically, our project uses [Collection Builder's GH Pages](https://collectionbuilder.github.io/gh/) theme. It has been customized to meet our needs and thus has a few quirks. Specifically, we link directly to MUW's athenacommons rather than host the images on github and we include the ability to download transcribed text.

The Collection Builder team has put together robust [documentation](https://collectionbuilder.github.io/cb-docs/). Please look refer to their documentation if any of the following does not help.

* To update the data on site, change `_data/smithpapers.csv`
* To update the transcripts, change `objects/tanscripts_full.zip`
* To images should be placed in the `objects` directory


***
A truncated tree is below (snapshot taken on 3/16/22):
```
├── 404.html
├── Gemfile
├── Gemfile.lock
├── LICENSE
├── README.md
├── _config.yml
├── _data
│   ├── config-browse.csv
│   ├── config-map.csv
│   ├── config-metadata.csv
│   ├── config-nav.csv
│   ├── config-search.csv
│   ├── config-table.csv
│   ├── config-theme-colors.csv
│   ├── demo-metadata.csv
│   ├── metadata-template.csv
│   ├── smithpapers.csv
│   └── theme.yml
├── _includes
│   ├── cb
│   │   ├── about_the_about.md
│   │   ├── credits.html
│   │   └── feature_options.md
│   ├── collection-banner.html
│   ├── collection-nav.html
│   ├── data-download-modal.html
│   ├── feature
│   │   ├── alert.html
│   │   ├── audio.html
│   │   ├── button.html
│   │   ├── card.html
│   │   ├── cloud.html
│   │   ├── image.html
│   │   ├── jumbotron.html
│   │   ├── modal.html
│   │   ├── nav-menu.html
│   │   ├── pdf.html
│   │   ├── timelinejs.html
│   │   └── video.html
│   ├── foot.html
│   ├── footer.html
│   ├── head
│   │   ├── analytics.html
│   │   ├── head.html
│   │   └── page-meta.html
│   ├── image
│   │   └── featured-image.html
│   ├── index
│   │   ├── carousel.html
│   │   ├── data-download.html
│   │   ├── description.html
│   │   ├── documents.html
│   │   ├── featured-terms.html
│   │   ├── objects.html
│   │   └── time.html
│   ├── js
│   │   ├── browse-js.html
│   │   ├── cloud-js.html
│   │   ├── gallery-js.html
│   │   ├── item-js.html
│   │   ├── lunr-js.html
│   │   ├── map-js.html
│   │   ├── table-js.html
│   │   └── timeline-js.html
│   ├── nav-search-lunr.html
│   └── scroll-to-top.html
├── _layouts
│   ├── about.html
│   ├── browse.html
│   ├── cloud.html
│   ├── data.html
│   ├── default.html
│   ├── full-width-page.html
│   ├── home-infographic.html
│   ├── item.html
│   ├── map.html
│   ├── page.html
│   ├── search.html
│   ├── timeline.html
│   └── timelinejs.html
├── _sass
│   ├── _custom.scss
├── _site
├── assets
├── docs
│   ├── create-favicon.md
│   ├── create-thumbs.md
│   ├── google.md
│   ├── metadata-info.csv
│   └── metadata-template.csv
├── favicon.ico
├── index.md
├── objects
├── pages
│   ├── about.md
│   ├── browse.md
│   ├── data.md
│   ├── google-search.md
│   ├── item.md
│   ├── locations.md
│   ├── map.md
│   ├── search.md
│   ├── subjects.md
│   ├── timeline.md
│   └── timelinejs.md
└── sitemap.xml
```
A brief outline of this tree is below
```
* _data - contains the config csv files that control the look and feel of the site. It also contains the CSV, `smithpapers.csv` that contains the metadata for the site, links to AthenaCommons, and controls the information displayed on the site.
* _includes - contains html files that should be considered components of larger html files. These are headers, footers, tables, etc.
* _layouts - is where _includes files are compiled into base html pages.
* _sass - contains a number of _sass files but the only one we focus on is custom.scss. This file contains our custom scss and indicates where we have overwritten base CB scss
* _site - is the jekyll site. These files are overwritten by jekyll so making changes to them won't stick. 
* assets - contains files related to base CB. N.B. Don't put images here -- put them in /objects/
* docs - this is documentation related to CB. Good to review
* objects - Per [CB documentation](https://collectionbuilder.github.io/cb-docs/docs/objects/), this folder should hold all digital objects
* pages - these are markdown files for each page. They control text that is displayed on those pages. 
```