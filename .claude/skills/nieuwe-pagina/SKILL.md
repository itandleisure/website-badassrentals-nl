---
name: nieuwe-pagina
description: Checklist voor het toevoegen of vertalen van een pagina op badassrentals.nl (NL, /en/, /de/). Gebruik bij elke nieuwe pagina, vertaling, nieuwsbericht of pagina met formulier, zodat hreflang, sitemap, taalwissel, menu, formulieren en telefoonnummers kloppen.
---

# Nieuwe pagina op badassrentals.nl (NL / EN / DE)

De site wordt gebouwd door `build.py` uit `src/pages/`. Bewerk nooit `public/` met de hand: dat is buildoutput.
Werkwijze: pas `src/` aan, draai `python build.py`, controleer, commit `src/` én `public/` samen en push naar `main`
(GitHub Pages rolt `public/` automatisch uit).

## 1. Bestand en URL

| Taal | Bestand | URL |
|---|---|---|
| NL (hoofdtaal) | `src/pages/<slug>.html` | `/<slug>/` |
| EN | `src/pages/en/<slug>.html` | `/en/<slug>/` |
| DE | `src/pages/de/<slug>.html` | `/de/<slug>/` |

- De bestandsnaam is de URL. Gebruik een zoekwoord-slug in de taal van de pagina, kleine letters, koppeltekens,
  geen umlauts of accenten (`sehenswuerdigkeiten`, niet `sehenswürdigkeiten`).
- `index.html` in een taalmap is de homepage van die taal (`/en/`, `/de/`).
- Vervangt de pagina een oud adres? Zet een 301-regel in `src/root/.htaccess` én het oude pad in `tools/old-urls.txt`;
  de build maakt daar dan een doorverwijspagina van (GitHub Pages kent geen `.htaccess`).

## 2. Front matter

Kopieer de front matter van een vergelijkbare pagina. Velden die de build gebruikt:

```
---
title: Fatbike huren in Giethoorn vanaf € 26 | Badass Rentals   # 50-60 tekens, eindigt op "| Badass Rentals"
description: ...                                                 # 120-160 tekens, met zoekwoord en call-to-action
og_title: Fatbike huren in Giethoorn                             # optioneel, korter dan title
image: fatbike-huren-giethoorn                                   # foto uit src/photos/ (zonder .jpg), wordt og:image
crumb: Fatbike huren                                             # kruimelpad + BreadcrumbList-schema
parent: /arrangementen/|Arrangementen                            # optioneel, tussenstap in kruimelpad
alternate: /fat-bike-huren-in-giethoorn/                         # ALLEEN op EN/DE-pagina's: pad van de NL-tegenhanger
priority: 0.7                                                    # sitemap; standaard 0.6
updated: 2026-11-29                                              # lastmod in sitemap (anders datum of vandaag)
faq_schema: true                                                 # FAQPage-schema uit {% faq %}-blok
noindex: true                                                    # alleen voor bedankt-/hulppagina's: valt uit sitemap
---
```

Nieuwsbericht: ook `article: true`, `date:`, `h1:` en `topic:` (`omgeving`, `groepen` of `beleving`).
Het bericht verschijnt dan vanzelf op /nieuws/, krijgt BlogPosting-schema en een "Lees ook"-blok.

## 3. Vertalingen, hreflang en vlaggetjes

Dit regelt `build.py` automatisch, mits `alternate:` klopt:

- [ ] De NL-pagina bestaat al (of komt in dezelfde commit). Vertalingen hangen altijd aan een NL-pad.
- [ ] Op de EN- en DE-pagina staat `alternate: /<nl-slug>/`, exact het NL-pad met beginnende én afsluitende `/`.
      De NL-pagina zelf krijgt géén `alternate:`.
- [ ] Na de build heeft elke versie in de `<head>` `hreflang="nl"`, `"en"` en/of `"de"` plus `x-default` (= NL).
      Ontbreekt dat, dan is `alternate:` verkeerd gespeld.
- [ ] De taalwissel (vlaggetjes NL/EN/DE in het menu, inline SVG uit `FLAGS`) springt naar de vertaalde pagina.
      Zonder vertaling gaat hij naar de homepage van die taal; dat is prima, maar bewust.
- [ ] `<html lang>`, `og:locale`, menu, footer, CTA-blok en boekingslinks (`{{book.*}}` → `verhuur.badassrentals.nl/en/` of `/de/`)
      volgen automatisch uit de map. Zet dus nooit hardcoded NL-boekingslinks in een EN/DE-pagina; gebruik `{{book.echopper}}` enz.
- [ ] Teksten echt vertalen, ook alt-teksten van `{% img %}`, FAQ's en knoppen. EN: Brits Engels (`en_GB`).
      DE: "Sie"-vorm, zoals de bestaande Duitse pagina's.
- [ ] Bedragen in de stijl van de taal: NL/DE `€ 26` en `1,50 m`, EN `€ 26` en `1.50 m`.
- [ ] `{% reviews %}` toont Nederlandstalige Google-reviews; overweeg dat blok weg te laten op EN/DE.

Let op: de sitemap (`public/sitemap.xml`) bevat alle indexeerbare pagina's, maar geen hreflang-annotaties;
hreflang staat alleen in de `<head>`. Dat is voldoende voor Google; niets extra's nodig.

## 4. Menu, footer en interne links

- [ ] Hoort de pagina in het hoofdmenu? Voeg hem toe aan `NAV`, `NAV_EN` of `NAV_DE` in `build.py` (max. ~6 items).
- [ ] Footerlinks staan per taal in `footer_nl()`, `footer_en()`, `footer_de()` in `build.py`.
- [ ] Link vanuit minstens 2 bestaande, verwante pagina's naar de nieuwe pagina (in de tekst, niet alleen menu/footer).
      `tools/seo_audit.py` telt de inkomende interne links.
- [ ] Links in EN/DE-pagina's gaan naar de EN/DE-versie als die bestaat; een link naar een NL-pagina krijgt `hreflang="nl"`
      (zie de footer: "Terms and conditions (Dutch)").

## 5. Formulieren

Formulieren staan nu alleen op NL-pagina's (`kom-in-contact`, `teamuitje-met-echopper`, `samenwerking`). Kopieer de opbouw:

```html
<form class="form js-form" action="/verzenden.php" method="post">
  <input type="hidden" name="form" value="contact">   <!-- contact | teamuitje | samenwerking -->
  <input type="hidden" name="page" value="">
  <input type="hidden" name="duur" value="">
  <div class="hp" aria-hidden="true"><label>Laat dit veld leeg <input type="text" name="website" tabindex="-1" autocomplete="off"></label></div>
  ...
</form>
```

- [ ] `action="/verzenden.php"` laten staan: de build vervangt dat door de Google Apps Script-URL (`GOOGLE_FORM_URL`).
- [ ] Honeypot (`website`) en `duur` niet weglaten: zonder die velden werkt de spamcontrole niet.
- [ ] Veldnamen gelijk houden aan `tools/google-formulier/Code.gs` (`FORMULIEREN`) en `src/root/verzenden.php`:
      `naam`, `email`, `telefoon`, `bericht`, `bedrijf`, `personen`, `datum`, ...
      Nieuw veld of nieuw formuliertype? Pas Code.gs aan, plak het in Apps Script en maak een **nieuwe versie**
      van de implementatie (Implementeren > Implementaties beheren > bewerken > Nieuwe versie; URL blijft gelijk).
      Pas `verzenden.php` op dezelfde manier aan (reserveroute).
- [ ] Verplichte velden: Code.gs en verzenden.php controleren dezelfde velden (contact: naam, e-mail, bericht;
      teamuitje: ook telefoon, personen, datum; samenwerking: ook telefoon). Markeer ze in HTML met `required`.
- [ ] Na verzenden gaat de bezoeker naar `/bedankt/` (alleen NL). De meldingen in `src/assets/js/site.js` zijn Nederlands.
      **Formulier op een EN- of DE-pagina?** Maak dan eerst `/en/thank-you/` en `/de/danke/` (noindex) en
      maak de bedankt-URL en de foutmeldingen in `site.js` taalafhankelijk (op basis van `document.documentElement.lang`).

### Internationale telefoonnummers

- [ ] Telefoonveld: `<input id="..." name="telefoon" type="tel" autocomplete="tel">`. **Geen** `pattern`, `maxlength`
      of NL-formaat afdwingen: Duitse (+49), Belgische (+32) en Engelse (+44) nummers moeten werken. De server kapt af op 40 tekens.
- [ ] Placeholder per taal, met landcode: NL `06 12345678`, EN `+44 7700 900123`, DE `+49 151 23456789`.
      Label op EN/DE: vermeld "incl. country code" / "mit Ländervorwahl".
- [ ] Code.gs zet een `'` voor nummers die met `0` of `+` beginnen, zodat Sheets geen voorloopnul of plus weghaalt. Niet weghalen.
- [ ] Ons eigen nummer: in NL-tekst `{{biz.phone_display}}` (085 004 7700), op EN/DE `+31 85 004 7700`.
      Links altijd `tel:{{biz.phone}}` (`+31850047700`), nooit `tel:085...` (werkt niet vanuit het buitenland).

## 6. Foto's

- [ ] Nieuwe foto als JPG in `src/photos/<beschrijvende-naam>.jpg`, EXIF/GPS verwijderd. Originelen horen in `nieuwe-fotos/` (niet in git).
- [ ] Invoegen met `{% img naam "alt-tekst in de taal van de pagina" %}`; de eerste (hero-)foto met `eager`.
- [ ] De build maakt WebP in 480/960/1600/2000 px en een og-afbeelding van 1200×630.

## 7. Bouwen en controleren

```bash
python build.py            # moet eindigen met "Klaar: N pagina's, M in sitemap, ..."
python tools/seo_audit.py  # titels, descriptions, H1, alt, canonicals, sitemap, interne links
python build.py --serve    # bekijken op http://localhost:8000
```

- [ ] Precies één `<h1>` per pagina; title en description uniek (de audit meldt dubbele).
- [ ] Nieuwe pagina staat in `public/sitemap.xml` (tenzij `noindex`).
- [ ] Canonical = eigen URL; hreflang-links (EN/DE) kloppen in beide richtingen.
- [ ] Taalwissel, boekingsknoppen en telefoonlink handmatig aangeklikt.
- [ ] Formulier getest (testinzending komt in de Google Sheet en in de mailbox van info@badassrentals.nl).
- [ ] Commit `src/` en `public/` samen. Na de uitrol: `python tools/live_audit.py` en, bij nieuwe redirects, `python tools/check_live.py`.
- [ ] Belangrijke nieuwe zoekwoorden? Voeg ze toe aan `ZOEKWOORDEN` in `tools/rank_check.py` (zie skill `wekelijkse-rankingcheck`).
