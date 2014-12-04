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
filter             # Applies filters to products. See note(1).
search             # Applies the search term to products. See note(2).
max_price          # Returns the highest price for the products. See note (3).
```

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
limit.10.paginate           # Products for current page. 10 per page
offset.5.paginate           # Products for current page. Skips first 5 and shows 20 per page
offset.5.limit.10.paginate  # Products for current page. Skips first 5 and shows 10 per page
page                        # Current page number
```
