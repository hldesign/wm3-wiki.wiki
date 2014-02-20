## Templates ##
Normally an article response to a template called `articles.single.tpl` but we can also create category based templates. If an article is categorized with `General`, we could create a template called `articles.single.general.tpl` and it will be used instead. It uses the **category url** to determine the name of the template.

## Editable ##

To create an article editable we use the following syntax:

```liquid
{{ article_editable }}
```

**NOTE:** Articles can only have one editable!

## Loops ##
Here's an example on how we loop threw the latest 10 articles:

```liquid
{% for article in articles.all.10 %}
  <article>
    <h2 class="article-page-title"><a href="{{ article.url }}" title="{{ article.title }}">{{ article.title }}</a></h2>
    <div class="entry">
      {{ article.content }}
    </div>
  </article>
{% endfor %}
```
If we only want to get specific categories in loop use:

```liquid
{% for article in articles.only_cat1_cat2.10 %}
  <article>
    <h2 class="article-page-title"><a href="{{ article.url }}" title="{{ article.title }}">{{ article.title }}</a></h2>
    <div class="entry">
      {{ article.content }}
    </div>
  </article>
{% endfor %}
```

If we want to exclude specific categories in loop use:

```liquid
{% for article in articles.except_cat2_cat5.8 %}
  <article>
    <h2 class="article-page-title"><a href="{{ article.url }}" title="{{ article.title }}">{{ article.title }}</a></h2>
    <div class="entry">
      {{ article.content }}
    </div>
  </article>
{% endfor %}
```

## Pagination ##

```liquid
{% for article in articles.paginate.10 %}
  <article>
    <h2 class="article-page-title"><a href="{{ article.url }}" title="{{ article.title }}">{{ article.title }}</a></h2>
    <div class="entry">
      {{ article.content }}
    </div>
  </article>
{% endfor %}
<ul class="pagination">
  <li class="previous">{{ 'previous' | paginate_previous_link }}</li>
  <li class="next">{{ 'next' | paginate_next_link }}</li>
</ul>
```

Notice the `paginate` in `{% for article in articles.paginate.10 %}`.

**NOTE:** Pagination can only be used once on a page.

## Attributes: ##

Below is a list with all the attributes we can use with an article object:

```
#!liquid
article.id
article.title
article.url
article.published_at
article.preview
article.content (this should not be used in articles.single.tpl)
article.category_names (Returns an array with category objects)
article.category_links (Returns a string with category links separated by ,)
```

## Categories ##

Article categories also have a hierarchy of templates we can use.

```liquid
1. articles.category.{url}.tpl
2. articles.category.tpl
3. articles.archive.tpl
```

In this template we can access a `category` tag, that contains information about the category, and an `archive` tag, that contains all articles.

**NOTE:** See the Archive section on how to use the `archive` tag.

We can loop threw all categories by using the `articles.categories` tag:

```liquid
<ul>
  {% for category in article_categories.all %}
    <li><a href="{{ category.url }}">{{ category.name }}</a></li>
  {% endfor %}
</ul>
```

To fetch a specific category use:


```liquid
{% assign cat = article_categories.test %}
{% if cat %}
  <ul>
    {% for article in cat.articles.10 %}
      <li>{{ article.title }}</li>
    {% endfor %}
  </ul>
{% endif %}
```

In the example above we're looking for a category with a url equal to `test`.

We can generate a monthly archive for categories by using `category.monthly_archive` and it will return an array.

## Archive ##

When listing articles from specific date, e.g montly archive we use the `articles.archive.tpl` template.

We then have the tag `archive` that contains all articles found.

One thing to remember is that we must set a limit:

```
{% for article in archive.articles.10 %}
  ...
{% endfor %}
```

## Monthly Archive ##

```liquid
<ul>
  {% for frame in articles.monthly_archive %}
    <li><a href="{{ frame.url }}">{{ frame.month }} - {{ frame.year }}</a></li>
  {% endfor %}
</ul>
```

Within the loop above we can access the following variables:

```liquid
frame.year  // e.g "2013"
frame.month // e.g "December"
frame.url   // e.g "/a?date=2013-11"
frame.count // Number of articles within this frame
```