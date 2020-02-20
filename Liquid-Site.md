To create a global editable that can be reused across the site we use the following syntax:

```liquid
{{ 'footer' | global_editable }}
```

The same rules applies for this as with pages. The name is used as a unique identifier.

You can check if an editable has content or not using:

```liquid
{{ 'footer' | has_global_editable }}
```

The above will return `true` or `false`.


Access the site properties:
```liquid
{{ site.properties['my_property_name'] }}
```

Test if the site has a particular module:
```liquid
{{ site.has_module.webshop }}
{{ site.has_module.articles }}
```
