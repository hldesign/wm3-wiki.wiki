To get the tags belonging to a page.

```liquid
{% for tag in page.tags %}
  {{ tag.name }}
{% endfor %}
```

To get tags belonging to an event

```liquid
{% assign test = calendars.test %}
{% for event in test.events.10 %}
  {% for tag in event.tags %}
    {{ tag.name }}
  {% endfor %}
{% endfor %}
```