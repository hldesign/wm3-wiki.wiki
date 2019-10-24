# Webshop - Store

## Liquid

```liquid
country                 # CountryDrop. Current country. See below.
countries               # Array<CountryDrop>. Store countries. See below.
currency                # CurrencyDrop. Current currency. See below.
currencies              # Array<CurrencyDrop>. Store currencies. See below.
customers               # Array<CustomersDrop>. Store customers.
price_list              # PriceListDrop. Current price list.
default_price_list      # PriceListDrop. Store default price list.
recommended_price_list  # PriceListDrop. Store recommended price list.
payment_method          # PaymentMethodDrop. Store payment method
sales                   # Array<CampaignDrop>. Ongoing sales campaigns for customer/guest.
sales?                  # Boolean. Any sales?
campaigns_url           # Path to the campaigns page.
```

## CurrencyDrop

```liquid
id                  # WM3 currency identifier
symbol
name
image_url
url                 # Helper method for currency changer url
```

## CountryDrop

```liquid
id                  # WM3-Shop country identifier
iso_name            # The ISO designation of a country 
```