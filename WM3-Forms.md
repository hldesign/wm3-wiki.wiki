### Form sent notice

After a form being submitted, a notification is generated and prepended to the contents of the form.

There are two types of notifications, notice and alert, depending on the request being successful or not.

The following code is a skeleton of what will be prepended to the contents of a form, upon its submission.

```
<div class="wm3-form-notification">
  <div class="_notificationClass_">
    <div class="wm3-form-message">_message_</div>
  </div>
</div>
```
* _notificationClass_ - depends on the notification type.
  * Value: 'wm3notice' or 'wm3alert' 
* _message_ - Message shown to the user. Has a default value but can be configured in translations.
  * Default Value: 'Form was sent successfully' or 'Something went wrong, try again'
  * Translation keys: 'forms.form_sent' and 'forms.not_form_sent'

Note: To add a translation, go to 'Settings' / 'Translations' / 'Keys Tab' and add your key there. In the 'Translations Tab' you can set the message.

### Notification Event

Once the notification is appended to the form, an event 'wm3NotificationsReady' is fired from the document. The following code is an example in coffeescript on how to capture it.
```
 if document.addEventListener
  document.addEventListener 'wm3NotificationsReady', (e)->
    // do something here
else
  // IE8 does not have addEventListner but attachEvent instead
  document.attachEvent 'wm3NotificationsReady', (e)->
    // do something here
```

### Submitted data - Liquid
Upon a successful submission of a form, the browser gets redirected back to the page. Through liquid, the following information can be retrieved from the form.

**Standard data**     
```liquid
flash.form          # The form url/action
flash.notice        # Form notice messages.
flash.alert         # Form error messages.
```

**User submitted data**  
 
User submitted data is not available by default. To access the data, a special input field must be sent with the form.  

Input field name: `wm3_form_data`   
Input field value: `flash` or `params`.

If it is set to `flash` the form params that were submitted can be accessed in liquid with `flash.form_data`. To access the value of a field with name of `E-mail` the following can be used `flash.form_data['E-mail']`.

If it is set to `params` the form paras that were submitted can be accessed in liquid with `request.params`. To access the value of a field with name of `E-mail` the following can be used `request.params['E-mail']`.

IMPORTANT!: Flash should NOT BE used if the user can submit a lot of data. Make sure to test it before using. Using params will show all user submitted data in the url, so be careful with sensitive data, for example password fields.

NOTE: `flash` data is only available after the redirect. If the page is reloaded, this data will be lost. If you wish to have the data persist upon reload, use `params` instead.

### Special Fields
A form can have the following special fields with the following names:
```
subject      # If is present, email subject will be `default_form_subject - subject`
wm3_from     # If is present and has a valid email syntax, the email "reply to" header will equal the value
wm3_to       # If is present and has a valid email syntax, a copy of the email will be sent to its value.
```

### Form Templates
The template select field in form create/edit will only show up if a mailer template exists.
See [Mailer Templates](MailerTemplates)