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
update_url               # Url for customer profile update
lost_password_url        # Url for customer lost password
reset_password_url       # Url for customer reset/change password
edit_lost_password_url   # does the same as reset_password_url
exists?                  # checks if the customer exists/ is logged in.
logged_in?               # does the same as exists?
```

## Templates

### Lost Password request
Lost password form with email address field `customer[email]`   
Template name: `customer.lost_password`  
Template type: `Webshop`  
Form action: `customer.lost_password_url`       
Form fields:
```
customer[email]
```

### Reset Password
Email url points here.   
Template name: `customer.reset_password`  
Template type: `Webshop`    
Form action: `customer.reset_password_url`       
Form fields: 
```
customer[password]
customer[password_confirmation]
```

### Login
Template name: `customer.login`  
Template type: `Webshop`    
Form action: `customer.login_url`       
Form fields: 
```
customer[email]
customer[password]
```    

### Register
Template name: `customer.register`  
Template type: `Webshop`    
Form action: `customer.register_url`    
Form fields: 
```
customer[email]
customer[password]
customer[password_confirmation]
```

### 