We can use different menu tags to create dynamic menus:

```liquid
// Only display the root page links
{{ 'root' | menu }}

// Generates a tree strctrue with all menu items.
{{ 'full' | menu }}

// To get a sub menu based on the root parent we use:
{{ 'sub' | menu }}

// To get a sub menu based on an existing page ID:
{{ 'sub-4568' | menu }}
```

For site maps we use:
```liquid
{{ 'map' | menu }}
```

We can add a custom class that the element will use:


```liquid
{{ 'root' | menu: 'nav navbar-nav' }}
```


<!-- CURRENTLY UNAVAILIBLE

To change classname for active menu-item we can use:

```liquid
{{ 'root' | menu: 'nav navbar-nav', 'active-item' }}
```

-->