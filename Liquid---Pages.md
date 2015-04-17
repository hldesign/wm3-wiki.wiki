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


## Ancestors & Breadcrumbs ##
Ancestors can be retrieved from a page by using the `ancestors` method. 

Here is an example to get the current page breadcrumbs:
```liquid
{% for ancestor in page.ancestors %}
  <span>\ {{ ancestor.title }}</span>
{% endfor %}
<span>\ {{ page.title }}</span>
```

## Get all pages by tags ##

You can get a list with all pages that has been tagged with a tag:

```liquid
{% assign pages = 'popular, cool' | pages_by_tags %}
    
{% for p in pages %}
  <p>{{ p.title }} </p>
{% endfor %}
```

## Get all pages groups by first letter ##

```liquid
<ul>
  {% for group in site.grouped_pages %}
    <li>
      {{ group[0] }}
      <ul>
        {% for page in group[1] %}
          <a href="{{ page.url }}">{{ page.title }}</a>
        {% endfor %}
      </ul>
    </li>
  {% endfor %}
</ul>
```