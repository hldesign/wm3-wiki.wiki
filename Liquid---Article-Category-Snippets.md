We can loop threw all categories by using the `articles.categories` tag:

```liquid
<ul>
  {% for category in article_categories.all %}
    <li><a href="{{ category.url }}">{{ category.name }}</a></li>
  {% endfor %}
</ul>
```

To fetch a specific category use:


```liquid
{% assign cat = article_categories.test %}
{% if cat %}
  <ul>
    {% for article in cat.articles.10 %}
      <li>{{ article.title }}</li>
    {% endfor %}
  </ul>
{% endif %}
```

In the example above we're looking for a category with a url equal to `test`.

We can generate a monthly archive for categories by using `category.monthly_archive` and it will return an array.