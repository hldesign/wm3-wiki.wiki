# Webshop Templates

### Invoice
Template name: `invoice`  
Template type: `Webshop`

Liquid methods:
```liquid
site          # Current site
locale        # Order locale
store         # Current store
order         # The order
customer      # Order customer. Some fields will be nil if it is a guest customer.
```

### Checkout

Template name: `checkout`
Template type: `Webshop`

### Processing

A page used for some payment types. This only needs to render the snippet, once it is done it will redirect to the next step.

Template name: `processing`
Template type: `Webshop`

If there is no `processing` template, `checkout` will be used.
