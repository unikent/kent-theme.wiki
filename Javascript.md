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

### Page

Causes all trackers to register a pageview at the provided url.

Example: `window.KENT.kat.page(page_url)`

### Event
 Tracks an event. Category will be prefixed with w3beta, although this may be changed to the current site section once this moves to the CMS.

Event Category, action, label and value are as described in the [Google documentation](https://developers.google.com/analytics/devguides/collection/analyticsjs/events).

Example: `window.KENT.kat.event(category, action, label, value)`
*
## Social sharing icons

## Quickspot

## Attribution helper

## Slider

## Parallax

## Click to Interact

## Menu's