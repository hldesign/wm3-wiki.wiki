

```liquid
<ul>
  {% for frame in articles.monthly_archive %}
    <li><a href="{{ frame.url }}">{{ frame.month }} - {{ frame.year }}</a></li>
  {% endfor %}
</ul>
```

Within the loop above we can access the following variables:

```liquid
frame.year  // e.g "2013"
frame.month // e.g "December"
frame.url   // e.g "/a?date=2013-11"
frame.count // Number of articles within this frame
```


Here's an example of an archive menu. The first level being the archive year and the second level being the archive month.

```liquid
<div class="monthly-archive">
  {% for frame in articles.monthly_archive %}
    {% unless year == frame.year %}
      {% unless year == '' or frame.year == year_now or frame.year == next_year %}</ul></li>{% endunless %}
      {% assign year = frame.year %}
      {% unless frame.year == year_now %}
        <li class="arkiv-month">
          <a href="#">{{ frame.year }}</a>
        {% unless frame.year == year_now %}
        <ul class="months">
        {% endunless %}
      {% endunless %}
    {% endunless %}
      <li class="arkiv-month"><a href="{{ frame.url }}">{{ frame.month }} {{ frame.year }}</a></li>
  {% endfor %}
  {% unless year == '' or frame.year == year_now %}</ul></li>{% endunless %}
</div>
```