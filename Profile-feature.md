# Profile feature
* [Individual profile feature](#individual-profile-feature) - [_Pattern_](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#individual-profile-feature)
* [Profile feature panel](#profile-feature-panel) - [_Pattern_](http://beta.kent.ac.uk/patterns/sections/featured_content/feature_panels.html#profile-feature-panel) 

## Individual profile feature
See [Editorial feature panel](https://github.com/unikent/kent-theme/wiki/Card-Panels#editorial-feature-panel)

## Profile feature panel
- A profile feature panel is implemented using a Card Panel containing a [Flush Panel](https://github.com/unikent/kent-theme/wiki/Card-Panels#flush-panel) with a [Flip Modifier](https://github.com/unikent/kent-theme/wiki/Card-Panels#flipping-cards). 
- An `<a>` tag with a heading and text is used within the Flush panel to give some introductory text to the profile feature panel.
- A [Slider feature panel](https://github.com/unikent/kent-theme/wiki/Feature-panels#slider-feature-panel) is contained within the flush panel, each slide has a front and a back. 
  - The front of the card should have a profile image along with a [Card Image Overlay](https://github.com/unikent/kent-theme/wiki/Cards#card-image-overlays) to a heading on each slide (for the person's name). 
  - The back of the card should contain some text relating to the profile, with an optional link to their full profile listing.

```
<div class="card-panel-profiles card-panel-tertiary card-panel-flush cards-flip">
    <a class="card card-double">
        <h3 class="card-title">Staff Profiles</h3>
        <p class="card-subtitle">Some text about the staff profiles</p>
    </a>
    <div class="kent-slider" data-slider-config="profile_feature">
        <div class="card card-backed-primary">
            <div class="front">
                <img class="card-img" src="/media/images/profile-1.jpg">
                <div class="card-img-overlay-bottom-shaded">
                    <h3 class="card-title">Dr Ursular Fish</h3>
                    <p class="card-subtitle">Lecturer in Marine Biology</p>
                </div>
            </div>
            <div class="back">
                <p class="card-text">Integer euismod, mauris quis maximus egestas, elit nibh maximus justo, et elementum tortor erat in odio. Donec ut vehicula velit.</p>
                <p><a href="#">View Profile</a></p>
            </div>
        </div>
    </div>
</div>
```
![profile-feature-panel](https://cloud.githubusercontent.com/assets/6604537/13432595/41366f0e-dfc6-11e5-8d6f-4f03d5219052.PNG)

At the `md`, `sm` and `xs` breakpoints, the profiles will become a carousel (2x2) as per the Slider feature panel functionality.

![profile-feature-responsive](https://cloud.githubusercontent.com/assets/6604537/13433157/8b305b5e-dfc8-11e5-884e-ef39ef7bc232.PNG)
