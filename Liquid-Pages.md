## Attributes: ##

Below is a list with all the attributes we can use with a page object:

```liquid
id
url
root_page            # returns root page drop
parent_page          # returns parent page drop
ancestor_ids         # returns a list of ancestor ids, starting with the root id and ending with the parent id
link_page            # returns true or false
children             # returns an array of page drops
ancestors            # returns an array of page drops
tags                 # returns an array of tag drops
excerpt              # returns excerpt from page
published_editables  # returns hash
saved_editables      # returns hash
target_page          # if this page is a link page and points to another page in the current site, it returns it
seo                  # returns seo drop
og_title             # Open Graph title property
og_description       # Open Graph description property
og_image             # Open Graph image property
visible_menu?        # returns true or false
title                # returns title
published?           # returns true or false
protected?           # returns true or false
created_at           # returns the timestamp when the page was created
updated_at           # returns the timestamp when the page was last updated
content_updated_at   # returns the timestamp when the page content (editables) were last updated.
```

## Editables ##

To create editables for pages we use `page_editable`.

```liquid
{{ 'main' | page_editable }}
```

A page can have multiple editables but the name cannot be the same. It's used as a unique identifier.

You can add a class to an editable, use following:

```liquid
{{ 'main' | page_editable: class: 'my-class' }}
```

If you want to create an editable and specify the type, use:
```liquid
{{ 'main' | page_editable: type: 'p' }}
```

If you want to use both, use:
```liquid
{{ 'main' | page_editable: type: 'p', class: 'my-class' }}
```

You can check if an editable has content or not using:

```liquid
{{ 'main' | has_page_editable }}

{{ 'main' | page_editable_if_has }}
```

The above will return `true` or `false`.

See [Page snippets](Liquid-Page-Snippets)

