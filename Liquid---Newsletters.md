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

The following attributes is available for newsletter template:

```liquid
newsletter.id
newsletter.url
newsletter.name
newsletter.subject
subscriber.name
subscriber.email
subscriber.company
subscriber.unsubscribe_url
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



### Importing subscribers
Create a .csv file with following columns:

```liquid
Name;email
```