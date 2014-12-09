# Webshop - Orders

## Liquid

### OrderDrop
```liquid
number           # Order number
item_total       # Order items total cost
shipment_total   # Shipment total cost
total            # Order items + shipment cost
item_count       # Number of items
campaign_code
order_items      # Array with OrderItemDrop
campaign         # CampaignDrop
```

### CartDrop
CartDrop extends all functionality of an OrderDrop.

```liquid
exists?              # Boolean: true or false
empty?               # Boolean: true or false
url                  # Cart path
checkout_url         # Checkout path
shipping_methods     # Array with ShippingMethodDrop
```
