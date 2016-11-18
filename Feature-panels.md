 * [Standard feature panel](#standard-feature-panel) - [_Pattern_](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#standard-feature-panel)
 * [Call to action panel](#call-to-action-panel) - [_Pattern_](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#call-to-action-panel)
 * [Video feature panel](#video-feature-panel) - [_Pattern_](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#video-feature-panel)
 * [Search feature panel](#search-feature-panel) - [_Pattern_](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#search-feature-panel)
 * [Map feature panel](#map-feature-panel) - [_Pattern_](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#map-feature-panel)
 * [Split media feature panel](#split-media-feature-panel) - [_Pattern_](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#split-media-feature-panel)
 * [Parallax feature panel](#parallax-feature-panel) - [_Pattern_](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#parallax-feature-panel)
 * [Slider feature panel](#slider-feature-panel) - [_Pattern_](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#slider-feature-panel)
 * [Hero feature panel](#hero-feature-panel) - [_Pattern_](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#hero-feature-panel)
 * [Half width image feature](#half-width-image-feature) - [_Pattern_](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#half-width-image-feature)
 * [Social media feature](#social-media-feature) - [_Pattern_](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#social-media-feature)
 * [Individual profile feature](#individual-profile-feature) - [_Pattern_](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#individual-profile-feature)
 * [Editorial feature panel](#editorial-feature-panel) - [_Pattern_](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#editorial-feature-panel)
 * [Profile feature panel](https://github.com/unikent/kent-theme/wiki/Profile-feature) - [_Pattern_](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#profile-feature-panel) 
 * [Impact statement](#impact-statement) - [_Pattern_](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#impact-statement)


## [Standard feature panel](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#standard-feature-panel)

A standard feature panel is created with a [Overlay Card](https://github.com/unikent/kent-theme/wiki/Cards#overlay-cards) containing a [Card Title Wrap](https://github.com/unikent/kent-theme/wiki/Cards#card-title-wrap).
A [Card Image Overlay](https://github.com/unikent/kent-theme/wiki/Cards#card-image-overlays) is used for a subtitle and as a secondary link. Note the use of `card-subtitle` on an `<h3>` to remain semantically separate from the `card-title` on the `<h2>`.
The footer links must be `chevron-link`'s inside a `card-footer` element. These will be distributed evenly as a single row on desktop and collapse into a list with a more button like styling on smaller breakpoints.

To control which portion of the image is focused on when letter boxing is applied to the media wrap, an image alignment class can be added to the image. `card-img-top` or `card-img-bottom` to focus on the top or bottom, while the standard `card-img` will use the center.

```
<div class="card card-overlay">
  <div class="card-body">
    <div class="card-title-wrap card-title-wrap-link pull-right">
        <a class="card-title-link" href="#">
            <h2 class="card-title">Block heading</h2>
        </a>
        <a class="faux-link-overlay" href="#" aria-hidden="true">Block heading</a>
        <p class="card-text">Block description text</p>
    </div>
    <div class="card-media-wrap">
      <img class="card-img-bottom" src="/media/images/students.jpg">
    </div>
    <a href="#" class="card-img-overlay-bottom">
      <h3 class="card-subtitle chevron-link">Overlay subtitle</h3>
      <p class="card-text">Overlay description.</p>
    </a>
  </div>
  <div class="card-footer">
    <a href="#" class="chevron-link">Related link</a>
    <a href="#" class="chevron-link">Related link</a>
    <a href="#" class="chevron-link">Related link</a>
    <a href="#" class="chevron-link">Related link</a>
  </div>
</div>
```
![](https://cloud.githubusercontent.com/assets/9929369/13391170/bc774c94-deca-11e5-98d6-6dfe80fb086e.png)

## Call to action panel
A [Standard feature panel](#standard-feature-panel) can easily add a call to action using a [Card Image Overlay Centered](https://github.com/unikent/kent-theme/wiki/Cards#card-image-overlays), note the addition of the `card-img-overlay-tinted` class to ensure a good contrast.

```
<div class="card card-overlay">
  <div class="card-body">
    <div class="card-media-wrap">
      <img class="card-img" src="/media/images/students.jpg">
    </div>
    <div class="card-img-overlay-centered card-img-overlay-tinted">
      <div class="text-xs-center">
        <h2 class="card-subtitle">Call to action! A catchy statement</h2>
	<p class="card-text">more information about stuff you can do.</p>
	<br>
	<p><a href="#dostuff" class="btn btn-primary">Do Stuff</a></p>
	</div>
      </div>
    </div>
</div>
```
![call to action panel](https://cloud.githubusercontent.com/assets/9929369/16114329/9321ff2c-33b8-11e6-8833-5622c77ad49a.png)

## Video feature panel

Video panels can be created to play inline or pop up. For inline playing a panel must also have the `card-media-inline` wrapper class.

```
<div class="card card-overlay card-media-inline">
	<div class="card-body">
		<div class="card-title-wrap card-title-wrap-link pull-right">
			<a href="//www.kent.ac.uk/news/kentlife/8331/food-for-thought-over-the-holiday-season-think-kent" class="card-title-link"><h2 class="card-title">Thinkers with global impact</h2></a>
			<p class="card-text">Think Kent is a series of short, inspiring lectures showing our world-changing research.</p>
			<a href="//www.kent.ac.uk/news/kentlife/8331/food-for-thought-over-the-holiday-season-think-kent" class="faux-link-overlay" aria-hidden="true">Thinkers with global impact</a>
		</div>

		<div class="card-media-wrap video-launcher">
			<div class="video-player">
				<div data-video-id="H4tcJUQ1USw" data-type="youtube"></div>
			</div>
			<img src="media/images/thinkkent-16x9.jpg" class="card-img" alt="Dr Stephen Lowry holding a model of a comet">
		</div>

		<div class="card-img-overlay-bottom">
			<h3 class="card-subtitle">Dr Stephen Lowry</h3>
			<p class="card-text">Comet imaging during the Rosetta mission</p>
		</div>
	</div>
</div>
```

For more information on using the `video-launcher` classes please see the [Standard video](https://github.com/unikent/kent-theme/wiki/Images-and-video#video) and [Javascript documention](https://github.com/unikent/kent-theme/wiki/Javascript#video-launcher)

## [Search feature panel](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#search-feature-panel)
A [Standard feature panel](#standard-feature-panel) can easily include a search form by using a [Card Image Overlay](https://github.com/unikent/kent-theme/wiki/Cards#card-image-overlays) with a form inside.
```
<div class="card card-overlay">
  <div class="card-media-wrap">
    <img class="card-img-bottom" src="/media/images/scientist-16x9.jpg">
  </div>
  <div class="card-img-overlay-bottom">
    <form>
      <div class="form-group">
        <label for="search" class="sr-only">Search</label>
        <div class="input-group input-group-lg">
          <input type="search" class="form-control" id="search" name=""search" placeholder="Search undergraduate courses">
          <span class="input-group-btn">
            <button type="submit" class="btn btn-accent btn-icon"><span class="kf-fw kf-search"></span></button>
          </span>
        </div>
      </div>
    </form>
  </div>
</div>
```
![search-panel](https://cloud.githubusercontent.com/assets/9929369/13392632/d68a933a-ded3-11e5-807d-e7ccca0edab9.png)

## [Map feature panel](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#map-feature-panel)
A [Standard feature panel](#standard-feature-panel) can easily replace its image with an interactive map by simply using an `iframe` within the [appropriate wrapping elements](https://github.com/unikent/kent-theme/wiki/Cards#card-media-wrap-card-embed-wrap). Note the use of [click-to-interact](https://github.com/unikent/kent-theme/wiki/Javascript#click-to-interact) to preserve page scrolling, and appropriate [embed classes](http://v4-alpha.getbootstrap.com/components/utilities/#responsive-embeds) to ensure the iframe is responsive.
```
<div class="card card-overlay">
  <div class="card-title-wrap card-title-wrap-link pull-left">
    <h2 class="card-title">Local thinking, global impact</h2>
    <p class="card-text">Through our European centres and partnerships with universities around the world, we are engaged in collaborative research - empowering the community, changing the world.</p>
  </div>
  <div class="card-media-wrap">
    <div class="card-embed-wrap embed-responsive embed-responsive-2_5by1 click-to-interact">
      <iframe class="embed-responsive-item" src="https://www.google.com/maps/d/embed?mid=ziomgBMrnTMA.ktkmY8mmBPqE" allowfullscreen=""></iframe>
    </div>
  </div>
</div>
```
![map-feature](https://cloud.githubusercontent.com/assets/9929369/13392809/3b5aa63c-ded5-11e5-8307-d9006d2f6505.png)

## [Split media feature panel](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#split-media-feature-panel)
A feature panel including two side-by-side media items can easily be created using an [Overlay Card](https://github.com/unikent/kent-theme/wiki/Cards#overlay-cards) combined with a [Split Card](https://github.com/unikent/kent-theme/wiki/Cards#split-cards).
Note that the [Card image overlay](https://github.com/unikent/kent-theme/wiki/Cards#card-image-overlays) in this example is outside of the `card-split` element meaning it overlays both elements.
```
<div class="card card-overlay">
  <div class="card-body">
    <div class="card-title-wrap card-title-wrap-link pull-right">
      <h2 class="card-title">Video and slider</h2>
      <p class="card-text">Not happy with just a video or a slider? now you can have both!!!</p>
    </div>
    <div class="card-split">
      <div class="card-half">
        <div class="media-wrap video-launcher" data-transcript="#">
		<div class="video-player">
			<div data-video-id="33eohY6Rmc4" data-type="youtube"></div>
		</div>
        	<img class="card-img-bottom" src="/media/images/sea-turtle.jpg" alt="some text">
        </div>
      </div>
      <div class="card-half">
        <div class="kent-slider">
          <div class="kent-slide">
            <div class="card-media-wrap">
              <img class="card-img-bottom" src="/media/images/world-4x3.jpg">
            </div>
          </div>
          ...
        </div>
      </div>
    </div>
    <a href="#" class="card-img-overlay-bottom card-overlay-inline-sm">
      <h3 class="card-subtitle">A sub title</h3>
      <p class="card-text">This content is shorter.</p>
    </a>
  </div>
  <div class="card-footer">
    <a href="#" class="chevron-link">Card link</a>
    <a href="#" class="chevron-link">Another link</a>
    <a href="#" class="chevron-link">More linkage</a>
    <a href="#" class="chevron-link">Another link</a>
  </div>
</div>
```
![split-media-feature](https://cloud.githubusercontent.com/assets/9929369/13395908/8feb8a40-dee9-11e5-86e9-d278c462ccdb.png)
## [Parallax feature panel](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#parallax-feature-panel)
A [Standard feature panel](#standard-feature-panel) can easily add a parallax effect to its image by replacing the `card-media-wrap` class with `media-wrap-paralax` and appropriate attributes on this element and the contained image. See [Parallax](https://github.com/unikent/kent-theme/wiki/Javascript#parallax)
```
<div class="card card-overlay">
  <div class="card-body">
    <div class="card-title-wrap card-title-wrap-link pull-right">
      <h2 class="card-title">Global networks</h2>
      <p class="card-text">Our strong international impact is based on our external networks, partnerships with leading universities in Europe and around the world.</p>
    </div>
    <div class="media-wrap-paralax" data-stellar-offset-parent="true">
      <img data-stellar-ratio="0.7" class="card-img-bottom" src="/media/images/global-buildings-4x3.jpg">
    </div>
    <a href="#" class="card-img-overlay-bottom">
      <h3 class="card-subtitle chevron-link">International partnerships</h3>
      <p class="card-text">Collaboration across the globe.</p>
    </a>
  </div>
  <div class="card-footer">
    <a href="#" class="chevron-link">Related link</a>
    <a href="#" class="chevron-link">Related link</a>
    <a href="#" class="chevron-link">Related link</a>
    <a href="#" class="chevron-link">Related link</a>
  </div>
</div>
```


## [Slider feature panel](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#slider-feature-panel)
A slider feature is a modification of a [Standard feature panel](#standard-feature-panel). The single `card-media-wrap` is replaced with a series of `kent-slide`'s contained in a `kent-slider`. Note each slide can have a separate [Card Image Overlay](https://github.com/unikent/kent-theme/wiki/Cards#card-image-overlays) to enable a heading on each slide.
```
<div class="card card-overlay">
  <div class="card-body">
    <div class="card-title-wrap card-title-wrap-link">
      <h2 class="card-title">Stunning locations</h2>
      <p class="card-text">We have inspirational study locations, and in addition students can choose to study abroad as part of their degree.</p>
    </div>
    <div class="kent-slider">
      <div class="kent-slide">
        <div class="card-media-wrap">
          <img class="card-img-bottom" src="/media/images/colyer-fergusson-16x9.jpg">
        </div>
        <div class="card-img-overlay-bottom card-overlay-inline-xs">
          <h3 class="card-subtitle">A sub title</h3>
          <p class="card-text">This content is shorter. This content is shorter. This content is shorter.</p>
        </div>
      </div>
      <div class="kent-slide">
        <div class="card-media-wrap">
          <img class="card-img-bottom" src="/media/images/dockyard-16x9.jpg">
        </div>
        <div class="card-img-overlay-bottom card-overlay-inline-xs">
          <h3 class="card-subtitle">A sub title</h3>
          <p class="card-text">This content is shorter. This content is shorter. This content is shorter.</p>
        </div>
      </div>
      <div class="kent-slide">
        <div class="card-media-wrap">
          <img class="card-img-bottom" src="/media/images/library-16x9.jpg">
        </div>
        <div class="card-img-overlay-bottom card-overlay-inline-xs">
          <h3 class="card-subtitle">A sub title</h3>
          <p class="card-text">This content is shorter. This content is shorter. This content is shorter.</p>
        </div>
      </div>
      <div class="kent-slide">
        <div class="card-media-wrap ">
          <img class="card-img-bottom" src="/media/images/landscape-canterbury-16x9.jpg">
        </div>
        <div class="card-img-overlay-bottom card-overlay-inline-xs">
          <h3 class="card-subtitle">A sub title</h3>
          <p class="card-text">This content is shorter.</p>
        </div>
      </div>
    </div>
  </div>
  <div class="card-footer">
    <a href="#" class="chevron-link">Related link</a>
    <a href="#" class="chevron-link">Related link</a>
    <a href="#" class="chevron-link">Related link</a>
    <a href="#" class="chevron-link">Related link</a>
  </div>
</div>
```
![slider](https://cloud.githubusercontent.com/assets/9929369/13393839/d171548a-dedb-11e5-946e-aa46e890581a.png)

## [Hero feature panel](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#hero-feature-panel)
A Hero or Header feature panel is implemented as a [Header/Hero overlay Card](https://github.com/unikent/kent-theme/wiki/Cards#headerhero-overlay-cards).
```
<div class="card card-overlay header-card-overlay">
	<div class="card-body">
		<div class="card-media-wrap">
			<img class="card-img-bottom" src="/media/images/frog-16x9.jpg" alt="">
		</div>
		<div class="card-title-wrap card-title-wrap-link">
			<a class="card-title-link" href="/news/science/8723/you-scratch-my-back-and-i-might-scratch-yours-chimpanzees">
				<h2 class="card-title">Surveys of amphibians and reptiles</h2>
			</a>
			<a class="faux-link-overlay" href="/news/science/8723/you-scratch-my-back-and-i-might-scratch-yours-chimpanzees" aria-hidden="true">Surveys of amphibians and reptiles</a>
			<p class="card-text">Innovative new survey protocol demonstrates the impact of the University's research.</p>
		</div>
	</div>
</div>
```

## [Half-width image feature](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#half-width-image-feature)
A Half width image feature is implemented using a [Card Panel](https://github.com/unikent/kent-theme/wiki/Card-Panels#basic-panel) containing a [Single Card](https://github.com/unikent/kent-theme/wiki/Card-Panels#single-card) and [Full Card](https://github.com/unikent/kent-theme/wiki/Card-Panels#full-card) container with appropriate class modifiers.
```
<div class="card-panel card-panel-contained card-panel-secondary">
  <div class="card-panel-body">
    <div class="card-panel-single">
      <div class="card">
        <h2 class="card-title">Half-width Image Feature</h2>
        <p class="card-text">Use when more text is needed.</p>
        <p>Text should still be short - combined with the links, text shouldn’t flow beneath the accompanying image.</p>
        <ul>
          <li><a href="#">Card link</a></li>
          <li><a href="#">Another link</a></li>
          <li><a href="#">More linkage</a></li>
          <li><a href="#">Another link</a></li>
        </ul>
      </div>
    </div>
    <div class="card-panel-full fixed">
      <div class="expanded" style="background-image:url('/media/images/sea-turtle.jpg');">
      </div>
    </div>
  </div>
</div>
```
![half-width-image-feature](https://cloud.githubusercontent.com/assets/9929369/13397954/10632f2a-def4-11e5-8fca-7c0e9ef73bc1.png)

## [Social media feature](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#social-media-feature)
Social media features are implemented by simply using [social quote](https://github.com/unikent/kent-theme/wiki/Typographic-Elements#social-quote) as a full width element i.e. outside of a container.
```
<blockquote class="social-quote social-quote-twitter">
  <a href="https://twitter.com/UniKentNews/status/676708137903214592">
    <button></button>
    <p>Prof Michael Smith talks to Dominic King on BBC Radio Kent about Tim Peake's landmark space mission.</p>
  </a>
  <cite>
    <a href="https://twitter.com/unikentnews">@unikentnews</a>
  </cite>
</blockquote>
```


## Individual profile feature

## [Editorial feature panel](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#editorial-feature-panel)
An Editorial Feature panel is implemented as a [Editorial Card](https://github.com/unikent/kent-theme/wiki/Cards#editorial-cards)
```
<div class="card card-overlay editorial editorial-primary">
  <div class="card-body">
    <div class="card-title-wrap">
      <h2 class="card-title">Roman culture in Canterbury</h4>
      <p class="card-text">When plans were announced to close Canterbury Roman Museum, Ray Laurence drew on research at Kent to offer an alternavtive. He domonstrated the potential for reserach related to the museum's collection, as well as nover ways to engage with its visitors.</p>
      <p class="card-text">Laurence's academic work includes the study or Roman children in public spaces.</p>
    </div>
    <div class="card-media-wrap">
      <img class="card-img-bottom" src="/media/images/roman-16x9.jpg">
    </div>
  </div>
</div>
```

## Profile feature panel
See [Profile Feature](https://github.com/unikent/kent-theme/wiki/Profile-feature)

## [Impact statement](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#impact-statement)

An impact statement is simply a `<p>` tag with the `impact-statement` class. This should be used within a [container](https://github.com/unikent/kent-theme/wiki/Grid-and-Global-Page-Elements#container-variants).
```
<p class="impact-statement">Our programmes are informed by a commitment to research excellence. We are ranked 17th in the UK for Research Intensity.</p>
```
![impact-statement](https://cloud.githubusercontent.com/assets/9929369/13393143/6fff1272-ded7-11e5-9be3-ff7c6084e4a1.png)
