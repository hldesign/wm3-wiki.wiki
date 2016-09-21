Example of how to extract option_type_id => option_value_ids from options and use as data-attributes
```liquid
<div {% for option in image.options %}data-option-type-id-{{option[0]}}="{{option[1] | join: ',' }}" {% endfor %}></div>
```

output

```html
<div data-option-type-id-231="2241" data-option-type-id-234="2243" data-option-type-id-235="5829" data-option-type-id-236="5832" data-option-type-id-254="5887"></div>
```