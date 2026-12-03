# Samfälligheten Väringen: ny hemsida (förslag)

Två designförslag för styrelsen att diskutera. Alla förslag har samma innehåll.

```
site/
  index.html                 ← översikt med länkar till förslagen
  forslag-2a-fjall/          ← modern, stora färgkort
  forslag-2b-fjall-flikar/   ← grupperade flikar, sök (huvudspår)
  assets/logo-varingen.svg
  pdf/                       ← lägg färdiga PDF:er här (stadgar.pdf, sopsortering.pdf …)
src/                         ← generator: content.py (texter), themes.py + theme_fjall.py (utseende), build.py
ANALYS.md                    ← analys och beslutspunkter för styrelsen
```

## Hemsidan

- **varingen.se** visar Fjäll 2A (filen `index.html` i roten). `CNAME` innehåller domänen.
- Fjäll 2B finns kvar på `/forslag-2b-fjall-flikar/` så länge styrelsen vill jämföra.
- PDF:er ligger i `pdf/`.
- Uppgifter som saknas visas för medlemmar som "Information kommer". Lägg till `?todo` i adressen (varingen.se/?todo) för att se dem gulmarkerade. Hela listan finns i `ATT-FYLLA-I.md`.

## Ändra texter

Ändra i `src/content.py` och kör `python3 src/build.py`, eller be Claude göra det.
