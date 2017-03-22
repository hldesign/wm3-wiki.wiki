WM3 helper methods
```
@Shop =
  number_to_currency: (value, precision = 2) ->
    ShopUtils.number_to_currency(value, precision)

  getShippingMethods: (successCallback, errorCallback) ->
    $.ajax
      type: 'GET'
      url: '/w/cart/shipping_methods'
      dataType: 'json'
      success: successCallback
      error: errorCallback

  getOrder: (successCallback, errorCallback) ->
    $.ajax
      type: 'GET'
      url: '/w/cart'
      dataType: 'json'
      success: successCallback
      error: errorCallback

  orderUpdate: (data, successCallback, errorCallback) ->
    data['_method'] = 'patch'
    $.ajax
      type: 'POST'
      url: '/w/cart'
      data: data
      dataType: 'json'
      success: successCallback
      error: errorCallback

  updateCampaignCode: (campaign_code, successCallback, errorCallback) ->
    Shop.orderUpdate
      campaign_code: campaign_code
      successCallback
      errorCallback

  updateShippingMethod: (shipping_method_id, successCallback, errorCallback) ->
    Shop.orderUpdate
      shipping_method_id: shipping_method_id
      successCallback
      errorCallback

  addOrderItem: (variant_id, quantity, successCallback, errorCallback) ->
    $.ajax
      type: 'POST'
      url: '/w/cart'
      data:
        order_item:
          variant_id: variant_id
          quantity: quantity
      dataType: 'json'
      success: successCallback
      error: errorCallback

  addOrderItems: (order_items, successCallback, errorCallback) ->
    $.ajax
      type: 'POST'
      url: '/w/cart'
      data:
        order_items: order_items
      dataType: 'json'
      success: successCallback
      error: errorCallback

  updateOrderItem: (variant_id, quantity, successCallback, errorCallback) ->
    Shop.orderUpdate
      order_item:
        variant_id: variant_id
        quantity: quantity
      successCallback
      errorCallback

```