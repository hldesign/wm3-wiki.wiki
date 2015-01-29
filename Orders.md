# Webshop - Orders

## Liquid

### Order
```liquid
number           # Order number
item_total       # Order items total cost
shipment_total   # Shipment total cost
total            # Order items + shipment cost
item_count       # Number of items
campaign_code
order_items      # Array with OrderItemDrop
campaign         # CampaignDrop
campaign?        # Boolean: true or false
has_campaign?    # Alias for campaign?
```

### Cart
CartDrop extends all functionality of an OrderDrop.

```liquid
exists?              # Boolean: true or false
empty?               # Boolean: true or false
url                  # Cart path
checkout_url         # Checkout path
shipping_methods     # Array with ShippingMethodDrop
```

## Webshop - Order notifications

### Quantity removed - alert

Occurence: When the quantity of a product added to the cart exceeds the stock quantity. For non backorderable products.    
Translation key: `quantity_removed`    
Type: alert    
Available params: 
```
sku
id
variant_id
removed_quantity
old_quantity
new_quantity
quantity
```
Translation example:  
`%{sku}: The quantity was changed from %{old_quantity} to %{new_quantity} due to stock availability`


### Product backordered message - warning

Occurence: When the quantity of a product added to the cart exceeds the stock quantity. For backorderable products.    
Translation key: `product_backordered_message`    
Type: warning    
Available params: 
```
sku
id
variant_id
quantity
available_quantity
out_of_stock_message
delivery_time_in_stock
delivery_time_out_of_stock
```
Translation example:  
`The product is not available in stock. Estimated delivery time: %{delivery_time_out_of_stock}.`

