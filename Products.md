# Webshop - Products

## Liquid

### Products
Products are accessible through:
* `products` - access all the products in the webshop or search page.
* `group.products` - access all the products in the current group.

### ProductsDrop (multiple)

Products drop standard methods:
```liquid
total_count        # Products count without any filters, besides search and group.
total_size         # Same as `total_count`.
count              # Products count with filters.
filter             # Applies filters to products. See note(1).
search             # Applies the search term to products. See note(2).
max_price          # Returns the highest price for the products. See note (3).
preload_prices     # Preloads the product prices. May slow things down if not used properly.
preload_groups     # Preloads the product groups.
sales              # Only display products with ongoing sales.
random_4           # Returns random products. The number specifies how many products are returned. Products are only filtered by store, group, campaign or sales. No other filters apply.
sort.name_asc      # Orders the returned products by 'Name ascending'. Supported values: 'rank', 'name_asc', 'name_desc', 'position_asc', 'position_desc', 'price_asc', 'price_desc'
sort["available_on:desc"] # Orders the returned products by 'available_on descending'.
```
* note(1) - Supported filters: min price, max price, properties and option types.
* note(2) - It will filter the products by the first of the following params: search, term, q.
* note(3) - Variant prices will be included. Ignores filters except search and group.

#### sorting products

There are two ways of sorting products. The first allows sorting based on complex values, rank and price in particular. Rank is a search rating "how well the product matches the search". Price is based on campaigns, the customer et cetera. You use this sort method by using "_" to separate the property from the direction; id est `price_desc`.

The second way of sorting is simpler and because of this allows sorting on multiple values at the same time. This kind of sorting is used when you separate the direction with ":", `position:asc` for instance. 

The main advantage of this sort method is that it allows you to sort on properties, `property.name_of_property:asc`, and that it allows sorting on more than one thing, `position:asc property.height:asc property.width:asc property.weight:asc`. Valid separators are " ", ";" and "," .

The second way of sorting is also available from GET parameters. `?order[]=property.text:asc&order[]=property.number:asc` will sort products first by the property named "text", then by the property named "number"; unless the liquid overrides it. `?order=property.text:asc;property.number:asc` will do the same.

See [Product snippets](Product-Snippets)

Products drop pagination:
```liquid
all                         # All products
count                       # Products count for current filters
size                        # Same as `count`
limit.10.all                # First 10 products
offset.10.all               # Skips the first 10 products
offset.10.limit.10.all      # Skips the first 10 products and returns next 10
first                       # First product
offset.10.first             # Skips the first 10 and returns the next product
paginate                    # Products for current page. Defaults to 20 per page
limit.10.paginate           # Products for current page. 10 per page. Don't assign this in an include, assign form group or products template.
offset.5.paginate           # Products for current page. Skips first 5 and shows 20 per page
offset.5.limit.10.paginate  # Products for current page. Skips first 5 and shows 10 per page
page                        # Current page number
```

See [Product snippets - pagination](Product-Snippets#product-pagination)

### ProductDrop (single)


```liquid
available_in_country?                  # Is the product available in the current country?
available_on                           # Date when product is available in webshop 
description                            # Wysiwyg
files                                  # Array with ProductFileDrop(s)
files_distinct                         # Array with ProductFileDrop(s). Non-repeated files.
first_image                            # ProductFileDrop with the first image or nil if does not exist.
has_variants?                          # True or false
id                                     # product url
images                                 # Array with ProductFileDrop(s). Returns only the images from the files array.
images_distinct                        # Array with ProductFileDrop(s). Non-repeated images.
master                                 # VariantDrop
name
option_types                           # Array with OptionTypeDrop
option_types_with_variants             # Preloads variants
option_types_with_variants_and_prices  # Preloads variants and variant prices
options                                # Same as `option_types`
options_with_variants                  # Same as `option_types_with_variants`
options_with_variants_and_prices       # Same as `option_types_with_variants_and_prices`
price                                  # Lowest product variant's price for current user.
prices                                 # Returns PricesDrop. See variants page.
product_relations_foo                  # Array with ProductRelationDrop
properties                             # Array with ProductPropertyDrop
property_bar                           # ProductPropertyDrop representing the property with the name bar
recommend_url                          # Path for sending an email recommendation for the master variant.
relation_foo                           # Array with ProductDrop representing the products of foo relation
shipping_category                      # ShippingCategoryDrop
shipping_category_id                   # Integer. WM3 identifier for shipping category
short_description                      # Wysiwyg
url                                    # Path for the product
variants                               # Array with VariantDrop
wm3_id                                 # Unique database Identifier
groups                                 # Array with GroupsDrop
```

See [Product snippets](Product-Snippets)

### Templates

Product template names need to start with "products." and have the extension ".ws", a valid product template name would be products.awesome_product.ws.

In a product page we have access to product editables:

```liquid
{{ 'main' | product_editable }}
```

A product can have multiple editables but the name cannot be the same. It's used as a unique identifier.

You can add a class to an editable, use following:

```liquid
{{ 'main' | product_editable: class: 'my-class' }}
```

If you want to create an editable and specify the type, use:
```liquid
{{ 'main' | product_editable: type: 'p' }}
```
You can check if an editable has content or not using:

```liquid
{{ 'main' | has_product_editable }}

{{ 'main' | product_editable_if_has }}
```

The above will return `true` or `false`.


### Variants
See [Variants](Variants)

### Recommend a product/variant

```liquid
{% wm3form variant.recommend_url %}
  <input name="sender[email]" type="email">
  <input name="sender[name]" type="text">
  <input name="sender[description]" type="text">

  <button type="submit">Recommend</button>
{% endwm3form %}
```
