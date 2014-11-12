# Webshop - Products

## Liquid

### Products
At the moment products are only accessible through a group: `group.products`
### Products - Pagination

```liquid
products.all                         # All products
products.count                       # Products count
products.limit.10.all                # First 10 products
products.offset.10.all               # Skips the first 10 products
products.offset.10.limit.10.all      # Skips the first 10 products and returns next 10
products.first                       # First product
products.offset.10.first             # Skips the first 10 and returns the next product
products.paginate                    # Products for current page. Defaults to 20 per page
products.limit.10.paginate           # Products for current page. 10 per page
products.offset.5.paginate           # Products for current page. Skips first 5 and shows 20 per page
products.offset.5.limit.10.paginate  # Products for current page. Skips first 5 and shows 10 per page
products.page                        # Current page number
```

