# Forms and buttons
* [Forms](#forms)
  * [Search](#search)
* [Buttons](#buttons)
  * [Labels/Tags](#labelstags)

## Forms
We're following Bootstrap4's standards for forms. See the Bootstrap4 documentation of how to implement the different elements.

### Search
A standard search widget can be implemented using a bootstrap `form-group` as follows:

    <div class="form-group">
      <label for="search" class="sr-only">Search</label>
      <div class="input-group input-group-lg">
        <input type="search" class="form-control" id="search" placeholder="Search for undergraduate courses...">
        <span class="input-group-btn">
          <button type="submit" class="btn btn-accent btn-icon"><span class="kf-fw kf-search"></span></button>
        </span>
      </div>
    </div>

## Buttons
Adding a `.btn` class to a `<button>` or `<a>` tag will apply the default button style. For brand-themed buttons, use `.btn-primary`, `.btn-secondary`, `.btn-tertiary` and `.btn-accent`classes as appropriate.

`.btn-info`, `.btn-success`, `.btn-warning` and `.btn-danger` classes can also be used as semantically necessary.

**Note:** these are built using the `kent-button-variant` mixin in [buttons.scss](https://github.com/unikent/kent-theme/blob/develop/scss/components/buttons.scss) this is a slight variation on bootstraps own `button-variant` mixin.

### Tags

Tags can be used in the kent theme in the same way as the [standard bootstrap implementation](http://v4-alpha.getbootstrap.com/components/tag/). The appearance of these tags differs slightly & in addition all standard theme colours can be used in addition to those provided by bootstrap itself. 

    <span class="tag tag-accent">Stuff here</span>
