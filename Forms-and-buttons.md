## Forms

We're following Bootstrap4's standards for forms. See the Bootstrap4 documentation of how to implement the different elements.

### Search

A search widget can be implemented using a bootstrap form group as follows:

    <div class="form-group">
      <label for="search" class="sr-only">Search</label>
      <div class="input-group input-group-lg">
        <input type="search" class="form-control" id="search" placeholder="Search for undergraduate courses...">
        <span class="input-group-btn">
          <button type="submit" class="btn btn-accent btn-icon"><span class="kf-fw kf-search"></span></button>
        </span>
      </div>
    </div>

## All basic elements
## Search and inline results
## Labels/Tags

A button can be displayed as a label/tag by adding the `btn-label` class.