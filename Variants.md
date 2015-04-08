# Webshop - Variants

## Liquid

### VariantDrop

```liquid
id                # Unique database Identifier
sku               # Stock Keeping Unit (article number)
is_master?        # Boolean, true or false
master?           # Boolean, true or false
prices            # Returns PricesDrop. See below.
price             # Variant price for current user
stock_item        # StockItemDrop. See below.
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
for_sale?         # Returns true if the variant CAN be sold. Does not check stock item quantity.
not_for_sale?     # Returns true if the variant CANNOT be sold.
```

### StockItemDrop

```liquid
quantity                    # Number. Available quantity.
backorderable               # Boolean: true or false
out_of_stock_message        # Non translated backorder message
in_stock?                   # Boolean: true or false
delivery_time_in_stock      # String. Not translated
delivery_time_out_of_stock  # String. Not translated
```

### PricesDrop

```liquid
current             # PriceDrop for current customer price list price.
default             # PriceDrop for default price list price.
recommended         # PriceDrop for recommended price list price.
sale                # PriceDrop for customer ongoing sales price.
campaign            # PriceDrop for current campaign. Uses context variable 'campaign'.
```

### PriceDrop

```liquid
id                  # Returns the price id
include_tax         # Does the price include taxes?
include_tax?        # Does the price include taxes? 
exists?             # Does the price exist?
amount              # Returns the amount based on the customer seeing taxes or not.
pre_tax_amount      # Returns the amount without taxes.
after_tax_amount    # Returns the amount with taxes.
```
