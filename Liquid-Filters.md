## Liquid Filters ##

### Array Filters ###

`select` - returns a new array consisting of entries for which the statement returns true.
```
# Array with people with first and last names.
{% assign people_named_test = people | select: 'last_name','test' %}

# The property departments for each person returns an array with Department objects.
# To filter all people that belong to department named 'Developers', we need to pass 
# an extra parameter.
{% assign developers = people | select: 'departments','name','Developers' %}

```