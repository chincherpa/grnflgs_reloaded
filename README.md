# greenflags reloaded

Onepage von greenflags Energieberatung – statisches HTML/CSS/JS ohne Build-Schritt, deployed über Vercel (Auto-Deploy bei Push).

| Pfad | Inhalt |
|---|---|
| `index.html` | Website, ausführliche Variante |
| `kompakt.html` | Schlanke Variante (~170 Wörter, eine Bildschirmlänge pro Thema), erreichbar unter `/kompakt` |
| `ci.html` | Corporate-Design-Handbuch (Logo, Farben, Typografie, Texte, Komponenten) |
| `brand/brand.css` | **Einzige Quelle** für Farben, Schriftgrößen, Abstände und Basis-Komponenten |
| `brand/tokens.json` | Dieselben Werte maschinenlesbar (Figma, Canva, Office, weitere Tools) |
| `brand/logo-*.svg` | Bildmarke und horizontales Logo (hell/dunkel) |
| `assets/` | Fotos (Porträts, Projekte) |

## Regeln in Kürze
- Schrift: nur Montserrat, aufrecht, Schnitte 400/600/800, 7 Größen (`--fs-*`).
- Farben: Petrol, Ink, Mint, Lime, Paper + Neutrale. Lime nur für CTA/Labels.
- Sektionskopf: Eyebrow (= Menüpunkt) · H2 max. 4 Wörter, ohne Punkt, einfarbig · Lead ≤ 160 Zeichen.
- »greenflags« nur als Firmenname/Logo, keine Wortspiele in Überschriften.

Lokal ansehen: `python3 -m http.server` → http://localhost:8000
