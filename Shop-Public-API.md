
## Search variants

### `GET /api/v1/shop/variants/search?search=`  

Search among variants for search term. It has pagination where page and per_page can 

Query params | Type   | Required?
------------ | ------ | ---------
search       | string | required
page         | number |
per_page     | number |

#### Success response
- `200 OK` `{"variants":[{"id":32,"product_id":11,"sku":"Mediocre Concrete Keyboard", ...}]}`

#### Error responses
- `400 Bad Request` When search query param is blank