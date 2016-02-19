## Theme Brand colours
All brand colours are defined in the [_variables.scss](https://github.com/unikent/kent-theme/blob/develop/scss/_variables.scss). 

For example's of the key colours please see the [pattern library](http://beta.kent.ac.uk/patterns/sections/core_elements/colours.html).

Brand colours are added to the `$brand-colours` array (to be easily iterated over) and one of `$brand-colors-light` or `$brand-colors-dark` arrays depending on whether it is a light or dark colour. The light/dark separation is used to work out the colour in which text will be displayed when placed atop each brand colour.

## Theme Colour Variants
The theme can be built with a colour variant by using a separate `_variables_{name}.scss` file. See [_variables_postgraduate.scss](https://github.com/unikent/kent-theme/blob/develop/scss/_variables_postgraduate.scss) for a Postgraduate example.
Note these files should overload the `$brand-primary` and `$brand-primary-tint` colours only.
Where content should remain blue in all variants `$kent-primary` and `$kent-primary-tint` should be used. 
An entirely separate CSS file is generated for for each variant using a seperate `master_{name}.scss` file. See [master_postgraduate.scss](https://github.com/unikent/kent-theme/blob/develop/scss/master_postgraduate.scss)