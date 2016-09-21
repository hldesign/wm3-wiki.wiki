## Attributes: ##

Below is a list with all the attributes we can use with a search object:

```liquid
1. search.query           # returns the query that was searched for
2. search.articles_count  # returns the amount of articles matching the search query
3. search.pages_count     # returns the amount of pages matching the search query
4. search.files_count     # returns the amount of files matching the search query
5. search.list_rows_count # returns the amount of list rows matching the search query
6. search.articles        # returns an array of article drops
7. search.pages           # returns an array of page drops
8. search.files           # returns an array of media file drops
9. search.list_rows       # returns an array of list row drops
```

## Templates ##
Search template is called `search.tpl`.
In that template we have access to the tag `search`.

See [Search snippets](Liquid---Search-Snippets)

The search form should look something like this:

```html
<form action="/s" method="get">
  <input type="text" name="q" />
  <button type="submit">Search</button>
</form>
```