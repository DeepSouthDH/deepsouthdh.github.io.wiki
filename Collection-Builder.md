This page includes technical documentation about Collection Builder(CB). Looks here for a description of CB and details about the code. It also gives high-level insight into where our code for smithpapers.github.io deviates from static CB. Finally, it includes a few notes about updating CB as information is added to the collection.
***
## Collection Builder
***
[CollectionBuilder](https://collectionbuilder.github.io/) (CB) is an open source tool for creating digital collection and exhibit websites that are driven by metadata and powered by modern static web technology.

This iteration of the project uses the CB's [Github Pages](https://collectionbuilder.github.io/gh/) template. This flavor of CB provides free hosting on Github Pages and allows our static Jekyll projects to link out MUW's [Athena Commons repository](https://athenacommons.muw.edu/). 

Because CB Github Pages template requires that images be hosted on github, some tweaks were necessary to allow for custom linkage. This allows for external links to Athena Commons and downloading of the fully-transcribed text. We also included optional CB features such as [TimelineJS](https://collectionbuilder.github.io/cb-docs/docs/advanced/timelinejs/). Finally, we made stylistic changes to the site that streamlined its design. More granular notes regarding the code of smithpapers.github.io can be found on the [Smith Papers Technical Notes Page](https://github.com/DeepSouthDH/deepsouthdh.github.io/wiki/Smith-Papers-Technical-Notes).
***
As information is added to the collection add them to `smithpapers.github.io/_data/smithpapers.csv`. The other `csv` files in the `_data` folder control the metadata fields displayed on the individual pages. Please consult the [CB Page Config](https://collectionbuilder.github.io/cb-docs/docs/customization/) for more information regarding particular pages.