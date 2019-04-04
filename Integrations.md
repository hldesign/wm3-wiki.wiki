### Arbetsförmedlingen

**Description**

Requests available job ads from arbetsförmedlingens public api.
Technical details: https://docplayer.se/15996134-Tjanstegranssnitt-api-platsannons.html

Each site has one stored result, which contains all current job ads for site. 

**Available keys**

"annonsid", "annonsrubrik", "yrkesbenamning", "yrkesbenamningId", "arbetsplatsnamn", "kommunnamn", "kommunkod", "publiceraddatum", "sista_ansokningsdag", "annonsurl", "relevans", "antalplatser", "antalPlatserVisa", "varaktighetId", "lanid", "lan", "anstallningstyp"

**Example**
```
{% for ad in integrations.arbetsformedlingen.result %}
  {{ ad.annonsrubrik }}
  {{ ad.arbetsplatsnamn }}
{% endfor %}
```