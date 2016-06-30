# Webshop - Dynamic Fields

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
```
