# Theme Dependencies.

Theme dependencies are listed within the `composer.json` and `package.json`.

# Components we maintain.

### Kent font

Kent font provides the icons used within the kent theme. Code & instructions for building can be found in https://github.com/unikent/kent-font

### Kent-Bar

Kent bar provides the top navigation menu used on kent sites. It's also responsible for bringing in a number of core dependencies into theme theme, such as quickspot.

Within the kent theme the following config is required in order for the kent-bar to operate correctly.

```
window.KENT  = window.KENT || {};
window.KENT.settings = {"home_url":" ---home-url--- ","api_url":" ---api-url--- ","debug":false};
window.KENT.kentbar = {
	config:{
		target:'#kentBar',
		render:false,
		components: [
			"student",
			"staff",
			"departments",
			"alumni"
		],
		styles:{
			kentfont:false,
			fonts:false,
			base:false
		}
	}
};
```
In addition to setting up the kent bar itself, the `home_url` & `api_url` are used in order to access the webservices powering many of the kent theme components.