## Attributes: ##

Below is a list with all the attributes we can use with a lists object:

```liquid
1. lists.list_url.rows (returns an array of list row drops)

```

## Templates ##
The lists object is available in all templates.

See [Lists snippets](Liquid---Lists-Snippets)

## Single rows ##

### Attributes of list object: ###

```liquid
1. list.column_name   # returns the value of that column
2. list.list_name     # returns the name of the list
3. list.rows          # returns an array of list rows
```

### Templates ###

The url for single rows is `/l/:list_url/:id`.

The template hierarchy for single list rows are: 

* `lists.{:list_url}.tpl`
* `lists.tpl`

In these templates we have direct access to the list object.

To display current list attributes in template use:

```
{{ list.method_name }}
{{ list.list_name }}
```

See [Lists snippets for examples of accessing row values](Liquid---Lists-Snippets)