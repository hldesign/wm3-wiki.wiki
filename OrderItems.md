# Webshop - Order Items

## Liquid

### Order item
```liquid
variant_id
amount
quantity
url
name
product                 # ProductDrop
variant                 # VariantDrop
sku
unit_price
unit_pre_tax_amount
unit_after_tax_amount
original_unit_price     # Shortcut for item.variant.prices.current.amount
amount                  # Returns unit_price * quantity
pre_tax_amount
after_tax_amount
total                   # Alias for amount.
original_amount
original_total
quantity_field_name
campaign?
remove_url
dynamic_fields          # DynamicFieldsDrop
```