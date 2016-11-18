#Cards
* [Card Types](#card-types)
  * [Linked Cards](#linked-cards)
  * [Backed Cards](#backed-cards)
  * [Centered Cards](#centered-cards)
  * [Split Cards](#split-cards)
  * [Flipping Cards](#flipping-cards)
  * [Split Header Cards](#split-header-cards)
  * [Overlay Cards](#overlay-cards)
    * [Header/Hero Overlay Cards](#headerhero-overlay-cards)
    * [Editorial Cards](#editorial-cards)
 * [Card list](#list-card)
* [Card Elements](#card-elements)
  * [Card Meta](#card-meta)
  * [Card Badges](#card-badges)
  * [Card Authors](#card-author) 
  * [Card Tile Figure](#card-title-figure)
  * [Card Bordered Item](#card-bordered-item) 
  * [Card Image Overlays](#card-image-overlays)
  * [Card Media Wrap, Card Embed Wrap](#card-media-wrap-card-embed-wrap)
  * [Card Title Wrap](#card-title-wrap)
  * [Card Title Overlap](#card-title-overlap)

Cards are an extension of the Bootstrap4 concept of cards. [Docs here](http://v4-alpha.getbootstrap.com/components/card/). The majority of Bootstraps's features of Cards are available though not all combinations are necessarily supported or tested.
There are a number of notable additions which are key to creating theme components, these are documented below.


***

## Card Types

#### Linked Cards
If you want your whole card to be linked then use an `<a>` as the base tag with a `card-linked' class. Then add a `faux-link-overlay` link, see [Accessible block links](#).

#### Backed Cards
Cards have a transparent background by default you can apply the `card-backed` class to a card to give it a **white** background. This will add necessary padding to the card with the exception of the first/top `card-img` within the card which will remain flush.

You can instead add `card-backed-{colour}` class to apply the appropriate background colour. All colours in the `$brand-colors` array are supported. Applying a background colour from the `$brand-colors-dark` array will resulting in text colours being inverted for contrast as if you had also added the `card-inverse` class.

![card-backed](https://cloud.githubusercontent.com/assets/9929369/13083739/3cdc85d6-d4ce-11e5-87ec-d31383490d9b.png)
![card-backed-primary](https://cloud.githubusercontent.com/assets/9929369/13105574/c7567d74-d55b-11e5-860a-c260f37aa416.png)

**Note:** whilst the default boostrap `card-{colour}` classes still exist they do not have the padding and automatic inverting of text etc. that you will get using our `card-backed-{colour}` classes.


#### Centered Cards
Adding the `card-centered` class to a card will center all text content within. This is equivalent to adding the `text-xs-center` class.

#### Split Cards
To split a card into two equal halves horizontally, that will not collapse at smaller breakpoints you can use. `card-split` and `card-half` classes as below:
```
<div class="card">
  <div class="card-split">
    <div class="card-half">
      Left half
    </div>
    <div class="card-half">
      Right half
    </div>
  </div>
</div>
```

#### Flipping Cards
To create a card that "flips" on hover use the following structure:
```
<div class="card card-flip">
  <div class="front">
    Front side
  </div>
  <div class="back">
    Back Side
  </div>
</div>
```
Note the front side dictates the size of the card.

#### Split Header Cards

To create a card with content that appears to extend above its background, a "split header" you can add the `card-header-split` class to the card. **Note** this will only have an obvious effect on [backed cards](#backed-cards).
```
<div class="card card-backed card-backed-tertiary card-header-split card-centered">
  <div class="card-header">
    <img class="card-img img-circle" src="../media/images/profile-1.jpg">
  </div>
  <h3 class="card-title">Dr Ursular Fish</h3>
  <p class="card-subtitle">Lecturer in Marine Biology</p>
</div>
```
![card-header-split](https://cloud.githubusercontent.com/assets/9929369/13140800/0a2f6af4-d62c-11e5-98cf-6971509b31f1.png)

#### Overlay Cards
Overlay cards are the basis of the majority of [Feature Panels](https://github.com/unikent/kent-theme/wiki/Feature-panels). They are designed for use as **full-width** cards and so should not be placed within a Card Panel or otherwise "contained".
Overlay cards should have the below structure as a minimum, with [a sufficiently large image](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#panel-image), and will usually also have a [Card Title Wrap](#card-title-wrap) element.
```
<div class="card card-overlay">
  <div class="card-body">
    <div class="card-media-wrap">
      <img class="card-img" src="/media/images/students.jpg">
    </div>
  </div>
</div>
```
![card-overlay](https://cloud.githubusercontent.com/assets/9929369/13391170/bc774c94-deca-11e5-98d6-6dfe80fb086e.png)

#### List card

List cards can be used to display search results and any other data that is best shown in a list view. It is also used extensively by the [inline quickspot](https://github.com/unikent/kent-theme/wiki/Javascript#advanced-usage) outputs.

The following card's should be used within a card panel with the `cards-list` class or have the `card-list-item` class added to them.

````
<div class="card card-linked chevron-link">
	<a href="#" class="card-title-link ">
		<h3 style="display:inline;">Course name - <span>Award</span></h3>
	</a>
	<a href="#" class="faux-link-overlay" aria-hidden="true">Course name</a>
	
	<span class="kf-clock tag text-accent"> Full-time only</span>
	<span class="kf-pin tag text-accent"> Canterbury</span> 
</div>
````

The `selected` class can be added to the card to toggle the selected state.

![card-list](https://cloud.githubusercontent.com/assets/4137942/20428288/234e2c7e-ad80-11e6-98ab-9ae18382ac1a.gif)



##### Header/Hero Overlay Cards
Header Overlay Cards or Hero Cards are a variant of an Overlay Card for use immediately following the departmental/section navigation. Denoted by the addition of a `header-card-overlay` class. [Card Title Wrap](#card-title-wrap) elements are styled differently, and the whole card if offset upward underneath the departmental/section navigation.

![header-card-overlay](https://cloud.githubusercontent.com/assets/9929369/13391115/6b09fc12-deca-11e5-9424-cb8bd52256ca.png)

##### Editorial Cards
Editorial Cards are a variant of an Overlay Card used where a little more test is required.
Denoted by the addition of a `editorial` class. [Card Title Wrap](#card-title-wrap) elements are styled differently, and will fill a whole half of the card. The background colour of the Card Title Wrap can be changed using an appropriate additional `editorial-{color}` class all `$brand-colors` are supported.
Basic paragraphs and other markup are supported within the Card Title Wrap and should appear correctly without any additional classes. 

![editiorial](https://cloud.githubusercontent.com/assets/9929369/13391056/1a24e316-deca-11e5-9e05-de6a8b6141ae.png)

***

## Card Elements

#### Card Meta
Adding the `card-meta` class to to an element will apply some text styles making text smaller and grey, appropriate for supplementary/meta information such as a publishing/event date or category or such. 
```
<p class="card-meta">28th March 2015</p>
```
![card-meta](https://cloud.githubusercontent.com/assets/9929369/13108782/283cb9da-d56d-11e5-8556-36ed69d92a01.png)

#### Card Badges
Card badges are designed to show small notification like data such as comment/share counts by pairing an icon with a little textual data. Add the `card-badge` class along with a [KentFont icon](https://github.com/unikent/kent-theme/wiki/Typographic-Elements#fonts--kentfont-icons) class.
```
<a href="#" class="card-badge kf-comment">7</a>
```
![card-badge](https://cloud.githubusercontent.com/assets/9929369/13111486/f1d3aeec-d57d-11e5-9e93-f4df35e3b497.png)

#### Card Authors
To add an author link with an accompanying avatar you can use the `card-author` class, on a element containing an `<img>` tag.
```
<a class="card-author" href="#">
  <img src="../media/images/profile-academic.jpg">
  Dr Bob Smithington
</a>
```
![card-author](https://cloud.githubusercontent.com/assets/9929369/13111631/c40cb73c-d57e-11e5-906f-05f5564100f0.png)

#### Card Title Figure
To display numerical stats and other figures in an infographic like manner you can add a `card-title-figure` class to a `card-title` this will adjust font size appropriately with support for `<sub>` and `<sup>` tags. Combine with backed cards in different colours in a card panel to achieve an Infographic Feature Layout.

#### Card Bordered Item
To add border above and below an item in a card you can add the `card-bordered-item` class.
```
<a class="card-bordered-item card-author" href="#">
  <img src="../media/images/profile-academic.jpg">
  Dr Bob Smithington
</a>
```
![card-bordered-item](https://cloud.githubusercontent.com/assets/9929369/13111632/c76d3988-d57e-11e5-898c-891f2bba117f.png)

#### Card Image Overlays
Bootstrap provides a `card-img-overlay` class for overlaying content on top of an image. We have extended this with some additional modifier classes.

Adding `card-overlay-inline-{breakpoint}` where breakpoint is a defined breakpoint in the `$breakpoints` array will result in a overlay that responds at this breakpoint and below by moving to an inline block below the image, a dark grey background and padding are also added. To prevent this padding add `card-overlay-inline-nopad`.

a standard `card-img-overlay`

![](https://cloud.githubusercontent.com/assets/9929369/13112246/e243c08a-d581-11e5-899b-766855d2e552.png)

when combined with `card-overlay-inline-{breakpoint}` below this breakpoint becomes:

![](https://cloud.githubusercontent.com/assets/9929369/13112367/42d60a2a-d582-11e5-9ebf-ff4972d187b0.png)

To align content to the bottom of the image use `card-img-overlay-bottom` instead of `card-img-overlay`. Optionally you can add a background gradient to this type of overlay by using `card-img-overlay-bottom-shaded` or a tint over the entire overlay using `card-img-overlay-tinted`.

`card-img-overlay-bottom`:

![card-img-overlay-bottom](https://cloud.githubusercontent.com/assets/9929369/13112498/d0d58b0c-d582-11e5-8207-31436b0b5486.png)

`card-img-overlay-bottom-shaded`:

![card-img-overlay-bottom-shaded](https://cloud.githubusercontent.com/assets/9929369/13112573/337d4e98-d583-11e5-80f6-0dfbf98b8f94.png)

`card-img-overlay-centered` can be used to vertically center content in an overlay, note this requires all children to be in an additional div wrapping element to ensure they are displayed correctly.

`card-img-overlay-centered` combined with `card-img-overlay-tinted`:
![card-img-overlay-centered and card-img-overlay-tinted](https://cloud.githubusercontent.com/assets/9929369/16114329/9321ff2c-33b8-11e6-8833-5622c77ad49a.png)

#### Card Media Wrap, Card Embed Wrap

Images or Video within a card should be wrapped with a `card-media-wrap` class.
This will enforce [letterboxing](https://github.com/unikent/kent-theme/wiki/Images-and-video#letterboxing) at larger screen sizes.

Embeds and Iframes within a card should be wrapped with a `card-embed-wrap` class.

#### Card Title Wrap
This element is unique to [Overlay Cards](#overlay-cards) or their [Header/Hero Variants](#header-overlay-cards).
Use the following markup to add title blocks to these elements.
To move the title to the right add the `pull-right` class to the `card-title-wrap` element. `pull-bottom` can also be used to position the block at the bottom.

```
<div class="card-title-wrap">
  <h2 class="card-title">Local thinking, global impact</h2>
  <p class="card-text">Through our European centres and partnerships with universities around the world, we are engaged in collaborative research - empowering the community, changing the world.</p>
</div>
```

To link a `card-title-wrap` the faux overlay pattern is used. This just requires the addition of `card-title-wrap-link` class and the `faux-link-overlay` as below. This will add a chevron and hover transition to the element.
```
<div class="card-title-wrap card-title-wrap-link">
	<a class="card-title-link" href="#">
		<h2 class="card-title">Local thinking, global impact</h2>
	</a>
	<a class="faux-link-overlay" href="#" aria-hidden="true">Local thinking, global impact</a>
	<p class="card-text">Through our European centres and partnerships with universities around the world, we are engaged in collaborative research - empowering the community, changing the world.</p>
</div>
```

In headers the `card-title-wrap` will automatically be restyled to use a shaded bottom. This can be prevented by adding a `force-block` class which will cause it to fall back to its default block display.

#### Catd Tile Overlap
This element is unique to [Overlay Cards](#overlay-cards) or their [Header/Hero Variants](#header-overlay-cards).
For content pages where you wish to have the page title overlap a header feature you can use a `card-title-overlap` rather than a `card-title-wrap` with a overlay card.
When used on a page using the content grid add an additional `overlap-content-container` class in order to match the container widths correctly.
This will appear as below:
```
<div class="card card-overlay header-card-overlay">
	<div class="card-body">
		<div class="card-media-wrap">
			<img class="card-img" src="/media/images/paintbrush-16x9.jpg">
		</div>
		<div class="card-title-overlap overlap-content-container">
			<nav class="breadcrumb ">
	<a href="https://beta-test.kent.ac.uk/courses" rel="index">University of Kent</a>

						<a href="/courses" rel="up">Courses</a>
								<a href="/courses/undergraduate" rel="up">Undergraduate 2017</a>
								<span>Accounting and Finance</span>
			</nav>			<h1>
				Accounting and Finance - BA (Hons)							</h1>
							<p class="card-subtitle">UCAS code N400</p>
					</div>
        
	</div>
</div>
```
![screen shot 2016-11-18 at 11 49 12](https://cloud.githubusercontent.com/assets/9929369/20429209/28da13ba-ad85-11e6-8b02-5f1065a85a38.png)
