# Kratke priče

Kratke priče na srpskom, svaka inspirisana jednom narodnom pesmom ili sevdalinkom.

Sajt: https://ulazimo.github.io/kratke-ai-price/

## Kako radi

Statički sajt za GitHub Pages, bez build koraka:

- `index.html`: spisak priča, najnovije prve
- `story.html?id=<id>`: jedna priča
- `style.css`: izgled, svetla i tamna tema
- `stories.json`: sav sadržaj

## Dodavanje priče

Dodaj objekat u `stories.json`:

```json
{
  "id": "kratki-slug",
  "title": "Naslov",
  "excerpt": "Prva rečenica ili dve.",
  "date": "YYYY-MM-DD",
  "inspiration": "Izvođač — Naziv pesme",
  "paragraphs": ["Pasus 1", "Pasus 2"]
}
```

Commit i push na `main`; GitHub Pages objavi izmene za minut-dva.

Lokalni pregled: `python3 -m http.server`, pa otvori http://localhost:8000.
