To list through all **visible** newsletters use this:

```liquid
{% for newsletter in newsletters.all %}
  <li>
    {{ newsletter.name }}<br />
    {{ newsletter.url }}
  </li>
{% endfor %}
```

### Templating 

To create editables for newsletter template use:

```liquid
{{ 'main' | newsletter_editable }}
```

To create a subscribe form use following:

```liquid
<form action="/n/subscribe" method="post">
   <input type="hidden" name="group" value="myAwesomeGroupName">
   <input type="email" name="subscriber[email]" class="sign-up" placeholder="E-mail" required/>
   <input type="text" name="subscriber[name]" class="sign-up" placeholder="Name" />
   <input type="text" name="subscriber[company]" class="sign-up" placeholder="Company"/>
   <button class="button">Skicka</button>
</form>
```

Note that only **email** is required to subscribe

Subscribers added through form will be available in group the _Web_

In order to add subscribers to a specific subscribers group add the following to the above form:

```liquid
<input type="hidden" name="group" value="name_of_subscriber_group">
```
