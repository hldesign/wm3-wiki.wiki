## Attributes: ##

Below is a list with all the attributes we can use with a media file object:

```liquid

file.small         # Get the small size of the file (200x200>)
file.medium        # Get the medium size of the file (800x800>)
file.original      # Get the original size of the file
file.url           # Alias for `file.original`
file.pretty_name   # Get pretty name set in media archive
```
**NOTE:** If the file is not an image then the real file url will be returned from all methods.

We can fetch all files that's located in a directory using liquid.

```liquid
{% for file in media[folder_id] %}
  <li>
    {{ file.url }}
  </li>
{% endfor %}
```



