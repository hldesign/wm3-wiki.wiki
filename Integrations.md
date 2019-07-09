### Arbetsförmedlingen

**Description**

Requests available job ads from arbetsförmedlingens public api.
Technical details: https://docplayer.se/15996134-Tjanstegranssnitt-api-platsannons.html

Each site has one stored result, which contains all current job ads for site.

The ads search for the name of the school which should work well for most schools. However sometimes the need to tweak the search might arise, for instance "ör skola" will also find "förskola".

The search can be tweaked by setting the property `arbetsformedlingen_keyword` to a better search term, for Ör skola the term is set to '"ör skola"', with the quotation marks.

**Available keys**

"annonsid", "annonsrubrik", "yrkesbenamning", "yrkesbenamningId", "arbetsplatsnamn", "kommunnamn", "kommunkod", "publiceraddatum", "sista_ansokningsdag", "annonsurl", "relevans", "antalplatser", "antalPlatserVisa", "varaktighetId", "lanid", "lan", "anstallningstyp"

**Example**
```
{% for ad in integrations.arbetsformedlingen.result %}
  {{ ad.annonsrubrik }}
  {{ ad.arbetsplatsnamn }}
{% endfor %}
```