## Attributes: ##

Below is a list with all the attributes we can use with a page object:

```liquid
1.  page.id
2.  page.url
3.  page.root_page            # returns root page drop
4.  page.parent_page          # returns parent page drop
5.  page.ancestor_ids         # returns a list of ancestor ids, starting with the root id and ending with the parent id
6.  page.link_page            # returns true or false
7.  page.children             # returns an array of page drops
8.  page.ancestors            # returns an array of page drops
9.  page.tags                 # returns an array of tag drops
10. page.excerpt              # returns excerpt from page
11. page.published_editables  # returns hash
12. page.saved_editables      # returns hash
13. page.target_page          # if this page is a link page and points to another page in the current site, it returns it
14. page.seo                  # returns seo drop
15. page.visible_menu?        # returns true or false
16. page.title                # returns title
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
You can check if an editable has content or not using:

```liquid
{{ 'main' | has_page_editable }}

{{ 'main' | page_editable_if_has }}
```

The above will return `true` or `false`.

See [Page snippets](Liquid-Page-Snippets)

