# Cookies

[Lägga till en tredjeparts-cookie](Lägga till en tredjeparts-cookie)

## Syfte och utveckling

Syftet med cookie-modulen är att presentera och hantera godkännande av cookies gentemot besökare till WM3s webbplatser.
Utvecklar-versionen för cookie modulen hittas [här](https://sitebuilder-moduler.wm3.se/admin/templates).

## Struktur

Komponenterna som ingår i cookie-modulen är följande:

template                 | typ            | beskrivning 
-------------------------|----------------|-----------------------------------------------
cookie_banner            | Include        | Mallstruktur för cookie-modulen  
cookie-banner            | Stylesheet     | Stillsättningen för cookie-modulen  
cookies-eu-banner        | Javascript     | Script för hantering av valda cookies      
on-cookie-response       | Javascript     | Script för presentation vid val av cookies 

Där finns i skrivande stund tre varianter av cookies för WM3
* WM3-cookies (prefix \_wm_\)
* HL Design-cookies (prefix \_hld_\)
* Tredjeparts-cookies

Dessa är i sin tur uppdelade kategorierna "Nödvändiga" och "Valbara". WM3- och HL Design-cookies räknas som nödvändiga, medan övriga tredjeparts-cookies räknas som valbara. WM3-cookies är cookies som byggts in i, av och för WM3. HL Design-cookies är cookies som skapas genom mallmodulen. 


## Användning

För att kunna börja använda cookie-modulen lägger du till filerna som omnämns i tabellen under rubriken "Struktur" i ditt projekt. Dessa filer hittar du [här](https://sitebuilder-moduler.wm3.se/admin/templates). Lägg sedan till en include av filen cookie_banner.inc i slutet av footer.inc, precis innan html stängnings-taggen.
```
    </body>
    ...    

    {% include 'cookie_banner' %}

</html>       
```

### Lägga till en egen cookie i WM3 eller Mallmodulen

Cookies som sätts i WM3 ska namnges med prefixet "\_wm_\" och klassas som nödvändiga. Cookies som sätts genom mallmodulen *och* uppfyller samtliga av punkterna nedan ska namnges med prefixet "\_hld_\". Dessa kommer inte att dyka upp i cookie-modulen utan räknas som nödvändiga cookies. Ha i åtanke att detta innebär att dessa cookies:

* Enbart får användas inom samma webbplats.
* Inte får lagra person- eller användaruppgifter hos registrerade användare som delas med tredje part.
* Inte får lagra person- eller användaruppgifter hos oregistrerade användare som delas med någon part inklusive företaget bakom hemsidan.

Läs mer om hur du lägger till en cookie som ska dela sådan information under "Lägga till en tredjeparts-cookie".

Exempel
```
<script>
if(saveSomethingForLater) {
  localStorage.setItem('_hld_somethings_cookie_name', 'cookie_value');
}
</script>
```


### Lägga till en tredjeparts-cookie

Dom flesta tredjeparts-cookies består av en snippet som man ska implementera i headern eller footern av sidan. För att cookie-modulen ska kunna känna av en snippet ska den läggas i en anpassad tag, `<cookie-wrapper>`. Taggen ska innehålla attributet `for` där värdet ska motsvara namnet på tredjeparten eller tjänsten för cookien. Värdet som anges i `for`-attributet kommer både vara namnet som kommer representera cookien i cookie-modulen och sökvägen som kommer änvandas för att hämta information om cookien (mer om detta under "Lägga till en beskrivning").
Snippeten ska även vara bortkommenterad i HTML (`<!--`, `-->`) d.v.s **inte genom Liquids inbyggda bortkommentering** (`{% comment %}`, `{% endcomment %}`).

Exempel 1:
```
  <cookie-wrapper for='facebook'>
    <!--

    <script>
    console.log('Facebook pixel added');
    !function(f,b,e,v,n,t,s){if(f.fbq)return;n=f.fbq=function(){n.callMethod?
    n.callMethod.apply(n,arguments):n.queue.push(arguments)};if(!f._fbq)f._fbq=n;
    n.push=n;n.loaded=!0;n.version='2.0';n.queue=[];t=b.createElement(e);t.async=!0;
    t.src=v;s=b.getElementsByTagName(e)[0];s.parentNode.insertBefore(t,s)}(window,
    document,'script','https://connect.facebook.net/en_US/fbevents.js');
    fbq('init', '12345'); // Insert your pixel ID here.
    fbq('track', 'PageView');
    </script>
    <noscript><img height="1" width="1" style="display:none"
    src="https://www.facebook.com/tr?id=12345&ev=PageView&noscript=1"
    /></noscript>

    -->
  </cookie-wrapper>
```
Exempel 2:
```
  <cookie-wrapper for='godisgruvan_statistik'>
    <!--

    <script>
      var data = {
        email: '{{ customer.email }}',
        time: new Date().toLocaleString()
      };
      localStorage.setItem('godisgruvan_statistik', JSON.stringify(data));
    </script>

    -->
  </cookie-wrapper>

  ...

  <script>
    if(localStorage.getItem('godisgruvan_statistik')) {
      var data = JSON.parse(localStorage.getItem('godisgruvan_statistik'));

      $ajax({
        url: 'https://third_party.api.com',
        visitor: data.email,
        time: data.time
      });
    }
  </script>
```


### Lägga till en beskrivning

I skrivande stund hämtas informationstexter för cookies från [https://cookies.wm3.se/](https://cookies.wm3.se/). För att lägga till informationstext för en tredjeparts-cookie skapar du upp en ny sida. Sidans url måste motsvara värdet som anges som `for` attributet i `<cookie-wrapper>` (mer om detta under "Lägga till en tredjeparts-cookie"). Som protokoll bör sidor för tredjeparts-cookies läggas som undersidor till sidan "Cookies". 



### Hantering av språk

För att lägga till informationstext för cookies på ett annat språk går du in på [https://cookies.wm3.se/](https://cookies.wm3.se/) och byter till det önskade språket. Om språket sakans lägger du till det som vanligt inne på [Inställningar > Allmänt](https://cookies.wm3.se/admin/settings). När ett nytt språk läggs till bör samma menystruktur följas som i övriga språk. Om man saknar översättningar till det önskade språket för vissa informationstexter ska som standard den Engelska versionen av informationstexten läggas in tills vidare.

