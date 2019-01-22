## Attributes: ##

Below is a list with all the attributes we can use with an article object:

```liquid
1. article.id
2. article.title
3. article.url
4. article.published_at
5. article.preview          # The preview image associated with the article
6. article.content          # this should not be used in articles.single.tpl
7. article.category_names   # Returns an array with category objects
8. article.tags
9. article.products
10. article.account.full_name
11. article.preview_text
12. article.preview_text_or_default_preview_text
13. article.title_or_default_title
14. article.content_or_default_content

```

## Templates ##
Normally an article response to a template called `articles.single.tpl` but we can also create category based templates. If an article is categorized with `General`, we could create a template called `articles.single.general.tpl` and it will be used instead. It uses the **category url** to determine the name of the template.

## Editable ##

To create an article editable we use the following syntax:

```liquid
{{ article_editable }}
{{ article_editable_or_default }}
```

**NOTE:** Articles can only have one editable!

See [Article snippets](Liquid-Article-Snippets)

## Categories ##

Article categories also have a hierarchy of templates we can use.

```liquid
1. articles.category.{url}.tpl
2. articles.category.tpl
3. articles.archive.tpl
```

In this template we can access a `category` tag, that contains information about the category, and an `archive` tag, that contains all articles.

**NOTE:** See the Archive section on how to use the `archive` tag.

See [Article category snippets](Liquid-Article-Category-Snippets)

## Archive ##

When listing articles from specific date, e.g montly archive we use the `articles.archive.tpl` template.

We then have the tag `archive` that contains all articles found.

**NOTE:** One thing to remember is that we must set a limit:

```liquid
{% for article in archive.articles.10 %}
  ...
{% endfor %}
```

## Monthly Archive ##

See [Article archive snippets](Liquid-Article-Archive-Snippets)