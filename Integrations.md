## Integrations

### Arbetsförmedlingen

Requests available job ads from arbetsförmedlingens public api.
Technical details: https://docplayer.se/15996134-Tjanstegranssnitt-api-platsannons.html

**Available keys**

"annonsid", "annonsrubrik", "yrkesbenamning", "yrkesbenamningId", "arbetsplatsnamn", "kommunnamn", "kommunkod", "publiceraddatum", "sista_ansokningsdag", "annonsurl", "relevans", "antalplatser", "antalPlatserVisa", "varaktighetId", "lanid", "lan", "anstallningstyp"

**Example**
```
{% for result in integrations.arbetsformedlingen.result %}
  {{ result.annonsrubrik }}
  {{ result.arbetsplatsnamn }}
{% endfor %}
```
Notes:
**integrations.arbetsformedlingen.result** fetch the first result.