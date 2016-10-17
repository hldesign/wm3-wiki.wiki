### ProductFileDrop

```liquid
id                 # ProductFile WM3 identifier
product_id         # Product WM3 identifier
variant_id         # Variant WM3 identifier (if variant file)
variant_ids        # Variant WM3 identifier (if used together with product.files_distinct or product.images_distinct)
options            # Hash/Object with `{option_type_id => option_value_ids}` (if option value file)
option_type_ids    # Array with option type ids (if option value file)
option_value_ids   # Array with option value ids (if option value file)
presentation       # File presentation in the current locale.
pretty_name        # Media File name
url                # Media File url (original)
original           # Media File url
small              # Media File small image url
medium             # Media File medium image url
tags               # Array with tag drops
file_type          # Returns the file type. Values: 'image', 'video' or 'other'
image?             # Is it an image?
video?             # Is it a video?
other?             # Is it something else other than an image or a video?
```

See [ProductImages Snippets](ProductImages-Snippets)

