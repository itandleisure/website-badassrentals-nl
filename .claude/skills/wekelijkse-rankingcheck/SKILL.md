---
name: wekelijkse-rankingcheck
description: Wekelijkse controle van de Google-posities van badassrentals.nl via DataForSEO, met vergelijking met vorige week en update van het dashboard "Badass Rentals Google-posities". Gebruik bij "rankingcheck", "posities", "hoe staan we in Google" of de wekelijkse SEO-check.
---

# Wekelijkse rankingcheck (DataForSEO)

Doel: één keer per week de positie van badassrentals.nl meten voor de vaste zoekwoorden, vergelijken met de vorige
meting en het resultaat kort rapporteren in het Nederlands.

## Bron van de zoekwoorden

De zoekwoordenlijst staat op één plek: `ZOEKWOORDEN` in `tools/rank_check.py`. Lees hem daar; neem hem niet over in
deze skill. Een label dat eindigt op ` (DE)` meet Google Duitsland in het Duits (`LOCATIES` in hetzelfde script).

Vaste instellingen (gelijk aan het script, anders zijn metingen niet vergelijkbaar):

| Instelling | Waarde |
|---|---|
| Zoekmachine | Google organisch, live, regular |
| Locatie / taal | Nederland `location_code 2528`, `nl`; label `(DE)`: Duitsland `2276`, `de` |
| Apparaat | `mobile` (~85% van de bezoekers zoekt mobiel) |
| Diepte | 100 resultaten |
| Positie | `rank_group` van het eerste organische resultaat met domein `badassrentals.nl`; niet gevonden = leeg (> 100) |
| Onvolledig resultaat | minder dan 30 organische resultaten: opnieuw opvragen (max. 3 pogingen) |

## Werkwijze

Het script draait elke maandag vanzelf in GitHub Actions (`.github/workflows/rankingcheck.yml`, zie route 0).
Gebruik route A of B alleen als die run ontbreekt of mislukt is.

### 0. Meting uit de cloud (standaard)

- De metingen staan in de branch `posities-data`: `posities.csv`, `metingen-<datum>.json` en `dag-<datum>.json`.
  Lees de nieuwste `dag-<datum>.json` met
  `gh api "repos/itandleisure/website-badassrentals-nl/contents/dag-<datum>.json?ref=posities-data" -H "Accept: application/vnd.github.raw"`
  (of `git fetch origin posities-data`).
- Een nieuwe meting starten: `gh api -X POST repos/itandleisure/website-badassrentals-nl/actions/workflows/rankingcheck.yml/dispatches -f ref=main`.
- Kosten staan in de samenvatting van de run (Actions > Rankingcheck).
- Daarna: dashboard bijwerken en rapport schrijven zoals hieronder.

Kies anders route A als je op de pc van Frans werkt (Windows, met de inloggegevens als gebruikersvariabelen), anders route B.
Let op: de DataForSEO-connector (route B) gaf in december 2026 alleen de eerste ~10 resultaten en liep vaak vast op time-outs.

### A. Script lokaal (voorkeur)

```bash
python tools/rank_check.py --test   # eerst 1 zoekwoord: controleert inlog en kosten
python tools/rank_check.py          # alle zoekwoorden
```

- Inlog komt uit `DATAFORSEO_LOGIN` / `DATAFORSEO_PASSWORD` (Windows-gebruikersvariabelen). **Nooit** tonen, loggen,
  in een bestand zetten of committen. `.mcp.json` staat bewust in `.gitignore`.
- Uitvoer in `C:\Websites\badassrentals-posities\`: `posities.csv` (aangevuld), `metingen-<datum>.json` en
  `dag-<datum>.json` (het document voor het dashboard).

### B. Via de DataForSEO-connector

Gebruik `serp_organic_live_advanced` met per zoekwoord de instellingen uit de tabel hierboven
(`keyword`, `location_code`, `language_code`, `device: mobile`, `depth: 100`). Haal de ` (DE)`-suffix weg uit het
zoekwoord voordat je het verstuurt, maar bewaar het label mét suffix in de meting.
Filter op `type == "organic"` en noteer per zoekwoord:

```json
{"zoekwoord": "e chopper giethoorn", "positie": 1, "url": "/", "top1": "badassrentals.nl"}
```

`url` is het pad zonder `https://badassrentals.nl` (homepage = `/`), leeg als we niet in de top 100 staan.
`top1` is het domein op plek 1.

## Kosten

Elke DataForSEO-respons bevat een veld `cost`; het script telt die op en toont het totaal (`--test` geeft de prijs
van één zoekwoord). Bij route B: tel `cost` van alle responses op. Meld de totale kosten in het rapport.
Breid de lijst niet uit en verhoog de diepte niet zonder dat Frans erom vraagt.

## Dashboard bijwerken

Het dashboard is de artifact **"Badass Rentals Google-posities"** (zoek op titel met de artifact-tools).
Het heeft een database met collectie `dagen`; elk document heeft als id de datum (`YYYY-MM-DD`) en als inhoud:

```json
{"datum": "2026-11-29", "metingen": [{"zoekwoord": "...", "positie": 1, "url": "/", "top1": "..."}]}
```

- Schrijf de nieuwe meting als nieuw document met de datum van vandaag als id (route A: inhoud van `dag-<datum>.json`).
- Overschrijf geen bestaande dag zonder te vragen.
- Lees met `db_list` de vorige meting (de meest recente eerdere datum) voor de vergelijking.

## Rapport (in het Nederlands, kort)

1. **Samenvatting in 2-3 zinnen**: hoeveel zoekwoorden in de top 3 / top 10, grootste stijger en daler.
2. **Tabel**: zoekwoord, positie nu, vorige week, verschil (▲ / ▼ / =), pagina, nummer 1 in Google.
3. **Opvallend**:
   - Een zoekwoord valt uit de top 10 of uit de top 100.
   - De gevonden pagina verandert (bijv. `/en/` of `/` scoort op een zoekwoord waar een specifieke pagina hoort te scoren,
     zoals `/fat-bike-huren-in-giethoorn/` voor "fatbike huren giethoorn"). Dat wijst op kannibalisatie of hreflang-problemen.
   - Een nieuwe concurrent op plek 1.
4. **1-3 concrete acties**, gekoppeld aan een pagina in `src/pages/` (tekst, interne links, title/description).
   Voor nieuwe pagina's: volg de skill `nieuwe-pagina`.

Let op: posities schommelen van dag tot dag (zie het dashboard: dezelfde zoekwoorden springen soms tussen 1 en "niet gevonden").
Trek pas conclusies bij een verschuiving die twee weken achter elkaar zichtbaar is, en zeg dat in het rapport.

## Wekelijks inplannen

Vraagt Frans om dit automatisch elke week te doen, stel dan een wekelijkse taak in (bijv. maandag 08:00 Nederlandse tijd)
die deze skill volgt via route B en het rapport in de projectchat zet.
