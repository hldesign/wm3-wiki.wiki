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