# Images and video
  * [Images](#images)
    * [Responsive images](#responsive-images)
    * [Content page images](#content-page-images)
      * [Alignment](#alignment)
      * [Copyright credit and license](#copyright-credit-and-license)
    * [Letterboxing](#letterboxing)
    * [Parallax](#parallax)
  * [Video](#video)
    * [Video launcher](#video-launcher)
    * [Feature panel modal](#feature-panel-modal)
    * [Feature panel with looping video](#feature-panel-with-looping-video)
    * [Content page video](#content-page-video)
    * [Closed captioning/transcripts](#closed-captioningtranscripts)
  * [Creating impact with videos and images \- selection and quality](#creating-impact-with-videos-and-images---selection-and-quality)

## Images
### Responsive images

An image can be made responsive by adding an `.img-fluid` class (from Bootstrap) to the `<img>` tag or by wrapping it with a `.media-wrap` class.

### Content page images

Images in content pages should ideally be put in a `<figure>` tag. This allows for captions and attribution information to be added for the image. It also allows for more options in aligning an image within the content area. For example:

    <figure>
      <div class="media-wrap">
        <img src="../media/images/story-starfish.jpg">
      </div>
      <figcaption>Patrick</figcaption>
    </figure>

**Note**: The caption of the image should be added in the `<figcaption>` tag.

#### Alignment

A figures appearance and alignment can be controlled by setting an alignment class. The following 5 options are possible.

* **figure-left** - Figure will be aligned to the left
* **figure-right** - Figure will be aligned to the right
* **figure-pull-left** - Figure will pop out of the left side of the content-container
* **figure-pull-right** - Figure will pop out of the right side of the content-container
* **full-width** - Figure will extend to the full browser width. (similar to a feature panel)
* The class can also be left empty, to leave the figure as a standard image that sits within its content container.

Full support for these classes is currently only available when used within a `content-main`

The markup looks roughly as follows:

    <figure class="figure-right">
      <div class="media-wrap">
        <img src="../media/images/story-starfish.jpg">
      </div>
      <figcaption>Patrick</figcaption>
    </figure>

#### Copyright credit and license

Copyright attribution should be added to an image wherever possible. This can be done using the `.attribution` class in the `<figure>` tag as shown below: 

    <figure>
      <div class="media-wrap">
        <img src="images/story-swimmers.jpg">
        <div class="attribution">
          <i class="kf-camera"></i>
          <span>Political Studies Association: Picture by <a href="#">Someone</a>. <a href="#">Attribution License</a></span>
        </div>
      </div>
      <figcaption>Students enjoying diving course</figcaption>
    </figure>


### Letterboxing

An `<img>` can be letterboxed by wrapping wrapping it with a `.media-wrap-letterbox` class. This crops the image into a letterbox at larger breakpoints with a fixed height.

### Parallax

An `<img>` can also be parallaxed by wrapping wrapping it with a `.media-wrap-paralax` class.


## Video

There are a number of bootstrap utilities handy for embedding videos. See the [Components/Utilities/Responsive embeds](http://v4-alpha.getbootstrap.com/components/utilities/#responsive-embeds) section of the bootstrap documentation for more details. 

### Video launcher

Video's on the kent theme use [Plyr](https://github.com/selz/plyr) and can be created by adding the `video-launcher` class to any block level element. The video launcher must contain at minimum `video-player` class with either an HTMl5 video or youtube/vimeo embed code within it.

In most cases an image should also be provided. For a stand alone player the markup would look like the below.

	<div class="video-launcher">
		<div class="video-player">
			<div data-video-id="H4tcJUQ1USw" data-type="youtube"></div>
		</div>
		<img src="../media/images/thinkkent-16x9.jpg" class="card-img" alt="Dr Stephen Lowry holding a model of a comet">
	</div>

More details on the settings available for the [Video launcher](https://github.com/unikent/kent-theme/wiki/Javascript#video-launcher) can be found on the javascript components page.

##### HTML5 video player

	<video poster="IMAGE_HERE ">
		<!-- Video files -->
		<source src="VIDEO_FILE.mp4" type="video/mp4">
		<source src="VIDEO_FILE.webm" type="video/webm">

		<!-- Text track file -->
		<track kind="captions" label="English" srclang="en" src="VIDEO_CAPTIONS.vtt" default=""></track>

		<!-- Fallback for browsers that don't support the <video> element -->
		<a href="VIDEO_FILE.mp4" download="">Download</a>
	</video>


##### Vimeo video player

	<div class="video-player">
		<div data-type="vimeo" data-video-id="ID_HERE"></div>
	</div>

##### Youtube video player

	<div class="video-player">
		<div data-type="youtube" data-video-id="ID_HERE"></div>
	</div>

