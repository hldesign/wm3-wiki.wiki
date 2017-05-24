# Webshop - Payments & Payment Methods

## Payment method

### Liquid
```liquid
id
merchant_id
terms_uri
environment
settings
active?
name                  # DEPRECATED! Replace all occurrences with presentation
backend_name          # The `name` attribute in the admin section
presentation          # Localised presentation
description           # Localised description
gateway_identifier
provider_type         # Alias for gateway_identifier
invoice_fee?
invoice_fee
default?
is_default?           # Alias for default?
logo?
info_image?
tooltip?
logo
info_image
tooltip
javascript            # Script tag
```

### Liquid filter tags

* `payment_method_logo`         - Usage: `{{ pm | payment_method_logo: 'color' }}`. If the color isn't specified, the default is used.  
* `payment_method_info_image`   - Usage: `{{ pm | payment_method_info_image: 'color', 'version' }}`. If the arguments are not specified, the default is used.
* `payment_method_tooltip`      - Usage: `{{ pm | payment_method_tooltip: 'color', 'version', 'width' }}`. If the arguments are not specified, the default is used.  
   
Note: `pm` is a `Shop::PaymentMethodDrop`
