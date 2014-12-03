# Webshop - Customers

## Liquid
```liquid
full_name
first_name
last_name
email
register_url             # Url for customer registration
login_url                # Url for customer login
logout_url               # Url for customer logout
lost_password_url        # Url for customer lost password
reset_password_url       # Url for customer reset/change password
edit_lost_password_url   # does the same as reset_password_url
present?                 # checks if the customer exists/ is logged in.
exists?                  # does the same as present?
logged_in?               # does the same as present?
```

## Templates

### Lost Password request
Lost password form with email address field `customer[email]`   
Template name: `customer.lost_password`  
Template type: `Webshop`

### Password reset
Email url points here.   
Input fields `customer[password]`and `customer[password_confirmation]` are required.  
Template name: `customer.password_reset`  
Template type: `Webshop`

### Customer login
Template name: `customer.login`  
Template type: `Webshop`

### Customer register
Template name: `customer.register`  
Template type: `Webshop`