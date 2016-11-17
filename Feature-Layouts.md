# Feature Layouts
  * [News Feature Layout](#news-feature-layout)
  * [Profile Feature Layout](#profile-feature-layout)
  * [Infographic Feature Layout](#infographic-feature-layout)

## News Feature Layout
A news listing is implemented as a [Card Panel](https://github.com/unikent/kent-theme/wiki/Card-Panels).
Where each card is is a news item formatted as below:
```
<div class="card card-linked">
  <div class="card-media-wrap force-3-2">
    <img class="card-img" src="{ARTICLE_THUMBNAIL}" alt="{ARTICLE_TITLE}">
  </div>
  <a class="card-title-link" href="{ARTICLE_URL}"><h3 class="card-title">{ARTICLE_TITLE}</h3></a>
  <a href="{ARTICLE_URL}" class="faux-link-overlay" aria-hidden="true">{ARTICLE_TITLE}</a>
  <time class="card-meta" datetime="{ARTICLE_DATE format: ISO}">{ARTICLE_DATE format:"j F Y"}</time>
</div>
```
![news-listing](https://cloud.githubusercontent.com/assets/9929369/13432601/47e9634c-dfc6-11e5-89c7-74f07eaba97e.png)

## Profile Feature Layout
A profile listing is implemented as a [Card Panel](https://github.com/unikent/kent-theme/wiki/Card-Panels). Using [backed cards](https://github.com/unikent/kent-theme/wiki/Card-Panels#backed-cards) with [split headers](https://github.com/unikent/kent-theme/wiki/Card-Panels#split-header-cards).
Where each card is is a news item formatted as below:
```
<div class="card card-linked">
  <header class="card-header">
    <img class="card-img img-circle" src="{PROFILE_IMG_SRC}">
  </header>
  <a class="card-title-link" href="{PROFILE_URL}"><h3 class="card-title">{PROFILE_DISPLAYNAME}</h3></a>
  <a href="{PROFILE_URL}" class="faux-link-overlay" aria-hidden="true">{PROFILE_DISPLAYNAME}</a>
  <p class="card-subtitle">{PROFILE_JOB_TITLE}</p>
</div>
```
![profile-listing](https://cloud.githubusercontent.com/assets/9929369/13456252/350f1746-e05a-11e5-92e7-fa078341f011.png)

## Infographic Feature Layout
A Infographic Feature Layout is implemented as a [Card Panel](https://github.com/unikent/kent-theme/wiki/Card-Panels). Using `card-backed` with different colours and `card-title-figure` such as below.

```
<div class="card-panel cards-backed cards-linked">
  <div class="card-panel-body">
    <div class="card card-backed-primary">
      <h3 class="card-title card-title-figure">37%</h3>
      <p class="card-text">37% of our academic staff are from overseas and we have students representing 148 nationalities.</p>
    </div>
    <div class="card card-backed-primary-light">
      <h3 class="card-title card-title-figure">1</h3>
      <p class="card-text">Dolphin mascot who speaks Astro French</p>
    </div>
    <div class="card card-backed-energy">
      <h3 class="card-title card-title-figure">92%</h3>
      <p class="card-text">92% of our research was found to be international quality in the Research Excellence Framework 2014 (an independent national survey of UK univercities).</p>
    </div>
    <div class="card card-backed-primary">
      <h3 class="card-title card-title-figure">5<sup>th</sup></h3>
      <p class="card-text">Kent gained the 5th highest score for overall student satisfaction in the National Student Survey 2015.</p>
    </div>
  </div>
</div>
```

![screen shot 2016-11-17 at 16 45 02](https://cloud.githubusercontent.com/assets/9929369/20398416/4a33526a-ace5-11e6-9033-6a1fca42ca32.png)
