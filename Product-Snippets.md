### Show product images

```liquid
{% for image in product.images %}
  <a href="#" class="thumb-image" data-product-id="{{image.product_id}}" data-variant-id="{{image.variant_id}}" data-image="{{image.url}}" data-zoom-image="{{image.url}}">
    <div class="img-wrap">
      <img src="{{ image.small }}">
    </div>
  </a>
{% endfor %}
```

### Product Relations

```liquid
{% for pr in product.product_relations_Foo %}
  {% assign related_product = pr.related_product %}
  {{ pr.description }}
  <div>
    {{ related_product.first_image.medium }}
    ...
  </div>
{% endfor %}
```

### Show variant selection

```liquid
{% if product.has_variants? %}
  {% for option in product.options %}
    {% capture type_token %}option_type_{{option.name}}{% endcapture %}
    {% assign variant_value = variant[type_token] %}
    <h3>{{ option.name }}:</h3>
      <select class="option-value">
        <option value="">Välj {{ option.name }}</option>
        {% for value in option.values %}
          <option value="{{ value.id }}" {% if variant_value.id == value.id %}selected="selected"{% endif %} >{{ value.value }}</option>
        {% endfor %}
      </select>
  {% endfor %}
  <br>
{% endif %}
```

### Buy product form

```liquid
{% productform variant.id %}
  <div class="product-buy" data-product-wm3-id="{{ product.wm3_id }}">
    <div class="amount">
      <h3>Qty:</h3>
      <input class="order_item_quantity" name="order_item[quantity]" type="text" value="1">
    </div>
    <button type="submit">Buy</button>
  </div>
{% endproductform %}
```

### Product pagination

```liquid
<ul class="products-wrapper clearfix">
  {% for product in products.filter.limit=10.paginate %} 
    ....
  {% endfor %}
</ul>

{% unless total_pagination_pages == 1 %}
  <div class="row">
    <div class="col">
      <div class="pagination">
        {% assign previous_paginate_url = 'previous' | paginate_url %}
        {% assign next_paginate_url = 'next' | paginate_url %}
         {% if previous_paginate_url %}
        <span class="make-child btn-grey btn-prev">
          <a href="{{ previous_paginate_url }}" data-alt="#products-wrapper"> ‹ </a>
        </span>
        {% endif %} 
        {% if products.page > 4 %}
          <span class="make-child btn-grey">
            <a href="{{ 1 | paginate_url }}" data-alt="#products-wrapper">{{ 1 }}</a>
          </span>
          {% if products.page != 5 %}
            <span style="padding: 0 4px;">...</span>
          {% endif %}
        {% endif %}
        {% assign lower_limit = products.page | minus: 3 %}
        {% assign upper_limit = products.page | plus: 3 %}
        {% for i in (lower_limit..upper_limit) %}
          {% if i < 1 %}{% continue %}{% endif %}
          <span class="make-child btn-grey {% if products.page == i %} active{% endif %}">
            <a href="{{ i | paginate_url }}" data-alt="#products-wrapper">{{ i }}</a>
          </span>
          {% if i >= total_pagination_pages %}{% break %}{% endif %}
        {% endfor %}
        {% if upper_limit < total_pagination_pages %}
          {% assign aux = total_pagination_pages | minus: 1 %}
          {% if aux > upper_limit %}
            <span style="padding: 0 4px;">...</span>
          {% endif %}
          <span class="make-child btn-grey">
            <a href="{{ total_pagination_pages | paginate_url }}" data-alt="#products-wrapper">{{ total_pagination_pages }}</a>
          </span>
        {% endif %}
        {% if next_paginate_url %}
        <span class="make-child btn-grey btn-next">
          <a href="{{ next_paginate_url }}" data-alt="#products-wrapper"> › </a>
        </span>
        {% endif %} 
      </div>
    </div>
  </div>
{% endunless %}
```