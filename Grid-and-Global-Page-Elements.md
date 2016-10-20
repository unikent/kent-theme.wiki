# Grid and Global page elements
* [Bootstrap Grid](#bootstrap-grid)
* [Container Variants](#container-variants)
* [Global Page Elements](#global-page-elements)
  * [Using the KentThemeHelper](#using-the-kentthemehelper)
  * [Header](#header)
  * [Footer](#footer)

## Bootstrap Grid
The kent-theme utilises the [Bootstrap grid system](http://v4-alpha.getbootstrap.com/layout/overview/) in order to structure its pages, as well as to layout the various components built within the theme.

We have extended the grid breakpoints to include **xxl** and **xxxl** breakpoints for targeting full width content at very large resolutions, the standard container size (see below does not grow beyond **xl** however).
(see [_variables_after.scss](https://github.com/unikent/kent-theme/blob/develop/scss/_variables_after.scss))

## Container Variants
We implemented two major container types, which we use in order to define our primary page structures.

* The container class `container` is used mostly for our section index pages. This is the standard bootstrap container, it provides a single column centered within the page that adjusts between fixed widths at different breakpoints becoming fluid at **xs**. Normally it is used mixed in with un-contained (full width) featured items.

* Content pages use a modified container (`content-container`) that is fluid at all sizes. This should contain a primary (`content-main`) column that has been tweaked to try and provide an optimal text width across multiple responsive breakpoints, and an optional right sidebar (`content-aside`) for navigation elements and associated content.
To span content across both columns use `content-full`.
Header markup should use `content-header` and should not be in a `content-container`.

```
<div class="content-header">
  <h1>HEADER CONTENT</h1>
</div>
<div class="content-container">
  <div class="content-full">FULL WIDTH</div>
  <div class="content-main">MAIN COLUMN</div>
  <div class="content-aside">SIDEBAR COLUMN</div>
</div>
```

There is also an option of a centered main column, when you do not want the right sidebar. This should not be used in combination with containers with a sidebar however.

```
<div class="content-container">
  <div class="content-main-centered">CENTERED MAIN COLUMN</div>
</div>
```

## Global Page Elements
The global page elements or theme's _chrome_ can be generated using the [unikent\kent_theme\KentThemeHelper](https://github.com/unikent/kent-theme/blob/develop/lib/theme-helper.php) class provided in this repository.

### Using the KentThemeHelper
You will need to include the [lib\bootstrap.php](https://github.com/unikent/kent-theme/blob/develop/lib/bootstrap.php) file from this repository.
The theme helper will attempt to resolve the base path/url to the public directory from which to serve assets etc. If you find this does not work in your environment or vhost you can configure a `.env` file in the root of your clone of the kent-theme repo.

An example `.env` file:
```
WEBROOT=//localhost/kent-theme/public/
```

### Header
The global page header including the [Audience Bar/Kent Bar](#), [Global Navigation](#), [Global Search](#), [Horizontal Section navigation](#) and the documents `<head>` including relevant `<meta>` tags, are all output using the `KentThemeHelper::header()` function.

This function takes and array of config options:

| Config Option    | Description    | Default    |
|------------------|----------------|------------|
| title            | The section title | 'Kent Theme Beta' |
| menu             | The menu items for the Horizontal Section navigation, this should be provided as an associative array in the format `array('link text'=>'link url','link 2'=>'url 2')` | array() |
| meta             | Meta information to be added as `<meta>` tags to the `<head>`, this should be provided as an associative array in the format `array('meta name'=>'meta content','meta 2'=>'content 2')` The values of `title`, `thumb` and `description` keys will be used to produce relevant meta for search engines and social syndication. | array('title'=> 'Kent Theme Beta', 'thumb'=>'[url to thumb](https://static.kent.ac.uk/pantheon/static/logos/logo-1200-1200.gif)') |
| theme            | The name of a theme colour variant to use. See [Colours](https://github.com/unikent/kent-theme/wiki/Colours#theme-colour-variants) | '' |
| head_markup      | Additional html to be appended to the `<head>` tag. | '' |
| slim             | Whether to use the slimmer section header | false |
| beta_bar         | Whether to show the beta bar | true |
| home_page        | Whether to render the special homepage header | false |
| section_nav      | Whether to Show the section header and navigation | true |

### Footer
The global page footer is output using the `KentThemeHelper::footer()` function.

This function takes a single optional argument that is a string of additional html to appended just prior to the `</body>` tag.
