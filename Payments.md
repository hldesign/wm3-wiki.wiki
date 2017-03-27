# Webshop - Payments & Payment Methods

## Payment method

### Liquid
```liquid
id
merchant_id
terms_uri
environment
name
presentation
backend_name
gateway_identifier
provider_type         # Alias for gateway_identifier
has_invoice_fee?
invoice_fee
settings
active?
is_default?
default?              # Alias for is_default?
logo?
info_image?
tooltip?
logo
info_image
tooltip
javascript            # Script tag
```

### Liquid filter tags

``payment_method_logo``         # Ex: `{{ pm | payment_method_logo: color }}`
```payment_method_info_image```
```payment_method_tooltip```
