# Webshop - Orders

## Attributes: ##

Below is a list with all the attributes we can use with an order object:

```liquid
number                    # Order number
item_total                # Order items total cost
shipment_total            # Shipment total cost
included_tax_total        # Included tax total. Ex: VAT in Europe.
additional_tax_total      # Additional tax total. This is used if the store has after sales taxes.
adjustments_total         # Sum of all taxes and additional adjustments (not supported at the moment)
pre_tax_total             # Pre tax total.
after_tax_total           # Same as total
item_pre_tax_total        # Item pre tax total
item_after_tax_total      # Same as item total
shipment_pre_tax_total    # Shipment pre tax total
shipment_after_tax_total  # Same as shipment_total
discount_total            # The total order discount applied to the order.
discount_additional_tax_total
discount_included_tax_total
total                     # Order items + shipment cost
payment_total             # What the customer has paid
weight_total              # Total weight of all order_items product variant
item_count                # Number of items
campaign_code
order_items               # Array with OrderItemDrop
campaign                  # CampaignDrop
campaign?                 # Boolean: true or false
has_campaign?             # Alias for campaign?
shipments                 # Array<ShipmentDrop>
payment_method            # Returns PaymentMethodDrop. Order payment method.
has_shipping_option?      # Boolean: true or false
has_shipping_method?      # Boolean: true or false
shipping_option           # Returns ShippingOptionDrop. Selected shipping option.
dynamic_fields            # DynamicFieldsDrop for order
item_dynamic_fields       # DynamicFieldsDrop for new order item
order_strategy_errors     # A list of the configured errors currently affecting the order; should be translated.
order_strategy_errors?    # If the order has any error configured errors at all.
strategy_max_total        # Max total allowed by strategies
strategy_max_item_total   # Max item total allowed by strategies
strategy_min_total        # Min total allowed by strategies
strategy_min_item_total   # Min item total allowed by strategies
comment_customer          # A comment for the customer. This is not very useful in the checkout, but could be
                          # useful in an order history for the customer.
email                     # The email for order confirmations et cetera.
email_cc                  # Any emails that should recieve a cc of all order emails.
email_bcc                 # Any emails that should recieve a bcc of all order emails.
```

The `strategy_max_total`, `strategy_max_item_total`, `strategy_min_total` and `strategy_min_item_total` values are not completely reliable, strategies have more possible behaviour than can be expressed by a single scalar. They assume that _nothing_ other than the respective totals change which is often untrue, for instance a discount can be applied once a certain order total has been met. They are best guesses, for instance if a strategy applies to `min_total` and `min_item_total` is queried, the difference between the two will be accounted for; assuming it stays the same.   

### Cart
CartDrop extends all functionality of an OrderDrop.

```liquid
exists?              # Boolean: true or false
empty?               # Boolean: true or false
url                  # Cart path
checkout_url         # Checkout path
shipping_methods     # Array with ShippingMethodDrop
```

# Webshop - Order notifications

## Notification messages

### Stock exceeded - alert

*For non backorderable products*
Occurrence: When the requested quantity for a product or the existent quantity of the order item exceeds the stock quantity. See [Quantity removed](Orders#quantity-removed---alert).
Translation key: `stock_exceeded`
Type: alert
Available params:
```
sku
id
variant_id
```
Translation example:
`%{sku}: Requested quantity exceeds stock availability`


### Quantity removed - alert

*For non backorderable products*
Occurence: When the requested quantity for a product or the existent quantity of the order item exceeds the stock quantity but there is a lesser amount in stock. The existent stock quantity is used instead.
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


### Not available - alert

Occurrence: When the requested variant or the existent order item is no longer available. Not available variants are not listed in the webshop. This could be due to the product or variant being disabled or the 'available on' date being changed.
Translation key: `not_available`
Type: alert
Available params:
```
sku
id
variant_id
quantity
```
Translation example:
`%{sku}: The variant is no longer available.`


### Not for sale - alert

Occurrence: When the requested variant or the existent order item is no longer for sale. Not for sale variants are still listed in the webshop. This is caused by changing the 'not for sale' setting of the associated stock.
Translation key: `not_for_sale`
Type: alert
Available params:
```
sku
id
variant_id
quantity
```
Translation example:
`%{sku}: The variant is not available for sale in the webshop. Please contact the store for further information.`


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


### Variant removed - notice

Occurrence: When the variant/order item is removed from the card.
Translation key: `variant_removed`
Type: notice
Available params:
```
sku
id
variant_id
```
Translation example:
`%{sku} was removed from your order.`


### Payment errors - alert

```
invalid_payment_settings     # Payment settings were not configured properly
invalid_payment_request      # Communication error
invalid_order_configuration  # Something went wrong with the order or payment that prevented the checkout to proceed
invalid_klarna_request       # Something went wrong with klarna request/answer
```

## Liquid

Notifications:
```liquid
cart.notifications.by_type           # { 'warning' => [ n1, ... ], 'alert' => [ ... ], ... }
cart.notifications.by_variant_id     # { 45 => { 'warning' => [ n1, ... ], ... }, 78 => ... }
cart.notifications.by_order_item_id  # { 4353 => { 'warning' => [ n1, ... ], ... }, 5356 => ... }
```
Message:
```liquid
notification.message   # translated message
n.sku                  # attribute 'sku'
n.out_of_stock_message # attribute 'out_of_stock_message'
n.attr1                # attribute 'attr1'
...
```

Example:
```liquid
{% assign notifications = cart.notifications.by_variant_id %}

{% for n in notifications[item.variant_id].warning %}
  <p class="warning">{{ n.message }}</p>
{% endfor %}

# or

{% for type in notifications[item.variant_id] %}
  {% for n in type[1] %}
    <p class="{{type[0]}}">{{ n.message }}</p>
  {% endfor %}
{% endfor %}

```
