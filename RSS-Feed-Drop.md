## Usage: ##

Let's say you have registered a RSS feed with the key "jesper_talk", the feed is then accessible through `rss_feeds` drop object.  

**Example**:
```
{% assign feed = rss_feeds.get_jesper_talk %}
```

The `rss_feed` (jesper_talk) object has following methods:
```
.items (returns array of RssFeedItemDrop)
```
**Example: (.items)**
```
{% assign feed = rss_feeds.get_jesper_talk %}
{% for item in feed.items %}
  {{ item.title }}
  {{ item.description }}
{% endfor %}
```

Note: Invalid tag will return a list of all available tag.

## Custom keys
If you are missing tags in the available tags list, its likey that they arn't included in RSS Standard Parser Library. Some tags requires to be explicitly defined in the RSS Parser. You can do this by adding each tag in the `Custom tags` field.
The custom tags will be accessible just like the ordinary tags. Adding each tag with a comma and a space as separator (tag1, tag2, tag3).

Note: ordinary tags between feeds can probably differ

**Example**
```
Custom tags: je:handsome, je:Cool, extraOrdinary

{% assign feed = rss_feeds.get_jesper_talk %}
{% for item in feed.items %}
  {{ item.title }}
  {{ item.je_handsome }}
  {{ item.je_Cool }}
  {{ item.extraOrdinary }}
{% endfor %}
```