# Grid and Page Structure

## Bootstrap Grid

The kent-theme utilises the [Bootstrap grid system](http://v4-alpha.getbootstrap.com/layout/overview/) in order to structure its pages, as well as to layout the various components built within the theme.

We have extended the grid breakpoints to include **xxl** and **xxxl** breakpoints for targeting full width content at very large resolutions, the standard container size (see below does not grow beyond **xl** however).
(see [_variables.scss](https://github.com/unikent/kent-theme/blob/develop/scss/_variables.scss))

## Container Variants

We implemented two major container types, which we use in order to define our primary page structures.

* The container class `container` is used mostly for our section index pages. This is the standard bootstrap container, it provides a single column centered within the page that adjusts between fixed widths at different breakpoints becoming fluid at **xs**. Normally it is used mixed in with un-contained (full width) featured items.

* [Content](https://github.com/unikent/kent-theme/wiki/Content-page) and [Article](https://github.com/unikent/kent-theme/wiki/Article-page) pages denoted by the presence of the `content-page` class on their `<main>` tag, use a modified container. It includes a small left sidebar (for social icons) and a right sidebar for navigation elements and associated content. The primary column has been tweaked to try and provide an optimal text width across multiple responsive breakpoints, the container is fluid at all sizes. Again this container can be broken and restarted to allow for interspersed full width content. 

## Named Page Sections

### Audience bar / Kent bar



### Global Navigation

### Section Navigation

### Global Search

### Breadcrumbs

### Footer