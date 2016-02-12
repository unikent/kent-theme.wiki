## Brand colours
All brand colours are defined in the [_variables.scss](https://github.com/unikent/kent-theme/blob/develop/scss/_variables.scss). 

Brand colours are added to the `$brand-colours` array (to be easily iterated over) and one of `$brand-colors-light` or `$brand-colors-dark` arrays depending on whether it is a light or dark colour. The light/dark separation is used to work out the colour in which text will be displayed when placed atop each brand colour.

## Postgraduate colours
Postgraduate specific colours are however defined in [_variables_postgraduate.scss](https://github.com/unikent/kent-theme/blob/develop/scss/_variables_postgraduate.scss). A an entirely separate CSS file is generated for postgraduate sites with the postgraduate specific colours.