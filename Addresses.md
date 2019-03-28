# Webshop - Addresses

## Liquid
```liquid
id                  # Address id in the webshop
first_name
last_name
full_name
address1            # Required field
address2
city                # Required field
zipcode
phone
alternative_phone
state_name
company
care_of
email
country_iso_name
title
country_id           # Required field, country id in the webshop
country              # Country name
exists?
```

## Update address
```liquid
  {% cartform %}
    <input name="order[bill_address_attributes][address1]" type="text" value="{{ cart.bill_address.address1 }}">
    <input name="order[bill_address_attributes][city]" type="text" value="{{ cart.bill_address.city }}">
    <input name="order[bill_address_attributes][country_id]" type="number" value="{{ store.country.id }}">
    <button type="submit">{{ 'Update' | t }}</button>
  {% endcartform %}
```
