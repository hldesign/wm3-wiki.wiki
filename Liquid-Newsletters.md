## Attributes: ##

The following attributes are available for newsletter template:

```liquid
newsletter.id
newsletter.url
newsletter.name
newsletter.subject
subscriber.name
subscriber.email
subscriber.company
subscriber.activate_url
subscriber.unsubscribe_url
subscriber.opt_in_url
subscriber.opt_out_url
```

The pages the links lead to can be customised by creating a Mailer template with the corresponding name: 
`subscriber_activation`, `subscriber_unsubscribe`, `subscriber_opt_in` or `subscriber_opt_out`.

Liquid methods:
```liquid
site             # Site liquid drop
subscriber       # Subscriber liquid drop
```

See [Newsletter snippets](Liquid-Newsletter-Snippets)

### Importing subscribers
Create a .csv file with following columns:

```liquid
Name;email
```
