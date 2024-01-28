## Debugging

Het eerste probleem waar ik tegenaan liep is dat de data niet werd opgehaald. Dit kwam omdat ik mijn variabel DATO_API_KEY had genoemd, en DATOCMS_API_KEY had aangeroepen. Dit was vrij makkelijk om op te lossen. Daarnaast was data een array en heb ik data niet behandeld als een array. Ik heb dit toe kunnen voegen door [0] achter data te zetten zodat er door de array heen wordt gelopen.

Vervolgens was het gelukt om de data op te halen maar toen kreeg ik de losse markdown. Het lijkt erop dat de markdown door astro niet wordt geparst omdat het niet in een md file zit. Ik kan de data niet in een md file inladen omdat ik daar geen javascript kan gebruiken om de data mee op te halen.

Als oplossing heb ik gekeken naar de remark library. Omdat het veel werk is om zelf een functie te schrijven om de markdown te laten parsen heb ik gekozen voor de remark library. Astro raadt zelf deze library ook aan. Er is een functie binnen de library die niet werkte waardoor ik niet verder kon.

Op dit punt heb ik ervoor gekozen om zelf de functie proberen te schrijven.

```js
// utils/markdown.js
export function parseMarkdown(markdown) {
  // van de hashtags een h2 maken
  markdown = markdown.replace(/## (.+)/g, "<h2>$1</h2>");

  // enter toevoegen
  markdown = markdown.replace(/(.+)\n/g, "$1<br>");

  return markdown;
}

```

Dit bracht ook weer problemen met zich mee namelijk; de markdown werd veranderd in html, maar nu wordt de html niet geparst en heb ik h2 om mijn tekst heen staan.

![image](https://github.com/Demivdm/i-love-web-app/assets/112861166/85362e6e-067a-4641-98b1-55c284fcebe4)

Daarna ben ik terug gegaan naar de astro datocms guide. Daar viel het me op dat ze achter de query (markdown = true) hadden staan. Dit heb ik bij mijn query gezet, en toen werd de markdown geparst. Vervolgens liep ik weer tegen hetzelfde probleem aan dat alle tags nu op de pagina getoond worden.

Het volgende probleem was dat er nu html tags op de pagina stonden. Ik heb geprobeerd verschillende functies te schrijven om dit probleem op te lossen. Daarnaast heb ik het probleem met klasgenoten besproken. Er waren ook anderen klasgenoten die tegen hetzelfde probleem aanliepen. Het bleek dat ik nog een stukje extra code nodig had om de code om te zetten. Dit werkte voornamelijk bij vue zo. 

Vervolgens heb ik de documentatie van Astro opgezocht. En het blijkt dat directe mdx bestanden wel automatisch worden geparsed, maar opgehaalde data doet dat niet. Hiervoor is nog een library nodig. Ik heb op de website van Astro gekeken en zij geven aan dat ze de marked library aanraden.

Hierna heb ik de marked library geinstalleerd aan de hand van npm install marked. Op het begin leek er niet veel veranderd te zijn maar dat kwam omdat ik mijn code moest aanpassen zodat het door de library werd gehaald.  
Eerst gebruikte ik de onderstaande code om de data op te halen. 

```js
 const json = await response.json();
 const data = json.data.allBlogposts;
```
De onderstaande code was het voorbeeld wat ik heb gevonden op de pagina van Astro.
```
import { marked } from 'marked';
const response = await fetch('https://raw.githubusercontent.com/wiki/adam-p/markdown-here/Markdown-Cheatsheet.md');
const markdown = await response.text();
const content = marked.parse(markdown);
```
De fetch naar de api deed ik al, het enige wat ik nog moest veranderen was wat er in de variabele markdown stond. In plaats van text haal ik json op daarom heb ik de code op de volgende manier aangepast.

Ik haal alle data op, dan in de variabele markdownBlog geef ik aan wat er in html veranderd moet worden. Bij de variabel content wordt de marked library ingeroepen om alles binnen markdownBlog te veranderen.

```js
const { data } = await response.json();
const markdownBlog = data.allBlogposts[0].blogtext;

const content = marked(markdownBlog);
```

Nu liep ik tegen een volgend probleem aan. Er was wel wat veranderd maar ik zag ook nog steeds markdown op de pagina staan. Wat me opviel is dat er 1 link was die binnen een a tag stond. Dit werd wel veranderd in html die gerenderd kan worden.

![image](https://github.com/Demivdm/i-love-web-app/assets/112861166/23c3a855-9008-4a9b-97ed-f645e9babdcd)

Toevallig wist ik dat er een optie is binnen Datocms dat je de editor daar in een html editor kan veranderen. Dit heb ik aangepast om te kijken of het op deze manier wel werkte. 

![image](https://github.com/Demivdm/i-love-web-app/assets/112861166/e47813d9-7fff-4ea1-94dc-fc3f91d1d86b)

En op deze manier werkte het wel! Het was niet perse de oplossing die ik zocht maar het functioneert en ziet er goed uit, daarom heb ik besloten om verder gaan met de rest va de pagina.


## Container queries

Tijdens dit project heb ik gebruik gemaakt van container queries. Door de bron te lezen ben ik erachter gekomen dat ik container-type: inline-size; nodig had naast de standaard @container. Het handige van container queries is dat je ook gebruik kan maken van ems.

```css
.homepage {
    display: flex;
    container-type: inline-size;
  }

 @container (min-width: 50em) {
    h1 {
      font-size: 5rem;
      flex-direction: row;
      margin: auto;
      padding: 5rem;
    }
  }

```
## Uitprobeersels
Hieronder staan een aantal dingen die (voor mij) nieuw zijn en ik graag nog een keer wilde uitproberen. 

## Kleuren

### LCH

Het LCH-model, wat staat voor Lightness, Chroma, en Hue, is een kleurruimte dat wordt gebruikt om kleuren te beschrijven. Het is gebaseerd op de perceptie van kleuren door het menselijk oog en is ontworpen om intuïtiever te zijn dan andere kleurmodellen zoals RGB of CMYK.

### Can i use

LCH wordt nog niet op iedere browser ondersteund. 

![image](https://github.com/Demivdm/i-love-web-app/assets/112861166/fbd0604b-a09c-4f36-9d22-127a2cba4fe6)

Daarom heb ik ervoor gekozen om lch alleen te gebruiken wanneer de browser het support. De standaard kleur is voor nu nog een rgb kleur.

```css
nav ul {
    display: flex;
    flex-wrap: wrap;
    font-size: 2rem;
    height: 4rem;
    container-type: inline-size;
    background-color: var(--accent-pink);
  }
  @supports (--css: variables) {
    background-color: var(--enhanced-accent-pink);
  }
```

## Text wrap

Omdat ik in een css wrapped van 2023 had gezien dat er nu text-wrap pretty of balanced is leek me dat leuk om uit te proberen. Vooral omdat mijn blog veel text bevat. 

### Can i use

Text-wrap wordt op het moment nog niet super goed ondersteund maar omdat het niet van de gebruikerservaring afdoet als het niet werkt heb ik het toch toegepast.

![image](https://github.com/Demivdm/i-love-web-app/assets/112861166/cba03b99-792d-4670-9524-ad36aa2eecf9)


### Wat doet het

text-wrap:pretty; zorgt ervoor dat de tekst mooi wordt afgesneden waardoor het er netter uit ziet.

Dit is de tekst voor text-wrap pretty

![image](https://github.com/Demivdm/i-love-web-app/assets/112861166/e79a3991-ccd4-41ae-b0ca-9a814f28969c)

En dit is de tekst erna 

![image](https://github.com/Demivdm/i-love-web-app/assets/112861166/5613b870-f56f-45c5-91a3-1608ca91224f)

## Principes en conventies

### Componenten

Het gebruik van componenten is zowel een principe als een conventie. Het is een effectieve manier van code schoner houden doordat de index pagina voornamelijk bestaat uit componenten. Daarnaast kunnen componenten goed gebruikt worden op bijvoorbeeld een tweede pagina. In dit geval heb ik een homepage waarop ik een nav heb maar ook een pagina voor de individuele blogs er hier maak ik opnieuw gebruik van mijn nav component.

### Responsive

Responsiveness is een best practice en voegt toe aan de gebruikerservaring. Tegenwoordig zijn er zoveel verschillende apparaten dat het responsive maken van een website een industrie standaard is geworden. Ik heb dit ook gedaan door mobile first te beginnen en door zowel media queries als container queries toe te voegen. 

### Animaties met reduced motion
### Roles en aria labels
### Comments



### Bronnen

https://docs.astro.build/en/guides/cms/datocms/
https://stackoverflow.com/questions/76124391/convert-markdown-to-html-in-astro
\https://docs.astro.build/en/guides/markdown-content/#fetching-remote-markdown
https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_container_queries
https://atmos.style/color-converter/rgb-to-lch
https://developer.chrome.com/blog/css-wrapped-2023

