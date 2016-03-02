# Summary listings
  * [News listing](#news-listing)
  * [Events listing](#events-listing)
  * [Profile listing](#profile-listing)
  * [Course listing](#course-listing)
  * [Project listing](#project-listing)

## News listing
A news listing is implemented as a [Card Panel](https://github.com/unikent/kent-theme/wiki/Card-Panels).
Where each card is is a news item formatted as below:
```
<a href="{ARTICLE_URL}" class="card">
  <img class="card-img" src="{ARTICLE_THUMBNAIL}" alt="{ARTICLE_TITLE}">
  <h3 class="card-title">{ARTICLE_TITLE}</h3>
  <p class="card-meta">{ARTICLE_DATE format:"j F Y"}</p>
</a>
```
![news-listing](https://cloud.githubusercontent.com/assets/9929369/13432601/47e9634c-dfc6-11e5-89c7-74f07eaba97e.png)

## Events listing

## Profile listing
A profile listing is implemented as a [Card Panel](https://github.com/unikent/kent-theme/wiki/Card-Panels). Using [backed cards](https://github.com/unikent/kent-theme/wiki/Card-Panels#backed-cards) with [split headers](https://github.com/unikent/kent-theme/wiki/Card-Panels#split-header-cards).
Where each card is is a news item formatted as below:
```
<a href="{PROFILE_URL}" class="card">
  <header class="card-header">
    <img class="card-img img-circle" src="{PROFILE_IMG_SRC}">
  </header>
  <h3 class="card-title">{PROFILE_DISPLAYNAME}</h3>
  <p class="card-subtitle">{PROFILE_JOB_TITLE}</p>
</a>
```
![profile-listing](https://cloud.githubusercontent.com/assets/9929369/13456252/350f1746-e05a-11e5-92e7-fa078341f011.png)
## Course listing
## Project listing