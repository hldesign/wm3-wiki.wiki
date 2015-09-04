# Webshop - Properties

## Liquid

### PropertiesDrop
```liquid
all               # Array with PropertyDrop(s).
property_name     # PropertyDrop
```

### PropertyDrop

```liquid
id                   
name
presentation           
property_type
measurement_unit
measurement?
numeric?
values             # Array<PropertyValueDrop>
```

### PropertyValueDrop

```liquid
id
name
value
presentation
number
numeric?
```

### ProductPropertyDrop

```liquid
id                   
name
presentation           
property_type
measurement_unit
measurement?
numeric?
values             # Array<ProductPropertyValueDrop>. Variant values if variant, otherwise all product values.
default_values     # Array<ProductPropertyValueDrop>. Variant values are not included.
variant_values     # Array<ProductPropertyValueDrop>. Current variant values.
```

### ProductPropertyValueDrop

```liquid
id
name
value
presentation
number
numeric?
product_id
variant_id
property_id
property_value_id
position
```
