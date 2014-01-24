To fetch a specific list we use the tag `lists`. In the following example we have a list called players with a text column 'full_name'. We use this syntax to fetch information related to this list:

```liquid
{% for player in lists.player.rows %}
  {{ player.full_name }}
  ...
{% endfor %}
```
If you have a column with type single list linked to another list 'teams' you can access the associated row like this:

```liquid
{% for player in lists.player.rows %}
  {{ player.team.name }}
  ...
{% endfor %}
```
If you have a column with type multi list, you can access the associated rows like this:

```liquid
{% for player in lists.player.rows %}
  {% for car in player.cars %}
    {{ car.brand }}
  {% endfor %}
{% endfor %}
```
## Single rows ##

The url for single rows is `/l/:list_url/:id`.

The template hierarchy for single list rows are: 

* `lists.{:list_url}.tpl`
* `lists.tpl`