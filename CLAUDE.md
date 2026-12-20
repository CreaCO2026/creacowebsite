# Werkafspraken CreaCo website

Dit is de website van de Crealisatie Coöperatie (CreaCo). Het is statische HTML zonder build-stap. De site wordt via GitHub Pages gehost vanaf `main`.

## Workflow

- Wijzigingen gaan direct naar `main`, zonder pull request. Elke push naar `main` start `.github/workflows/static.yml`, en de site staat dan binnen enkele minuten live.
- Laat vóór het pushen een screenshot zien van het aangepaste deel van de pagina. Push pas na akkoord van Joris.
- Houd elke commit klein. Beschrijf in de commitboodschap in gewone taal wat er op de site verandert, in het Nederlands.
- De workflow publiceert de hele repository (`path: '.'`). Alles wat in de repo staat is dus openbaar, ook schetsen, PDF's en losse bestanden. Zet hier geen concepten, interne stukken of privégegevens neer.

## Controle vóór het pushen

- Open `index.html` lokaal en bekijk elke pagina die je hebt geraakt, op desktopbreedte (1440 px) en op mobiel (390 px).
- Controleer dat alle afbeeldingen laden en dat de links in het hoofdmenu en de knoppen naar de juiste pagina gaan.
- Bij een tekstwijziging: lees de alinea nog een keer na tegen de schrijfregels hieronder.

## Opbouw van de site

- `index.html` is de hele website, als één bestand met de opmaak (`<style>`) en het script onderaan.
- De pagina's zijn blokken binnen dat bestand, met hash-navigatie: `#home`, `#aanpak`, `#inzicht` (Sleutelinzicht), `#samenwerken`, `#projecten` en `#organisatie`. De bijbehorende blokken hebben de id's `p-home`, `p-aanpak` enzovoort.
- Links tussen pagina's gebruiken `data-go="<pagina>"`, en waar nodig `data-anchor="<id>"` om naar een plek op de pagina te springen. Gebruik dat patroon ook voor nieuwe links.
- Projecten staan op `#projecten` met de id's `pr-hoop`, `pr-distel`, `pr-vrede`, `pr-herontw` en `pr-futur`. Een nieuw project volgt dezelfde opbouw (label, kop, tekst, afbeelding).
- De kennismaak-oproep onderaan heeft de id `kennismaken`.
- Responsive regels staan in de `@media`-blokken in de `<style>` (breekpunten 1100 px en 900 px). Controleer nieuwe blokken op beide breedtes.

## Overige bestanden

- `overzicht.html`: printoverzicht van alle pagina's naast elkaar. De paginalijst staat in de array `pages` in het script. Komt er een pagina bij of verandert een naam, pas die lijst dan ook aan.
- `schets-v1.html`: eerste schets. Niet meer aanpassen.
- `image-slot.js`: hulpscript uit de ontwerpomgeving waarin de site is gemaakt. Niet aanpassen.
- `README.md`: korte beschrijving van de repo.

## Huisstijl

- Gebruik de tokens uit `_ds/creaco-design-system/` (via `styles.css`). Voeg geen losse kleuren of lettertypes toe. De achtergrond en regels staan in `_ds/creaco-design-system/readme.md`.
- Kleuren: machinegroen `#67AF71` als hoofdkleur, lichtgroen `#D6E8D8`, donkergroen `#3F804A`, roze `#D9729A` alleen als enkel accent (knoppen, één markering), inkt `#18171C` voor tekst, warm papier `#F4F1EA` voor afwisselende secties.
- Letters: Impact alleen voor grote koppen, Special Gothic Condensed One voor tussenkoppen, Arial (met Arimo als webfont) voor lopende tekst.
- Vlakke kleuren, rechte hoeken en geen schaduwen of verlopen. Knoppen en labels zijn pillen.
- Geen emoji.

## Logo's

- Gebruik alleen de gestapelde logo's: `assets/logo-stacked-green-black.png` (op wit) en `assets/logo-stacked-green-white.png` (op donker of groen).
- De horizontale en oudere varianten zijn verwijderd. Voeg die niet opnieuw toe, ook niet als ze ergens anders opduiken.
- Het logo van Maakgemeenschap De Hoop (`assets/partners/de-hoop-logo-black.png`) gebruik je zoals het is. Kleur het nooit om naar CreaCo-groen.

## Afbeeldingen

- Zet nieuwe afbeeldingen in `assets/` als `.jpg` of `.webp`, maximaal circa 1600 px breed. Gebruik voor portretten een versie van 960 px breed (zoals `team-joris-960.jpg`).
- Bestandsnamen in kleine letters met streepjes, volgens de bestaande indeling: `team-`, `rvt-`, `adviseur-`, projectnaam, en partnerlogo's in `assets/partners/`.
- Geef elke inhoudelijke afbeelding een Nederlandse `alt`-tekst. Decoratieve afbeeldingen krijgen `alt=""`.
- Foto's van maakgemeenschap De Hoop zijn van Joke Schut. Vermeld "© Foto's: Joke Schut".

## Schrijfregels

- Schrijf in het Nederlands.
- Gebruik de wij-vorm voor de coöperatie en spreek de lezer aan met je.
- Gebruik altijd "maakgemeenschap" in plaats van "broedplaats" of "community". Uitzondering: de officiële term "broedplaatsenbeleid".
- Geen gedachtestreepjes midden in een zin.
- Crealisatie Coöperatie, CreaCo en de CC mogen door elkaar gebruikt worden.
- Vermijd typische AI-formuleringen, zoals een alinea afsluiten met een contrastzin ("geen ... maar ...").
- In communicatie richting huurders van De Hoop: "De Hoop bouwt De Nieuwe Hoop".
- Koppen zijn kort, vaak een vraag of één tot drie woorden, met alleen een hoofdletter aan het begin.
