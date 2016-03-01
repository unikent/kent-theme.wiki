# Navigation
* [Section Navigation](#section-navigation)
* [Breadcrumbs](#breadcrumbs)
* [Sidebar Navigation](#sidebar-navigation)
* [In\-page Navigation (Jumplinks)](#in-page-navigation-jumplinks)
* [Nav Panel Feature](#nav-panel-feature)
* [Tabs](#tabs)
* [Link To Top](#link-to-top)
* [Link Lists Feature](#link-lists-feature)

## Section Navigation
A section navigation appears directly beneath the section header. The markup looks like so:

    <nav class="navbar-menu" id="navbar-menu" role="menu">
      <a role="menuitem" href="#">Home</a>
      <a role="menuitem" href="#">Culture</a>
      <a role="menuitem" href="#">Environment</a>
      <a role="menuitem" href="#">Science</a>
      <a role="menuitem" href="#">Society</a>
      <a role="menuitem" href="#">Kent Life</a>
    </nav>.

The Kent Theme contains a PHP helper that should (wherever possible) be used to generate the entire header section of a site, including the section navigation. See the [KentThemeHelper](https://github.com/unikent/kent-theme/wiki/Grid-and-Global-Page-Elements#using-the-kentthemehelper) section for instructions on how to use it.


## Breadcrumbs
Breadcrumbs can be implemented using the following markup:

    <nav class="breadcrumb">
      <a href="http://beta.kent.local" rel="index">University of Kent</a>
      <a href="/news" rel="up">News Centre</a>
    </nav>

Alternatively, the last link could made an unclickable lable by using a `<span>` instead of a `<a>`.

    <nav class="breadcrumb">
      <a href="http://beta.kent.local" rel="index">University of Kent</a>
      <span>News Centre</span>
    </nav>

The Kent Theme contains a PHP helper that can be used to generate breadcrumbs. It can be invoked in a PHP template as follows:

```
<?php
	KentThemeHelper::breadcrumb(array(
		'Home' => '/home',
		'About' => '/about'
	));
?>
```

## Sidebar Navigation
The sidebar navigation can be implemented using the following markup:

    <aside class="content-sidebar">
      <nav>
        <h3>See also</h3>
        <ul>
          <li><a href="#">Dr. Michael Fish</a></li>
          <li><a href="#">DICE</a></li>
          <li><a href="#">Professor Stephan Peckham</a></li>
        </ul>
      </nav>
      <nav>
        <h3>In the media</h3>
        <ul>
          <li>
            <a href="#">Squeek! Dolphins deciphered</a>
            <span>Guardian</span>
          </li>
          <li>
            <a href="#">Dolphin Sandwiches</a>
            <span>Sydney Morning Herald</span>
          </li>
        </ul>
      </nav>
      <div>
        <h3>Follow us</h3>
        <a title="twitter" href="https://twitter.com/unikentnews" class="social-link"><i class="kf-twitter"></i> @unikentnews</a>

      </div>
    </aside>

The sidebar should be a descendant of a `.content-page` class.

## In-page Navigation (Jumplinks)
Jumplinks can be implemented as follows:

    <nav class="jump-links">
      <a href="#">Link 1</a>
      <a href="#">Link 1</a>
      <a href="#">Link 1</a>
    </nav>

## Nav Panel Feature
A nav panel feature can be implemented using the following markup:
```
    <div class="card-panel  card-panel-tertiary nav-links-panel">
      <div class="card-panel-body">
        <nav role="menu">
          <a role="menuitem" href="//www.kent.ac.uk/about/">
            <span class="nav-link-title">Top 20 in the UK </span>
            <span class="nav-link-desc">We rank amongst the best in the UK.</span>
          </a>
          <a role="menuitem" href="//www.kent.ac.uk/courses/undergraduate/">
            <span class="nav-link-title">Undergraduate</span>
            <span class="nav-link-desc">Quality teaching with word-leading academics.</span>
          </a>
          <a role="menuitem" href="//www.kent.ac.uk/courses/postgraduate/">
            <span class="nav-link-title">Postgraduate</span>
            <span class="nav-link-desc">Affordable programmes with leading researchers.</span>
          </a>
          <a role="menuitem" href="//www.kent.ac.uk/internationalstudent/study-in-kent/">
            <span class="nav-link-title">Visit Kent</span>
            <span class="nav-link-desc">Stunning locations and safe, comfortable accommodation.</span>
          </a>
        </nav>
      </div>
    </div>
```
It is a full-width component and therefore should not be placed inside a contained element. See [Card Panel](https://github.com/unikent/kent-theme/wiki/Card-Panels) for further options.

## Tabs

Tabs use bootstrap's default markup and JS. See bootstrap docs [here](http://v4-alpha.getbootstrap.com/components/navs/#tabs) and [here](http://v4-alpha.getbootstrap.com/components/navs/#javascript-behavior).

Tabs can be configured to collapse to an accordion on smaller breakpoints by using the following markup.
```
<div class="container">
  <ul class="nav nav-tabs hidden-sm-down" role="tablist">
    <li class="nav-item">
      <a class="nav-link active" data-toggle="tab" href="#home" role="tab">Home</a>
    </li>
    <li class="nav-item">
      <a class="nav-link" data-toggle="tab" href="#profile" role="tab">Profile</a>
    </li>
    <li class="nav-item">
      <a class="nav-link" data-toggle="tab" href="#messages" role="tab">Messages</a>
    </li>
    <li class="nav-item">
      <a class="nav-link" data-toggle="tab" href="#settings" role="tab">Settings</a>
    </li>
  </ul>
  
  <div class="tab-content">
    <h3 class="tab-title hidden-md-up" data-toggle="collapse_responsive" data-target="#home" aria-controls="home" data-parent=".tab-content">Home</h3>
    <div class="tab-pane fade in active collapse-sm-down" id="home" role="tabpanel">Food truck fixie locavore....</div>
    <h3 class="tab-title hidden-md-up collapsed" data-toggle="collapse_responsive" data-target="#profile" aria-controls="profile" data-parent=".tab-content">Profile</h3>
    <div class="tab-pane fade collapse-sm-down" id="profile" role="tabpanel">Raw denim you probably haven't heard of ...</div>
    <h3 class="tab-title hidden-md-up collapsed" data-toggle="collapse_responsive" data-target="#messages" aria-controls="messages" data-parent=".tab-content">Messages</h3>
    <div class="tab-pane fade collapse-sm-down" id="messages" role="tabpanel">Etsy mixtape wayfarers, ethical wes...</div>
    <h3 class="tab-title hidden-md-up collapsed" data-toggle="collapse_responsive" data-target="#settings" aria-controls="settings" data-parent=".tab-content">Settings</h3>
    <div class="tab-pane fade collapse-sm-down" id="settings" role="tabpanel">Trust fund seitan letterpress, keytar...</div>
  </div>
</div>
```
Note the use of `hidden-sm-down` to suppress the tab navigation, combined with the addition of `tab-title` elements that use `hidden-md-up' and the [Responsive Collapse](https://github.com/unikent/kent-theme/wiki/Javascript#responsive-collapse) class `collapse-md-down` on the `tab-pane`'s To provide the accordion titles and behaviour.
These breakpounts can be adjusted to alter where this switch in behaviour occurs as desired.

## Link To Top
A back to top link can be implemented by adding a `back-to-top` link to an `<a>` tag. For example:

    <a href="#" class="back-to-top"><i class="kf-chevron-up"></i></a>

**Note**: This is not yet supported.

## Link Lists Feature
TBA
