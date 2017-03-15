There's shortcut tags that we can use to access paths and urls we need when we create templates.

To access a stylesheet or javascript file we use the following syntax:

```liquid
{{ 'application.css' | template_path }}
{{ 'application.js' | template_path }}
```

To access template assets we use:

```liquid
{{ 'logo.png' | asset_path }}
```

We can also access files from the media archive by using:
```liquid
{{ '{:id}_my.pdf' | media_path }}
```
