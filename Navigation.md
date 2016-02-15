## Section Navigation

## Breadcrumbs

Breadcrumbs can be implemented using the following markup:

    <nav class="breadcrumb">
      <a href="http://beta.kent.local" rel="index">University of Kent</a>
      <a href="/news" rel="up">News Centre</a>
    </nav>

The Kent Theme contains a PHP helper that can be used to generate breadcrumbs. It can be invoked as follows in a PHP template as follows:

```
<?php
	KentThemeHelper::breadcrumb(array(
		'Home' => '/home',
		'About' => '/about'
	));
?>
```

## Sidebar Navigation

## In-page Vavigation (Jumplinks)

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

## Tabs

## Link To Top

## Link Lists Feature