### ProductImageDrop

```liquid
id                 # ProductImage WM3 identifier
product_id         # Product WM3 identifier
variant_id         # Variant WM3 identifier (if variant image)
variant_ids        # Variant WM3 identifier (if used together with product.images_distinct)
options            # Hash/Object with `{option_type_id => option_value_ids}` (if option value image)
option_type_ids    # Array with option type ids (if option value image)
option_value_ids   # Array with option value ids (if option value image)
presentation       # Image presentation in the current locale.
pretty_name        # Media File name
url                # Media File url (original)
original           # Media File url
small              # Media File small image url
medium             # Media File medium image url
```

Example of how to extract option_type_id => option_value_ids from options and use as data-attributes
```liquid
<div>
  {% for option in image.options %}data-option-type-id-{{option[0]}}="{{option[1] | join: ',' }}" {% endfor %}
</div>
```

output

```html
<div data-option-type-id-231="2241" data-option-type-id-234="2243" data-option-type-id-235="5829" data-option-type-id-236="5832" data-option-type-id-254="5887"></div>
```