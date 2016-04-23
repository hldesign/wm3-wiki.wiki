# Webshop - Shipping method and Shipment

## Liquid

### Shipping method

```liquid
id                 # WM3 identifier
name
presentation
price              # Cost for the order
is_default
is_default?
```

### Shipping option

```liquid
id                               # Shipping method WM3 identifier
name                             # Shipping method name
presentation                     # Shipping method presentation
is_default                       # Default shipping method?
is_default?                      # Default shipping method?
price                            # Shipping cost for the order
amount                           # Same as price since there is only 1 ship cost per order.
pre_tax_amount
included_tax_total
additional_tax_total
shipping_method_id
free_shipping_threshold          # Free shipping threshold.
free_shipping_minimum            # Minimum item total required for free shipping.
free_shipping_remaining_amount   # Remaining amount to achieve free shipping.
free_shipping_amount_left        # Amount left to achieve free shipping.
```

### Shipment

```liquid
id
state
number             # Shipment number in the webshop
shipping_method    # ShippingMethodDrop
tracking_number
tracking_url
shipment_items     # Array<ShipmentItemDrop>
```

### Shipment Item

```liquid
id
state
quantity
order_item     # OrderItemDrop
```

### Shipping Category

```liquid
id             # Shipping category WM3 identifier
name           # Shipping category name
presentation   # Shipping category localised presentation
is_default     # Boolean. Default shipping category?
is_default?    # Same as is_default
```

