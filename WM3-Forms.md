## Form sent notice

After a form being submitted, a notification is generated and prepended to the contents of the form.

There are two types of notifications, notice or alert, depending on the request being successful or not.

The following code is a skeleton of what will be prepended to the contents of a form, upon its submission.

```
<div class="wm3-form-notification">
  <div class="_notification_class_">
    <div class="wm3-form-message">_message_</div>
  </div>
</div>
```
_notification_class_ - Value: 'wm3notice' or 'wm3alert' depending on the type
_message_ - Value: 





