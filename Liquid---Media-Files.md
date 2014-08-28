We can fetch all files that's located in a directory using liquid.

```liquid
{% for file in media[folder_id] %}
  <li>
    {{ file.url }}
  </li>
{% endfor %}
```

A complete list of method to be used from the file:

```
# Get the small size of the file (200x200>)
file.small

# Get the medium size of the file (800x800>)
file.medium

# Get the original size of the file
file.original

# Alias for `file.original`
file.url
```

**NOTE:** If the file is not an image then the real file utl will be returned from all methods.