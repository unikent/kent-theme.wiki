# Javascript Components

## Responsive Utilities

The kent theme uses the [responsive Bootstrap Toolkit](https://github.com/maciej-gurban/responsive-bootstrap-toolkit) to help make it easier for javascript to work with the themes breakpoints.

The theme currently supports the xs, sm, md, lg, xl, xxl and xxxl breakpoints.

In addition to the default methods added by the toolkit, the following events have also been added;

* `viewport:resize` - Fired whenever a resize takes place
* `viewport:change` - Fired whenever a resize moves between a breakpoint

## KAT - Kent Analytics Tracker
KAT is a utility method designed to make working with multiple Google analytics trackers a little easier. It can be accessed via `window.KENT.kat`.

It provides the following methods;

#### Page

Causes all trackers to register a pageview at the provided url.

```javascript
window.KENT.kat.page(page_url);
```

#### Event
 Tracks an event. Category will be prefixed with w3beta, although this may be changed to the current site section once this moves to the CMS.

Event Category, action, label and value are as described in the [Google documentation](https://developers.google.com/analytics/devguides/collection/analyticsjs/events).

```javascript
window.KENT.kat.event(category, action, label, value);
```

#### Social
Registers a social action. Parameters match those in the [Google documentation](https://developers.google.com/analytics/devguides/collection/analyticsjs/social-interactions).

If target is not provided, KAT will use the current page href.

```javascript
window.KENT.kat.social(network, action, target);
```

#### g_event
The same as event, but without auto namespacing. This may be used for events that need to be tracked site wide.

## Social sharing icons

To change [standard socialmedia icons](https://github.com/unikent/kent-theme/wiki/Typographic-Elements#social-media-links) in to a social share icons, just add the class `content-social-share`.

All icons must have the `name` attribute set to the social network the icon is for, as well as a classname of the same. 

The social share system currently only supports the following networks;

* Twitter
* Facebook
* linkedin (added by us)
* Google+,
* Pinterest

## Quickspot

## Attribution helper

## Slider

## Parallax

## Click to Interact

## Menu's