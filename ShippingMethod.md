# Webshop - Shipping method and Shipment

## Liquid

### Shipping method

```liquid
id
name
presentation
price              # Cost for the order
is_default
is_default?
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