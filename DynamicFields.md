# Webshop - Dynamic Fields

[Order](Orders#order)        
[Order Items](OrderItems#order-item)         
[Customers](Customers#liquid)      
 
## DynamicFieldsDrop

### Liquid
```liquid
all             # Array<DynamicFieldValueDrop>
field_name      # DynamicFieldValueDrop for the field name
```

## DynamicFieldValueDrop

### Liquid
```liquid
name
presentation             # Localized presentation
field_type               # Available types: text, textarea, number, measurement, file
measurement_unit         # Only used in measurement type
position
customer_field           # customer field?  (can be used to check if this field name is shared between other models)
order_field              # order field?
order_item_field         # order item field?
file?                    # field_type == 'file' ?
measurement?             # field_type == 'measurement' ?
dynamic_field_id         # WM3 dynamic field identifier
dynamic_field_value_id   # WM3 dynamic field value identifier
value
has_file?
download_url             # The url will redirect for a temporary download url.
boolean
timestamp
```

## Liquid example for customer

```liquid
<h1>Dynamic Fields</h1>
<div class="row">
  <div class="form-group">
    {% for field in customer.dynamic_fields.all %}
    <div class="col-md-4">
      <label for="customer_dynamic_fields_{{field.id}}">{{ field.presentation }}</label>
      {% if field.file? %}
        <input class="form-control" id="customer_dynamic_fields_{{field.id}}" name="customer[dynamic_fields][{{field.name}}][file]" type="file">
      {% else %}
        <input class="form-control" id="customer_dynamic_fields_{{field.id}}" name="customer[dynamic_fields][{{field.name}}][value]" type="text" value="{{field.value}}">
      {% endif %}
    </div>
    {% endfor %}
  </div>
</div>  
```
Note: Don't forget to add `enctype="multipart/form-data"` to the form if any file fields exist.

To delete a file, send the following param with the value of 'true':    
`customer[dynamic_fields][{{field.name}}][delete]`
