Login form for extranet user should look something like this:

```html
{{ request.alert }}
<form action="{{ extranet_user.login_path }}" method="post">
  <input type="text" name="username" placeholder="Username" />
  <input type="password" name="password" placeholder="Password" />
  <button>Log in</button>
</form>
```

The tag `{{ request.alert }}` will display an error message if the credentials is invalid. We can use site translations to set what message should be used. Add a key called `extranet.invalid_login`.

To log out we need a link like this:

```liquid
<a href="{{ extranet_user.logout_path }}">Log out</a>
```

When logged in users can view protected pages if they're assigned to the correct extranet group that the protected page requires.

To redirect user when login use: 

```liquid
<input type="hidden" name="redirect_to" value="/page-url" />
```

We can access the logged in user using the `extranet_user` tag. The following attributes is available:


```liquid
extranet_user.logged_in?
extranet_user.username
extranet_user.login_path
extranet_user.logout_path
```

A full example would look something like this:


```liquid
{% if extranet_user.logged_in? %}
  <a href="{{ extranet_user.logout_path }}">Log out</a>
{% else %}
  {{ request.alert }}
  <form action="{{ extranet_user.login_path }}" method="post">
    <input type="text" name="username" placeholder="Username" />
    <input type="password" name="password" placeholder="Password" />
    <button>Log in</button>
  </form>
{% endif %}
```