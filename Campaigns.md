# Webshop - Campaigns

## Campaign pages

### All
url: `/catalog/campaigns`
template: `campaigns.ws`

**Template methods**

```liquid
store.sales         # Array<CampaignDrop>. Ongoing sales campaigns for customer/guest.
store.sales?        # Boolean. Any sales?
```

### Single
url: `/catalog/campaigns/:campaign_url`
default_template: `campaigns.single.ws`

For a campaign to be visible in this page, it needs to be the following requirements:
```
Is a sale campaign (no code).
Is an ongoing campaign (start date lesser than now and either no end date or end date greater that now.)
Is accessible to the customer (check campaign groups).
Has an url and the url matches the request.
Is visible in the site.
```

**Template methods**

```liquid
campaign      # CampaignDrop for current campaign
seo           # SeoDrop for current campaign
```


## Liquid Drops

CampaignDrop (single)
```liquid
id                              # Database unique Identifier for the campaign
name
description
start_at                        # Start date
end_at                          # End date
code                            # The campaign code, if it has one
include_guests                  # True or false.
exists?                         # True or false.
url                             # Path to the campaign's page
default_url                     # Url set in campaign's admin form.
products                        # ProductsDrop. Campaign´s products
groups_with_products_in_common  # See Groups with products in common
image                           # Returns a MediaFileDrop object if the campaign has an image. Null otherwise.
media_file                      # Alias for 'image'
image?                          # Returns true if the campaign has an image. False otherwise.
has_image?                      # Alias for 'image?'
visible                         # Returns boolean
visible?                        # Returns boolean
```

[Groups with products in common](https://github.com/hldesign/wm3/wiki/Groups#groups-with-products-in-common)