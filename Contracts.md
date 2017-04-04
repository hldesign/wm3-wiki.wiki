# Webshop - Contracts

### Liquid
```liquid
id
name
presentation
description
start_at
end_at
exists?
```

Contract selector example:
```liquid
{% for contract in customer.ongoing_contracts %}
  <a href="{{ current_path }}?contract={{ contract.id }}" {% if contract.id == customer.current_contract.id %}class="active"{% endif %}>{{ contract.name }}</a>
{% endfor %}
```