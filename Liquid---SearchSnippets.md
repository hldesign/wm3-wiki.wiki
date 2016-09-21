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
