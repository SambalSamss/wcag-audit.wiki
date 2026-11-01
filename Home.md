# WCAG audit – Bibliotheek Amstelland

Voor deze opdracht heb ik een toegankelijkheidstest gedaan op de website van mijn lokale bibliotheek: **[debibliotheekamstelland.nl](https://www.debibliotheekamstelland.nl/)** (homepage, desktop, Chrome). Datum van de test: 1 november 2026.

## Inhoud

1. [Lighthouse Accessibility test](Lighthouse-test) – automatische test
2. [Handmatige tests](Handmatige-tests)
   - Keyboard navigatie
   - Screen reader
   - Interactive elements
   - Headings en landmarks

## Samenvatting

| Test | Resultaat |
| --- | --- |
| Lighthouse Accessibility | **98 / 100** – 1 probleem: geen `<main>` landmark |
| Keyboard navigatie | Goed – skiplinks, zichtbare focus, submenu's werken met Enter/Escape. Kleine fout in tab-volgorde bij het zoekformulier |
| Screen reader | Redelijk – alt-teksten en linkteksten zijn goed, maar door ontbrekende landmarks kun je slecht door de pagina springen |
| Interactive elements | Goed – echte `<a>` en `<button>` elementen, `aria-expanded` op het menu. Wel onterecht `role="menubar"` |
| Headings en landmarks | Matig – alleen `<nav>`, geen `<header>`, `<main>` of `<footer>`. Koppen springen van h3 in de content naar h2 in de footer |

**Conclusie:** Lighthouse geeft een bijna perfecte score, maar de handmatige tests laten zien dat de *structuur* van de pagina (landmarks en koppen) beter kan. Dat is precies waarom je naast Lighthouse ook met de hand moet testen.
