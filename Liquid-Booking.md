# Booking

## ProductsDrop

Accessible from `site.booking_products`

    all                         # list of all booking products
    enabled                     #       … enabled products
    unavailable                 #       … unavailable products
    available                   #       … available products
    soon                        #       … soon products
    visible                     #       … visible products
    trashed                     #       … trashed products
    filter_by_params            # create a new products drop, with only products that match parameters
    stocks[<interval>].<filter> # a list of stock items for products in the drop; <filter> can be any of
                                #   all, enabled, unavailable, available, soon, visible, trashed
                                #   misspellings is equivalent to available

## Interval

Interval is a start and an end time like `2018-10-03..2019-08-05`.

Two dots mean the endpoint is included, three dots means it isn't. `2020-10-01..2020-10-31` = `2020-10-01...2020-11-01`

### Relative values  

    today
    now             # same as today
    current_month
    next_month
    one_month       # for the start it is from today; one_month = next_month 
    two_months      # for the end it is relative to the start; one_month = following_month
    …               # values from one to twentyfour are available as text
    twentyfour_months # all values are available as integers:
    …, -1_month, 0_months, 1_months, 2_months, …
    following_month # only available for end, is end of the month after start date
                    # 2018-10-03..following_month = 2018-10-03..2018-11-30 = 2018-10-03...2018-12-01
    
### Named intervals

Without dots, the string represent the entire interval.

    current_month
    next_month

Since these don't include any dots, they can be used without brackets, `stocks.next_month.available` for instance.


## ProductsDrop.stocks[\<interval>].\<filter>

This returns a list of days.
    
    start_time             # the day in question
    end_time               # the following day
    stock_items            # all stock items for the products of the ProductsDrop 
    available_stock_items  # all stock items with stock for the products of the ProductsDrop

(`end_time` is there for internal reasons; each "day" is actually an interval `[start_time, end_time)`. In the future it may be possible to aggregate stocks over different intervals; weeks perhaps. )


## StockItemDrop

    id
    out_of_stock_message
    quantity
    stock_events
    stock_totals
    locations_from
    locations_to
    product
    available_quantity    # Not always set
    start_time            # Not always set
    end_time              # Not always set
    timed_note            # If time is set, this a note concerning that time.

