# Javascript Components

* [Debugging](#debugging)
* [Responsive utilities](#responsive-utilities)
* [KAT - Kent Analytics tracker](#kat---kent-analytics-tracker)
    * [Page](#page)
    * [Event](#event)
    * [Social](#social)
    * [g\_event](#g_event)
* [Social sharing icons](#social-sharing-icons)
* [Quickspot](#quickspot)
* [Attribution helper](#attribution-helper)
* [Load More] (#load-more)
* [Sliders](#slider)
* [Parallax](#parallax)
* [Click-to-interact](#click-to-interact)
* [Responsive Collapse](#responsive-collapse)
* [Menus](https://github.com/unikent/kent-theme/wiki/Javascript#menus)
    * [1\. The Audience bar](#1-the-audience-bar)
    * [2\. The Global nav](#2-the-global-nav)
    * [3\. Primary Navigation](#3-primary-navigation)
    * [4\. Sectional Navigation](#4-sectional-navigation)
* [Video Launchers](#video-launcher)

## Debugging
Setting `DEBUG` to true within the kent-theme's `.env` or manually setting `window.KENT.settings.debug` to true in JavaScript or via a browser console, will enable debugging behaviour in the majority of the kent-theme JavaScript components. 

Enabling this feature will cause components to output initialization data, as well logging key actions (such as breakpoint changes) to the browser's console.

Messages are output via the `window.KENT.log` method which will honour the `window.KENT.settings.debug` state.

## Responsive Utilities
The kent-theme uses the [responsive Bootstrap Toolkit](https://github.com/maciej-gurban/responsive-bootstrap-toolkit) to help make it easier for JavaScript to work with the theme's breakpoints.

The theme currently supports the `xs`, `sm`, `md`, `lg`, `xl`, `xxl` and `xxxl` breakpoints.

In addition to the default methods added by the tool-kit, the following events have also been added:

* `viewport:resize` - Fired whenever a resize takes place
* `viewport:change` - Fired whenever a resize moves between a breakpoint

## KAT - Kent Analytics Tracker
KAT is a utility method designed to make working with multiple Google analytics trackers a little easier. It can be accessed via `window.KENT.kat`.

It provides the following methods:

#### Page
Causes all trackers to register a page view at the provided URL.

```javascript
window.KENT.kat.page(page_url);
```

#### Event
Tracks an event. Category will be prefixed with `w3beta`, although this will need to be changed to the current site section once this moves to the CMS.

Event Category, action, label and value are as described in the [Google documentation](https://developers.google.com/analytics/devguides/collection/analyticsjs/events).

```javascript
window.KENT.kat.event(category, action, label, value);
```

#### Social
Registers a social action. Parameters match those in the [Google documentation](https://developers.google.com/analytics/devguides/collection/analyticsjs/social-interactions).

If target is not provided, `KAT` will use the current page `href`.

```javascript
window.KENT.kat.social(network, action, target);
```

#### g_event
The same as event, but without auto namespacing. This may be used for events that need to be tracked site wide.

## Social sharing icons
To change [standard social media icons](https://github.com/unikent/kent-theme/wiki/Typographic-Elements#social-media-links) in to a social share icons, just add the class `content-social-share`.

All icons must have the `name` attribute set to the social network the icon is for, as well as a class name of the same. 

The social share system currently only supports the following networks:

* Twitter
* Facebook
* LinkedIn (added by us)
* Google+
* Pinterest

## Quickspot

### Basic usage

Please see the [Quickspot documentation](https://github.com/thybag/quick-spot) for information on the options provided by the library.

Common Quickspot configuration options are grouped together in the [Kent-theme quickspot helper class](https://github.com/unikent/kent-theme/blob/develop/js/components/quickspot.js). This allows Quickspot instances to be set up just by adding the `data-quickspot-config` attribute to an input. The configuration to be used is specified by a `data-quickspot-config` option.

The currently supported configs are:

* default
* modules
* scholarships 
* all_courses
* ug_courses 
* pg_courses 

The `data-quickspot-target` attribute can be used to specify the id of a container class for the Quickspot results element.

### Advanced usage

Quickspot can also be used for creating full page listings (Such as on https://beta.kent.ac.uk/courses/undergraduate/search ). 

3 additional default configs exist to facilitate this;

* pg_courses_inline
* ug_courses_inline
* modules_inline

When these are used a number of additional advanced options can be specified on the quickspot element.

#### Auto filters.
`data-quickspot-filters` - Can be used to specified thee ID of a container, containing filters that will act on the results on this quickspot instance. Within the container all `select` elements with a `data-filter-col` will be automatically connected.

A connected select element will apply its filtered to the specified `data-filter-col` (this should be the internal name of the field), and will use the options value as its filtering criteria. The column acted on can be overwritten by an individual option by specifying an additional `data-filter-col` on it.

#### Auto filter list

A helper method to automatically list the applied filters can be toggled on via using the `data-quickspot-filter-text-target` attribute. This attribute should specify the id of the element where this text should be displayed.

#### Custom functionality hook

A custom callback can be configured by adding the method name to the `data-quickspot-callback` attribute. Thismethod will be called with the current quickspot instance passed in to it.

## Attribution helper
The attribution helper is a simple bit of logic used to show/hide attribution information on the camera icons on images. The logic is automatically added on any element with the `attribution` class.

Attribution classes should be placed within the `media-wrap` element of an image or video and must contain both the camera icon and a span containing any attribution information that needs to be toggled.

```html
<div class="attribution">
     <i class="kf-camera"></i>
     <span>Political Studies Association: Picture by <a href="#">Someone</a>. <a href="#">Attribution License</a></span>
</div>
```

Please see: https://github.com/unikent/kent-theme/wiki/Images-and-video#copyright-credit-and-license 


## Load More
Load more is tool for loading additional paginated content via ajax and rendering an appropriate template. Suitable for news or events features.
To use Load More add a `data-loadmore` attribute with an appropriate config value to a containing/wrapping element.
To create buttons/links that will trigger a page load add a `loadmore-btn` class to any element(s) within the `data-loadmore` element.
Results will be appended to any element(s) with a `loadmore-container` class within the `data-loadmore` element.
To display a loading indicator add a `loadmore-loader` class to an appripraite element, this will be shown and hidden automatically as appropriate.

General optional config via data attributes:

|data attribute | description | example value |
|---------|---------|-----------|
|preload  |loads a page of results on page load, for use where an initial page is not/cannot-be rendered server-side | any truthy value (defaults to false) |
|page     |initial page for pagination, set to a higher value if you are pre populating more than one page of results | integer, defaults to 1 (or 0 with preload enabled)|
|page-size |the size of a page to request | integer, default 4 |

Currently available configs and additional required/optional attributes are:

### News
Central News feed

|data attribute | description | required/optional | example value |
|---------|---------|-----------|---------------|
|category |filter using a specified category slug |optional|"kentlife" or "social" |
|tag      |fitler using a specified tag slug      |optional|"research" or "public-engagement" |
|exclude  |comma seperated list of post id's to exclude from results|optional| "1,2,3" |

### Blog
Posts from a particular blog on blogs.kent.ac.uk

|data attribute | description | required/optional | example value |
|---------|---------|-----------|---------------|
|blog     |the blog to select posts from |required|"webdev" or  "unseenit"|
|category |filter using a specified category slug |optional|"kentlife" or "social" |
|tag      |fitler using a specified tag slug      |optional|"research" or "public-engagement" |
|exclude  |comma seperated list of post id's to exclude from results|optional| "1,2,3" |

### Events
Events from a particular calendar from webtools.kent.ac.uk/events

|data attribute | description | required/optional | example value |
|---------|---------|-----------|---------------|
|calendar |the calendar to select events from |required|"central" or  "careers"|
|category |filter using a specified category slug |optional|"kentlife" or "social" |
|tag      |fitler using a specified tag slug      |optional|"research" or "public-engagement" |


## Slider
Sliders in the kent theme utilise the [Slick Carousel library](https://github.com/kenwheeler/slick/). Sliders are automatically created on any elements with the class `kent-slider` with slides having the class `kent-slide` and can load additional configuration via the data attribute `data-slider-config`.

The current pre-set configs are:

* Default
* profile_feature  _(for profile feature only)_
* card_panel _(responsive slider suitable for generic card panel with 4 cards)_

Please see https://github.com/unikent/kent-theme/wiki/Feature-panels#slider-feature-panel for examples of its use.

The responsive breakpoints used by this components can be adjusted by adding the below before the kent theme js is included.

```
window.KENT.settings.breakpoints = {
	'sm':   576,
	'md':   720,
	'lg':   940,
	'xl':   1140,
	'xxl':  1140,
	'xxxl': 1140
};
```

			

## Parallax
Parallax on the kent theme is handled via the [Stellar.js](http://markdalgleish.com/projects/stellar.js/docs/) library.

We use an additional [parallax helper class](https://github.com/unikent/kent-theme/blob/develop/js/components/paralax.js) in order to enhance the parallax's responsive behaviour - including deactivating it completely at certain breakpoints.

In order to create a parallax image, the following mark-up should be used:

```html
<div class="media-wrap-parallax" data-stellar-offset-parent="true">
	<img  data-stellar-ratio="0.7" class="card-img-bottom" src="path_to_image.jpg">
</div>
```

The `data-stellar-ratio` attribute can be a tweaked in order to provide a better effect on a given image, although the 0.7 is the standard default.

## Click to Interact
Disable pointer events (scrolling/zooming) on iframes within a container using the `.click-to-interact` class. Clicking the element will re-enable these features, while loss of focus will disable them again.

```html
<div class="click-to-interact"> 
    <iframe src="google maps"></iframe> 
</div>
```
## Responsive Collapse
Mirrors the behaviour of [Bootstrap Collapse](http://v4-alpha.getbootstrap.com/components/collapse/) in a breakpoint aware way.

Uses the `data-toggle="collapse_responsive"` attribute to enable behaviour, plus one of the following classes which tell it at which breakpoints to take effect

* `collapse-xl-down`
* `collapse-lg-down`
* `collapse-md-down`
* `collapse-sm-down`
* `collapse-xs-down`

## Menus
The kent theme menu chrome contains 4 primary navigation elements:

#### 1. The Audience bar
This is maintained in an external library. It is planned to provide user & context aware navigation for students and staff.

#### 2. The Global nav
This primarily only features on mobile, controlling both the primary search and menu tabs. On desktop it is still used in order to switch the main menu in to search mode.

Each menu will fire a `globalmenu:open` event when opened, and a `globalmenu:close` when closed. Each of this is passed with the toggled menu as its parameter.
Opening the global, audience or search menu on mobile breakpoints should disable scrolling.

Additionally the following options are available via the `window.KENT.global_nav` object.

* `openMainMenu`
* `closeMainMenu`
* `toggleMainMenu`
* `openSearchMenu`
* `closeSearchMenu`
* `toggleSearchMenu`

#### 3. Primary Navigation 
This menu provides the 3 top level links & the drop-downs found on every page of the site. On mobile, this menu is contained within the global navigation's hamburger menu, while on desktop it is always displayed.
On mobile scrolling should be disabled when the menu is open.

#### 4. Sectional Navigation
This provides local navigation for the current section of the site. 

- On desktop, menu items are displayed horizontally - if these options overflow to a new line, they are automatically hidden behind a toggle-able "more" menu item.
- On mobile, these are contained within a dropdown.

## Video launcher

The video launcher can be used to launch a video in a modal popup by simple providing a link to the video source. Here is an example of the markup needed to generate video launcher:

	<div class="media-wrap video-launcher">
		<div class="video-player">
        		<div data-video-id="H4tcJUQ1USw" data-type="youtube"></div>
    		</div>
		<img class="card-img-bottom" src="../media/images/sea-turtle.jpg">
	</div>

[Plyr](https://plyr.io/) is the video player being used to play videos.

As seen above, data attributed can be used to pass data to the video launcher as is required. The supported attributes are:
 * `data-transcript` - URL to video transcript if available
 * `data-mode` - this specifies how the launcher launches the video. Supported options are `inline` (default) and `modal` .
 * `data-fullscreen-down` - this specifies the minimam breakpoint at (and beyond) which the `mode` (above) will be forced into a `modal`. It defaults to `xs`.
 * `data-fullscreen-up` - this specifies the maximum breakpoint at (and beyond) which the `mode` (above) will be forced into a `modal`. It defaults to `xxl`.