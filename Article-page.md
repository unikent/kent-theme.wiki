# Article page

Article pages are in many ways similar to [content pages](https://github.com/unikent/kent-theme/wiki/Content-page), utilsing the same more compact header and [content page](https://github.com/unikent/kent-theme/wiki/Grid-and-Global-Page-Elements) containers to structure the majority of their content.

Unlike the standard content pages, article pages are optimized to present content such as news. As such they include a number of additional elements, including the additional of social sharing icons next to the page titles (see below).

## Article header

The heading of an article uses a custom structure in order to include the social links, as well as additional post metadata such as author and date posted. The section itself is wrapped in a `<header class="content-header">` class which works similarly to the content page structure, except allowing the title to be full width.

The full markup for the header looks like:

```html
<header class="content-header">
		<h1 class="article-title" itemprop="name"> Article title </h1>
		<div class="byline">
			<img class="author-avatar" src="url">
			<address class="article-author">By <a rel="author" href="#">Author name</a></address>
			<time class="article-published pubdate" pubdate datetime="2015-12-1T12:01:01">A date</time>
		</div>
		<nav class="content-social content-social-head">
			<a title="twitter" href="#" class="kf-twitter"></a>
			<a title="facebook" href="#" class="kf-facebook"></a>
			<a title="email" href="#" class="kf-email-o"></a>
		</nav>
	</header>
```



Article pages use the mini column on the left of the content-page grid for a set of [social sharing](https://github.com/unikent/kent-theme/wiki/Typographic-Elements#social-media-links) link's. The links work in the same way as the standard links, exept