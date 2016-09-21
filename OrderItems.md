# Webshop - Order Items

## Attributes: ##

Below is a list with all the attributes we can use with an order_item object:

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
quantity_field_name     # input field name for updating the quantity
campaign?
remove_url              # url for form to remove order item from cart.
dynamic_fields          # DynamicFieldsDrop
```