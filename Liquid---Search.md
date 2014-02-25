Search template is called `search.tpl`.

To get the search query use: 

```liquid
{{ search.query }}
```

To show result count use:

```liquid
{{ search.articles_count }}
{{ search.pages_count }}
```

In that template we have access to the tag `search`. And can loop through pages and articles found:

### Articles ###
```liquid
{% for article in search.articles %}
 {{ page.title }}
 {{ page.excerpt }}
{% endfor %}
```

### Pages ###
```liquid
{% for page in search.pages %}
 {{ article.title }}
 {{ article.excerpt }}
{% endfor %}
```

We can also use `search.query` to get the search parameter.

The search form should look something like this:

```html
<form action="/s" method="get">
  <input type="text" name="q" />
  <button type="submit">Search</button>
</form>
```