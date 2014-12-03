## Liquid Blocks ##

### WM3 form

This block generates a form skeleton for you with an hidden authentication token.    
It receives 1 or more values:    
The first param is the url and this is required. The url can be a string or a liquid variable.     
The remaining values will be added to the `<form>` element, it can be class, id, data, etc. These can be separated with `,` or an empty space.  
Note: Url needs to be always followed by a comma `,` if there are more values.

Usage examples:
```
{% wm3form "/forms/test" %}
  <input name="name" placeholder="Your name" type="text">
  <input type="submit" value="Submit">
{% endwm3form %}

{% wm3form "/forms/test", class="form", id="mytestform" %}
  <input name="name" placeholder="Your name" type="text">
  <input type="submit" value="Submit">
{% endwm3form %}

{% wm3form customer.login_url, class="form", id="mytestform" %}
  <input name="name" placeholder="Your name" type="text">
  <input type="submit" value="Submit">
{% endwm3form %}

```