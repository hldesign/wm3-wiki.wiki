## Loops ##
Here's an example on how we loop threw the latest 10 articles:

```liquid
{% for article in articles.all.10 %}
  <article>
    <h2 class="article-page-title"><a href="{{ article.url }}" title="{{ article.title }}">{{ article.title }}</a></h2>
    <div class="entry">
      {{ article.content }}
    </div>
  </article>
{% endfor %}
```
If we only want to get specific categories in loop use:

```liquid
{% for article in articles.only_cat1_cat2.10 %}
  <article>
    <h2 class="article-page-title"><a href="{{ article.url }}" title="{{ article.title }}">{{ article.title }}</a></h2>
    <div class="entry">
      {{ article.content }}
    </div>
  </article>
{% endfor %}
```

If we want to exclude articles that have any of the specified categories:

```liquid
{% for article in articles.except2_cat2_cat5.8 %}
  <article>
    <h2 class="article-page-title"><a href="{{ article.url }}" title="{{ article.title }}">{{ article.title }}</a></h2>
    <div class="entry">
      {{ article.content }}
    </div>
  </article>
{% endfor %}
```

If we want to exclude articles that have all of the specified categories:

```liquid
{% for article in articles.except_cat2_cat5.8 %}
  <article>
    <h2 class="article-page-title"><a href="{{ article.url }}" title="{{ article.title }}">{{ article.title }}</a></h2>
    <div class="entry">
      {{ article.content }}
    </div>
  </article>
{% endfor %}
```

## Pagination ##

```liquid
{% for article in articles.paginate.10 %}
  <article>
    <h2 class="article-page-title"><a href="{{ article.url }}" title="{{ article.title }}">{{ article.title }}</a></h2>
    <div class="entry">
      {{ article.content }}
    </div>
  </article>
{% endfor %}
<ul class="pagination">
  <li class="previous">{{ 'previous' | paginate_previous_link }}</li>
  <li class="next">{{ 'next' | paginate_next_link }}</li>
</ul>
```

Notice the `paginate` in `{% for article in articles.paginate.10 %}`.

**NOTE:** Pagination can only be used once on a page.
