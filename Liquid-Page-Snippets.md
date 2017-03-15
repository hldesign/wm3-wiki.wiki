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