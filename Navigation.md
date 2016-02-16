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

The Kent Theme contains a PHP helper that can be used to generate the entire header section of a site, including the section navigation. It can be invoked in a PHP template as follows:

```
<?php
	KentThemeHelper::header(
		array(
			'title' => "Kent Theme Demo - Story",
			'menu' => array(
				'Home' => '#',
				'Culture' => '#',
				'Environment' => '#',
				'Science' => '#',
				'Society' => '#',
				'Kent Life' => '#'
			),
			'meta' => array('title'=>'Story Demo Page - Kent Theme Beta'),
			'slim'=>true,
			'breadcrumb'=> false,
			'main_class' =>'content-page'
		)
	);
?>
```

The `menu` array item specifies an array of links to be added to the section nav.

## Breadcrumbs

Breadcrumbs can be implemented using the following markup:

    <nav class="breadcrumb">
      <a href="http://beta.kent.local" rel="index">University of Kent</a>
      <a href="/news" rel="up">News Centre</a>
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

It is a full-width component and therefore should not be placed inside a contained element.

## Tabs

TBA

## Link To Top

A back to top link can be implemented by adding a `back-to-top` link to an `<a>` tag. For example:

    <a href="#" class="back-to-top"><i class="kf-chevron-up"></i></a>


## Link Lists Feature

TBA