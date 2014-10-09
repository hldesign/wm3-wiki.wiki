To get the tags belonging to a page.

```liquid
{% for tag in page.tags %}
  {{ tag.name }}
{% endfor %}
```