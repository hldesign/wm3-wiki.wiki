# Translations

### Field validation errors - Alert
```liquid
missing_field        # %{field} måste fyllas i.
invalid              # %{field} innehåller ogiltiga uppgifter, försök igen.
already_exists       # %{field} existerar redan.
confirmation_error   # %{field} matchar ej, försök igen.
record_invalid       # Unable to save your changes.
value_too_short      # field is too short
not_a_number         
less_than
```


### Webshop Mailer Subjects
See [Mailer Templates](MailerTemplates)  
```liquid
password_reset                  # Subject for Password reset email.
welcome
invitation
pending_approval
order_confirmation
order_notification
shipment_notification
recommend_variant
```


### Customer/User:
See [Customer Notifications](Customers#notifications-and-error-messages)
```liquid
customer_registered             # notice: customer was registered
customer_registration_complete  # notice: customer accepted the invitation and completed the registration
profile_saved                   # notice: profile was updated successfully 
instructions_sent               # notice: instruction for password reset have been sent to customer email.
password_updated                # notice: password updated.

customer_blocked                # alert: customer account is blocked.
not_approved                    # alert: customer has not been approved.
not_verified                    # alert: customer has not clicked in the link provided by the verification email.
unknown_email                   # alert: email address does not match any customer.
invalid_email                   # alert: email address is invalid.
password_reset_expired          # alert: customer tries to reset password with token older than 24h.
require_login                   # alert: requires customer to be logged in to access this page.
invalid_login                   # alert: invalid login credentials
confirmation_error              # alert: password confirmation failed/ they don't match.
invalid_password_token          # alert: customer tries to reset password with invalid token.
invalid_verification_token      # alert: attempt to verify with invalid/expired token.
invalid_invitation_token        # alert: attempt to accept invitation with invalid/expired token.
```


### Order/Order items:

See [Order Notifications](Orders#webshop---order-notifications)

### Stock Items

```liquid
in_stock
out_of_stock
backorder
delivery_time_in_stock
delivery_time_out_of_stock
```