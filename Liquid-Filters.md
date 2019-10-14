## Liquid Filters ##

### Fallback
The fallback filter can be used to print a variable value if it is defined else print a default value.   
For example, we can replace:   
`{% if customer.full_name %}{{ customer.full_name }}{% else %}Mr. Anonymous{% endif %}`   
with:   
`{{ customer.full_name | fallback: 'Mr. Anonymous'}}`

### Array ###

`select` - returns a new array consisting of entries for which the statement returns true.
```
# Array with people with first and last names.
{% assign people_named_test = people | select: 'last_name','test' %}

# The property departments for each person returns an array with Department objects.
# To filter all people that belong to department named 'Developers', we need to pass 
# an extra parameter.
{% assign developers = people | select: 'departments','name','Developers' %}

```

### order_by ###

`order_by` allows collections to be ordered by properties of the values.

```
# Array with people with first and last names.
{% assign sorted_people_by_first_name = people | order_by: "first_name" %}
# Bruce Lee
# Bruce Schneier
# Bruce Springsteen
# Jessica Springsteen
# Xenia Boodberg

{% assign sorted_people_by_last_name_then_first_name = people | order_by: "last_name", "first_name" %}
# Xenia Boodberg
# Bruce Lee
# Bruce Schneier
# Bruce Springsteen
# Jessica Springsteen
```

It is possible to order by nested properties by specifying the nesting with dots:
```
{% assign sorted_people_by_last_name_then_first_name = people | order_by: "person.name" %}
```


If you _don't_ want the list to be ordered by `position` first, include it in the order you want it: 
```
{% assign sorted_people_by_last_name_then_first_name = people | order_by: "last_name", "first_name", "position" %}
```
The reason `position` is included first by default is that defining the order of things is the main reason for it to exist. _Not_ ordering by position is the exception.