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