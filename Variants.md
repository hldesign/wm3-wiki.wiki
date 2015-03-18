# Webshop - Variants

## Liquid

### VariantDrop

```liquid
id                # Unique database Identifier
sku               # Stock Keeping Unit (article number)
is_master?        # Boolean, true or false
master?           # Boolean, true or false
prices            # Returns PricesDrop. See bellow.
price             # Variant price for current user
stock_item        # StockItemDrop. See bellow.
stock             # alias for stock_item
properties        # Array with PropertyDrop(s)
option_values     # Array with OptionValueDrop(s)
images            # Array with ProductImageDrop(s)
first_image       # ProductImageDrop or nil if does not exist.
in_stock?         # Boolean, true or false
property_size     # PropertyDrop. Returns the variant's property for the specified name,
                  # in this case 'size'.
option_type_size  # OptionValueDrop. Returns the variant's option value for the option type
                  # with the specified name, in this case 'size'.
```

### StockItemDrop

```liquid
quantity            # Number
backorderable       # Boolean: true or false
backorder_message   # Non translated backorder message
in_stock?           # Boolean: true or false
```