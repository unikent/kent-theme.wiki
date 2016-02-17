# Images and video
  * [Images](#images)
    * [Responsive images](#responsive-images)
    * [Alignment](#alignment)
    * [Title](#title)
    * [Copyright credit and license](#copyright-credit-and-license)
    * [Letterboxing](#letterboxing)
    * [Parallax](#parallax)
  * [Video](#video)
    * [Feature panel modal](#feature-panel-modal)
    * [Feature panel with looping video](#feature-panel-with-looping-video)
    * [Content page video](#content-page-video)
    * [Closed captioning/transcripts](#closed-captioningtranscripts)
  * [Creating impact with videos and images \- selection and quality](#creating-impact-with-videos-and-images---selection-and-quality)

## Images
### Responsive images

An image can be made responsive by adding an `.img-fluid` class (from Bootstrap) to the `<img>` tag or by wrapping it with a `.media-wrap` class.

### Content page images

Images in content pages should ideally be put in a `<figure>` tag. This allows for captions and attribution information to be added for the image. It also allows for more flexibility in aligning an image with the content area.

#### Alignment



    <figure class="figure-right">
      <div class="media-wrap">
        <img src="../media/images/story-starfish.jpg">
        <div class="attribution">
          <i class="kf-camera"></i>
          <span>Political Studies Association: Picture by <a href="#">Someone</a>. <a href="#">Attribution License</a></span>
        </div>
      </div>
      <figcaption>Patrick</figcaption>
    </figure>

#### Title

#### Copyright credit and license

Copyright attribution can be added to an image using a `<figure>` tag as follows: 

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
### Feature panel modal
### Feature panel with looping video
### Content page video
### Closed captioning/transcripts
## Creating impact with videos and images - selection and quality