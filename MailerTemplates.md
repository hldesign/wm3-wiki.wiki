# Mailer Templates

### Newsletters Subscription Activation
Template name: `subscriber_activation`  
Template type: `Mailer (System)`

Liquid methods:
```liquid
site             # Site liquid drop
locale
subscriber       # Subscriber liquid drop
```

### WM3 Forms
Template name: whatever you want  
Template type: `Mailer (System)`

Liquid methods:
```liquid
site            # Site liquid drop
locale          # Form locale
subject         # Email subject
form_data       # Form data
to_email        # Array with receiver email(s)
original?       # Returns true when sending to form email, false when sending to wm3_to.
```
Example:
```
<!DOCTYPE html>
<html lang="{{ locale }}">
  <head>
    <meta charset="utf-8">
  </head>
  <body>
    <h2>{{ subject }}</h2>
    {% for field in form_data %}
      <p>{{ field[0] }}: {{ field[1] | join: ', ' }}</p>
    {% endfor %}
  </body>
</html>
```

### Password reset
Template name: `password_reset`  
Template type: `Mailer (System)`

Liquid methods:
```liquid
site                 # Site liquid drop
customer             # Customer liquid drop
lost_password_url    # String - url for lost password, contains lost password token
```

### Auto registered customer
Template name: `auto_register`  
Template type: `Mailer (System)`

Liquid methods:
```liquid
site                 # Site liquid drop
customer             # Customer liquid drop
lost_password_url    # String - url for lost password, contains lost password token
```

### Welcome
Template name: `welcome`  
Template type: `Mailer (System)`

Liquid methods:
```liquid
site                 # Site liquid drop
customer             # Customer liquid drop
welcome_url          # String - url for welcome url, contains verification token
```

### Invitation
Template name: `invitation`  
Template type: `Mailer (System)`

Liquid methods:
```liquid
site                 # Site liquid drop
customer             # Customer liquid drop
invitation_url       # String - url for invitation template. Contains verification token
```

### Pending approval
Template name: `pending_approval`  
Template type: `Mailer (System)`

Liquid methods:
```liquid
site                 # Site liquid drop
customer             # Customer liquid drop
```


### Order confirmation
Template name: `order_confirmation`  
Template type: `Mailer (System)`

Liquid methods:
```liquid
site          # Site liquid drop
customer      # Customer liquid drop. Can be nil if guest customer.
order         # Order liquid drop
```


### Order notification
Requirement: In the webshop configuration page `Send New Order Notification` needs to be checked and  `Notification email` needs to be present.

Template name: `order_notification`  
Template type: `Mailer (System)`

Liquid methods:
```liquid
site          # Site liquid drop
customer      # Customer liquid drop. Can be nil if guest customer.
order         # Order liquid drop
```

### Customer notification
Requirement: In the webshop configuration page `Send new customer notification` needs to be checked and  `Notification email` needs to be present.

Template name: `new_customer`, append ".html" or ".text" to make the different versions of mail.
Template type: `Mailer (System)`

Liquid methods:
```liquid
site             # Site liquid drop
locale           # locale
store            # Store Drop
customer_account # Customer account liquid drop
```

### Shipment notification
Template name: `shipment_notification`  
Template type: `Mailer (System)`

Liquid methods:
```liquid
site          # Site liquid drop
customer      # Customer liquid drop. Can be nil if guest customer.
order         # Order liquid drop
shipment      # Shipment liquid drop
```

### Recommend variant
Template name: `recommend_variant`  
Template type: `Mailer (System)`

Liquid methods:
```liquid
site          # Site liquid drop
locale        #
store         # Store Drop
product       # Product drop
variant       # Variant Drop (contains master if no variant was specified in the request)
sender        # Hash containing params[:sender]
email         # Recipient email
```
