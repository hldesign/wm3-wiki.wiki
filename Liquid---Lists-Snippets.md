To fetch a specific list we use the tag `lists`. In the following example we have a list called players with a text column 'full_name'. We use this syntax to fetch information related to this list:

```liquid
{{ lists.player.list_name }}
{% for player in lists.player.rows %}
  {{ player.full_name }}
  ...
{% endfor %}
```

In the previous example, we iterated over all list rows, but we can choose to list only the rows that contain a specific value in a certain column. For example, if we want to have only players with the position 'goalkeeper' and then players with position "centre forward", we can do the following:

```liquid
Goalkeeper
{% for player in lists.player.position.goalkeeper %}
  {{ player.full_name }}
{% endfor %}

Centre Forward
{% for player in lists.player.position['centre forward'] %}
  {{ player.full_name }}
{% endfor %}
```

### List relations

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

Listing rows by column value in list relation columns has an extra step, you need to specify the column of the related list to search for the value. Using the previous example, we have:

```liquid
BMW
{% for player in lists.player.cars.brand.BMW %}
  {{ player.full_name }}
{% endfor %}
```

**Notes**:
* Names need to be exact match, it is case sensitive.
* Names with special characters need to be used inside []. For example, trying to access the välmående column: `lists.player['välmående']`


### Webshop relations

If a list has a column of webshop type, when accessing the row's column value, an array of either `CampaignDrop`, `GroupDrop`, `VariantDrop` will be returned, depending on the chosen type.

An example for a slideshow list with a column named `campaigns` of type `campaigns` would be:

```liquid
{% for slideshow in lists.campaigns_slideshow.rows %}
  {% for campaign in slideshow.campaigns %}
    <h1>{{ campaign.name }}</h1>
  {% endfor %}
{% endfor %}
```


