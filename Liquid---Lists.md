The fetch a specific list we use the tag `lists`. In the example below we're fetching a list called players:

```liquid
{% for player in lists.player.rows %}
  ...
{% endfor %}
```
If you prefer to use an array syntax we can do the example above like this:

```liquid
{% for player in lists['player']%}
  ...
{% endfor %}
```

## Single rows ##

The url for single rows is `/l/:list_url/:id`.

The template hierarchy for single list rows are: 

* `lists.{:list_url}.tpl`
* `lists.tpl`