Search template is called `search.tpl`.

To get the search query use: 

```liquid
{{ search.query }}
```

To show result count use:

```liquid
{{ search.articles_count }}
{{ search.pages_count }}
{{ search.files_count }}
{{ search.list_rows_count }}
```

In that template we have access to the tag `search`. And can loop through pages and articles found:

### Articles ###
```liquid
{% for article in search.articles %}
 {{ article.title }}
 {{ article.excerpt }}
{% endfor %}
```

### Pages ###
```liquid
{% for page in search.pages %}
 {{ page.title }}
 {{ page.excerpt }}
{% endfor %}
```

### Files ###
```liquid
{% for file in search.files %}
 <a href="{{ file.url }}">{{ file.pretty_name }}</a>
{% endfor %}
```

### List rows ###
```liquid
{% for row in search.list_rows %}
 <a href="{{ row.url }}">{{ row.search_title }}</a>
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