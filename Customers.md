# Webshop - Customers

For handling a list of customers, see the "Store" section.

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
invitation_url           # Url for customer invitation.
welcome_url              # Url for customer welcome.
show_taxes_url           # Url for updating show_taxes cookie. Use 'show' param with true/false or 1/0.
exists?                  # checks if the customer exists/ is logged in.
logged_in?               # does the same as exists?
orders                   # Array<OrderDrop>
dynamic_fields           # DynamicFieldsDrop
current_contract         # Active contract.
ongoing_contracts        # Array<ContractDrop> with ongoing contracts
all_contracts            # Array<ContractDrop> with all contracts
primary_account?         # Returns true or false
customer_accounts        # Returns all accounts for customer
customer_group           # Returns groups for customer.
```
See [Dynamic Fields](DynamicFields)  


## Customer register and update form

Note: For update, replace `customer.register_url` with `customer.update_url`

```liquid
{% wm3form customer.register_url %}
<input name="customer[email]" type="email">
<input name="customer[first_name]" type="text">
<input name="customer[last_name]" type="text">
<input name="customer[company]" type="text">
<input name="customer[organisation_number]" type="text">
<input name="customer[phone]" type="text">
<input name="customer[alternative_phone]" type="text">
<input name="customer[password]" type="password" required="required">
<input name="customer[password_confirmation]" type="password" required="required">

<h3>Bill address</h3>
<input name="customer[bill_address_attributes][first_name]" type="text">
<input name="customer[bill_address_attributes][last_name]" type="text">
<input name="customer[bill_address_attributes][company]" type="text">
<input name="customer[bill_address_attributes][address1]" type="text">
<input name="customer[bill_address_attributes][address2]" type="text">
<input name="customer[bill_address_attributes][city]" type="text">
<input name="customer[bill_address_attributes][zipcode]" type="text">
<input name="customer[bill_address_attributes][state_name]" type="text">
<input name="customer[bill_address_attributes][phone]" type="tel">
<input name="customer[bill_address_attributes][ssnr]" type="tel">
<input name="customer[bill_address_attributes][organisation_number]" type="tel">
<select name="customer[bill_address_attributes][country_id]" required="required">
  {% for country in store.countries %}
    <option value="{{ country.id }}">{{ country.name }}</option>
  {% endfor %}
</select>

{% endwm3form %}
```

For shipping address, replicate the bill address form and replace `bill_address_attributes` with `ship_address_attributes`.
If `<input name="customer[use_bill_address]" type="text" value="1">` is submitted with either value `1` or `true`, bill address will be used as ship address and any submitted `ship_address_attributes` will be ignored.


### Customer modules
There are internal modules for customers to be found under **Webshop -> Configuration -> Partner**.
These modules concerns a wide variety of special features related to the **customers**, **products** and even the **Community-module**


### Notifications and error messages
These are available in register and profile page

```liquid
{% if customer.notifications.exists? %}
  {% for alert in customer.notifications.by_type.alert  %}
    <div class="alert default-message">{{ alert.message }}</div>
  {% endfor %}
{% endif %}

# OR 

{% if customer.notifications.exists? %}
  {% for alert_message in customer.notifications.alert_messages  %}
    <div class="alert default-message">{{ alert_message }}</div>
  {% endfor %}

  # OR

  <div class="alert default-message">{{ customer.notifications.alert_messages | join: '</div><div class="alert default-message">' }}</div>
{% endif %}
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

### Invitation
Template name: `customer.invitation`  
Template type: `Webshop`    
Form action: `customer.invitation_url`       
Form fields: see [Register](Customers#register)    

### Login
Template name: `customer.login`  
Template type: `Webshop`    
Form action: `customer.login_url`       
Form fields: 
```
customer[email]            # Required
customer[password]         # Required
```    

To redirect user when login use: 

```liquid
<input type="hidden" name="redirect_to" value="/page-url" />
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
customer[first_name]
customer[last_name]
customer[company]
customer[organisation_number]
customer[phone]
customer[alternative_phone]
customer[show_taxes]

customer[bill_address_attributes][first_name]
customer[bill_address_attributes][last_name]
customer[bill_address_attributes][company]
customer[bill_address_attributes][address1]
customer[bill_address_attributes][address2]
customer[bill_address_attributes][city]
customer[bill_address_attributes][zipcode]
customer[bill_address_attributes][state_name]
customer[bill_address_attributes][phone]
customer[bill_address_attributes][ssnr]
customer[bill_address_attributes][organisation_number]
customer[bill_address_attributes][country_id]

customer[ship_address_attributes][first_name]
customer[ship_address_attributes][last_name]
customer[ship_address_attributes][company]
customer[ship_address_attributes][address1]
customer[ship_address_attributes][address2]
customer[ship_address_attributes][city]
customer[ship_address_attributes][zipcode]
customer[ship_address_attributes][state_name]
customer[ship_address_attributes][phone]
customer[ship_address_attributes][ssnr]
customer[ship_address_attributes][organisation_number]
customer[ship_address_attributes][country_id]

customer[use_bill_address]
```

### profile
Template name: `customer.profile`   
Template type: `Webshop`     
Form action: `customer.update_url`    
Form fields: 
```
customer[email]
customer[first_name]
customer[last_name]
customer[first_name]
customer[last_name]
customer[company]
customer[organisation_number]
customer[phone]
customer[alternative_phone]
customer[show_taxes]

customer[bill_address_attributes][first_name]
customer[bill_address_attributes][last_name]
customer[bill_address_attributes][company]
customer[bill_address_attributes][address1]
customer[bill_address_attributes][address2]
customer[bill_address_attributes][city]
customer[bill_address_attributes][zipcode]
customer[bill_address_attributes][state_name]
customer[bill_address_attributes][phone]
customer[bill_address_attributes][ssnr]
customer[bill_address_attributes][organisation_number]
customer[bill_address_attributes][country_id]

customer[ship_address_attributes][first_name]
customer[ship_address_attributes][last_name]
customer[ship_address_attributes][company]
customer[ship_address_attributes][address1]
customer[ship_address_attributes][address2]
customer[ship_address_attributes][city]
customer[ship_address_attributes][zipcode]
customer[ship_address_attributes][state_name]
customer[ship_address_attributes][phone]
customer[ship_address_attributes][ssnr]
customer[ship_address_attributes][organisation_number]
customer[ship_address_attributes][country_id]

customer[use_bill_address]

customer[current_password]         # Required if changing the password
customer[password]
customer[password_confirmation]
```

### Changing customer tax visibility

```liquid
{% wm3form customer.show_taxes_url %}
  <input name="show" type="hidden" value="true">
  <button type="submit">Private</button>
{% endwm3form %}
```