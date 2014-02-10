To create editables for pages we use `page_editable`.

```liquid
{{ 'main' | page_editable }}
```

A page can have multiple editables but the name cannot be the same. It's used as a unique identifier.

You can add a class to an editable, use following:

```liquid
{{ 'main' | page_editable: class: 'my-class' }}
```

If you want to specify element that the editable should be, use:
```liquid
{{ 'main' | page_editable: type: 'p' }}
```
You can check if an editable has content or not using:

```liquid
{{ 'main' | has_page_editable }}

{{ 'main' | page_editable_if_has }}
```

The above will return `true` or `false`.