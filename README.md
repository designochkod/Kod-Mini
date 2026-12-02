# Kod Mini

Ett webbaserat minifieringsverktyg för HTML, CSS och JavaScript. Klistra in kod eller välja en fil. Verktyget visar uppskattat radantal och filstorlek och ger separata fält för optimerad kod. **Använder:**
- [Terser](https://terser.org/) – minifiering av JavaScript.
- [Lightning CSS](https://lightningcss.dev/) – optimering och minifiering av CSS.
- [html-minifier-terser](https://github.com/terser/html-minifier-terser) – minifiering av HTML.

![Mini Kod Verktyget](minifykod1.png)
![Mini Kod Verktyget](minifykod2.png)
![Mini Kod Verktyget](minifykod3.png)
![Mini Kod Verktyget](minifykod4.png)

## Funktioner

- **JavaScript:** minifieras med Terser. Det går att slå på eller av komprimering och namnförkortning.
- **CSS:** minifieras automatiskt med Lightning CSS.
- **HTML:** minifieras automatiskt med `html-minifier-terser`. HTML-kommentarer tas bort som standard; kryssa i **Behåll HTML-kommentarer** för att behålla dem.
- **HTML med inline-kod:** vid uppladdning av en HTML-fil med inline-`<style>` eller vanlig inline-`<script>` visas en toast där du väljer hur koden ska hanteras.
- **Storleks- och radvisning:** varje indataruta och resultatruta visar antal rader och uppskattad storlek i KB.
- **Kopiering:** varje resultat har en egen kopieringsknapp.
- **Mobilanpassad layout och tangentbordstillgängliga kontroller.**

## Hantering av HTML med inline-CSS och JavaScript

När du laddar upp en HTML-fil som innehåller inline-CSS eller inline-JavaScript kan du välja mellan två alternativ:

### Dela upp koden

Appen flyttar innehållet från inline-`<style>`-taggar till CSS-fältet och innehållet från vanliga inline-`<script>`-taggar till JavaScript-fältet. Själva taggarna blir kvar men lämnas tomma i HTML-fältet.

När du sedan väljer **Optimera** får du separat optimerad HTML, CSS och JavaScript. Den optimerade HTML-koden behåller alltså de tomma taggarna där innehållet tidigare fanns.

### Behåll allt i HTML

Hela filen placeras i HTML-fältet. CSS och JavaScript extraheras inte till de separata fälten. HTML-fältets innehåll optimeras där, inklusive inline-CSS och inline-JavaScript.

Om en uppladdad HTML-fil inte innehåller inline-CSS eller inline-JavaScript visas ingen fråga. Filen placeras direkt i HTML-fältet.

När du **klistrar in** HTML i fältet extraheras inline-koden automatiskt när du klickar på **Optimera**. Toast-valet visas för uppladdade HTML-filer.

### Taggar som inte delas upp

- Externa JavaScript-filer, till exempel `<script src="app.js">`, lämnas kvar i HTML.
- `<script>`-taggar med en typ som inte identifieras som vanlig JavaScript, exempelvis `application/json`, lämnas kvar med innehållet.
- CSS i `style`-attribut och JavaScript i attribut som `onclick` extraheras inte.

## Användning

1. Öppna appen i en webbläsare.
2. Klistra in kod i lämpligt fält eller välj en CSS-, HTML- eller JavaScript-fil.
3. Om en uppladdad HTML-fil innehåller inline-kod väljer du om den ska delas upp eller stanna i HTML-fältet.
4. Välj önskade JavaScript-alternativ.
5. Klicka på **Optimera**.
6. Kopiera resultatet med knappen bredvid respektive utdatafält.

Knappen **Rensa** tömmer alla in- och utdatafält.

## JavaScript-alternativ

- **Komprimera JavaScript** styr Tersers komprimering och optimering av JavaScript.
- **Förkorta namn i JavaScript** låter Terser förkorta identifierarnamn där det är möjligt.

Dessa alternativ gäller inte CSS. CSS och HTML minifieras automatiskt.

## Radantal och storlek

Radantalet räknas utifrån radbrytningarna i fältet. En tom ruta visas som 0 rader. Storleken uppskattas genom att koda texten som UTF-8 och visa resultatet i KB. Värdet är en uppskattning av textens storlek och kan skilja sig från storleken på en färdig komprimerad fil med exempelvis gzip eller Brotli.

## Integritet

Optimeringen körs i webbläsaren. Appen har ingen egen server och skickar inte kod till en backend. Däremot hämtas själva optimeringsbiblioteken från CDN när appen öppnas.

## Begränsningar att känna till

- När flera inline-`<style>`-block delas upp sammanfogas deras innehåll i CSS-fältet.
- När flera inline-JavaScript-block delas upp sammanfogas deras innehåll i JavaScript-fältet. Separata skripttaggar kan ha olika placering, attribut eller körordning, så kontrollera särskilt resultatet om koden använder exempelvis `async`, `defer`, moduler eller beroenden mellan skript.
- Efter uppdelning är HTML-resultatet inte en fristående kopia av den ursprungliga sidan: de inbäddade CSS- och JavaScript-taggarnas innehåll är tomt och visas separat i respektive resultatfält.
- Minifiering kan ändra kodens utseende och i vissa fall påverka beteendet. Testa resultatet innan du använder det i produktion.
- Appen är avsedd för vanliga CSS-, HTML- och JavaScript-filer. Den hanterar inte alla specialfall i mallmotorer eller inbäddade språk.
