# Webshop - Customers

## Liquid
```liquid
full_name
first_name
last_name
email
pay_taxes
see_taxes_in_webshop
company
organisation_number
phone
alternative_phone
use_bill_address
ship_address             # Address drop
shipping_address         # Alias for ship_address
bill_address             # Address drop
billing_address          # Alias for bill_address
locale                   # Locale registered with the customer and used in the emails.
register_url             # Url for customer registration
login_url                # Url for customer login
logout_url               # Url for customer logout
update_url               # Url for customer profile update
lost_password_url        # Url for customer lost password
reset_password_url       # Url for customer reset/change password
edit_lost_password_url   # does the same as reset_password_url
exists?                  # checks if the customer exists/ is logged in.
logged_in?               # does the same as exists?
orders                   # Array<OrderDrop>
```

## Customer register form

```liquid
{% wm3form customer.register_url %}
<input class="form-control" name="customer[email]" type="email">
<input class="form-control" name="customer[first_name]" type="text">
<input class="form-control" name="customer[last_name]" type="text">
<input class="form-control" name="customer[company]" type="text">
<input class="form-control" name="customer[organisation_number]" type="text">
<input class="form-control" name="customer[phone]" type="text">
<input class="form-control" name="customer[alternative_phone]" type="text">

{% endwm3form %}
```


## Templates

### Lost Password request
Lost password form with email address field `customer[email]`   
Template name: `customer.lost_password`  
Template type: `Webshop`  
Form action: `customer.lost_password_url`       
Form fields:
```
customer[email]          # Required
```

### Reset Password
Email url points here.   
Template name: `customer.reset_password`  
Template type: `Webshop`    
Form action: `customer.reset_password_url`       
Form fields: 
```
customer[password]                  # Required
customer[password_confirmation]     # Required
```

### Login
Template name: `customer.login`  
Template type: `Webshop`    
Form action: `customer.login_url`       
Form fields: 
```
customer[email]            # Required
customer[password]         # Required
```    

### Register
Template name: `customer.register`  
Template type: `Webshop`    
Form action: `customer.register_url`    
Form fields: 
```
customer[email]                   # Required
customer[password]                # Required
customer[password_confirmation]   # Required
```

### Update profile
This one is special, the form does not require to be in a named template, it can be added to any page, allowing further page template customisation.   
Form action: `customer.update_url`    
Form fields: 
```
customer[email]
customer[first_name]
customer[last_name]
customer[current_password]         # Required if changing the password
customer[password]
customer[password_confirmation]
```

