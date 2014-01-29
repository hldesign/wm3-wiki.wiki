To list through all **visible** newsletters use this:

```liquid
{% for newsletter in newsletters.all %}
  <li>
    {{ newsletter.name }}<br />
    {{ newsletter.url }}
  </li>
{% endfor %}
```

The `newsletter` object containts the following:

```liquid
newsletter.id
newsletter.name
newsletter.url
newsletter.subject
```