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

## Get all pages ##

```liquid
<ol>
  {% for page in site.all_pages  %}
    <li><a href="{{ page.url }}">{{ page.title }}</a></li>
  {% endfor %}
</ol>
```

## Rough outline for using Open Graph ##

```liquid
<meta property="og:title" content="{{ page.og_title }}" />
<meta property="og:type" content="website" />
<meta property="og:url" content="http://example.com{{ page.url }}" />
<meta property="og:description" content="{{ page.og_description }}" />
<meta property="og:image" content="{{ page.og_image }}" />
```
