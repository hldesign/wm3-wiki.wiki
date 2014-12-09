# Webshop - Variants

## Liquid

### VariantDrop

```liquid
id                # Unique database Identifier
sku               # Stock Keeping Unit (article number)
price             # Variant price
stock_item        # StockItemDrop (see bellow)
stock             # alias for stock_item
properties        # Array with PropertyDrop(s)
option_values     # Array with OptionValueDrop(s)
images            # Array with ProductImageDrop(s)
first_image       # ProductImageDrop or nil if does not exist.
in_stock?         # Boolean, true or false
```

### StockItemDrop

```liquid
quantity            # Number
backorderable       # Boolean: true or false
backorder_message   # Non translated backorder message
in_stock?           # Boolean: true or false
```