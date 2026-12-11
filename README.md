# Afvalbeleid op de werf – Group Ceyssens

Meertalige webapp bij de posters *Waste policy on site* (kleine werf en middelgrote/grote werf).
Talen: Nederlands, English, Français, Deutsch, Polski, Română.

## Inhoud

| Bestand | Wat |
|---|---|
| `index.html` | De volledige webapp: opmaak, vertalingen, pictogrammen, logo en lettertype Inter zitten erin. Geen build-stap, geen server nodig. |
| `posters/` | De twee A3-posters (PDF, Engels). De webapp linkt ernaar onderaan de pagina. |
| `LICENSE-Inter.txt` | Licentie van het lettertype Inter (SIL OFL 1.1). |

## Online zetten met GitHub Pages

1. Maak op GitHub een nieuwe repository, bijvoorbeeld `afvalbeleid`.
2. Kies **Add file → Upload files** en sleep de volledige inhoud van deze map erin (`index.html` moet in de hoofdmap staan, niet in een submap). Klik **Commit changes**.
3. Ga naar **Settings → Pages**. Kies bij *Source* **Deploy from a branch**, branch **main**, map **/ (root)**, en klik **Save**.
4. Na een minuut staat de site op `https://<gebruikersnaam>.github.io/afvalbeleid/`.

## Taal

De site kiest de taal in deze volgorde:

1. `?lang=xx` in de link, bijvoorbeeld `…/afvalbeleid/?lang=pl`
2. de taal die de bezoeker in het vlaggenmenu koos, zolang hetzelfde tabblad openstaat
3. de taal van het toestel
4. Engels, als de toesteltaal er niet bij zit (zelfde taal als de posters)

Een keuze in het menu wordt niet blijvend bewaard: bij een nieuw bezoek bepaalt het toestel opnieuw de taal.
De taalkeuze komt ook niet in de adresbalk, zodat een gekopieerde link (bijvoorbeeld voor een QR-code) iedereen in zijn eigen taal laat starten.

## Rechtstreekse links per werftype

- Kleine werf: `…/afvalbeleid/#small`
- Middelgrote en grote werf: `…/afvalbeleid/#large`

Handig voor een QR-code op elke poster: wie scant, komt meteen bij het juiste werftype, in de taal van zijn eigen telefoon.

## Teksten aanpassen

Open `index.html` en zoek naar `VERTALINGEN`. Elke taal heeft dezelfde sleutels; pas de tekst tussen de aanhalingstekens aan en upload het bestand opnieuw.
Een taal toevoegen: kopieer een blok (bijvoorbeeld `en: { … }`), geef het een nieuwe taalcode, vertaal de teksten, zet de code in de lijst `LANGS` en voeg een vlag toe in de functie `flag()`.
