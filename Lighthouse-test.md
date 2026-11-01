# 1. Lighthouse Accessibility test

**Website:** https://www.debibliotheekamstelland.nl/
**Instellingen:** alleen *Accessibility*, desktop, standaard throttling (Lighthouse via PageSpeed Insights, zelfde engine als in de DevTools).

## Score

![Lighthouse Accessibility score 98](https://github.com/SambalSamss/wcag-audit/blob/main/images/lighthouse-score.jpg?raw=true)

De site scoort **98 / 100**. Er zijn 24 geslaagde controles, 1 mislukte controle, 10 punten om handmatig te checken en 38 controles waren niet van toepassing.

## Problemen

### ❌ Het document heeft geen hoofdoriëntatiepunt (`landmark-one-main`)

**Wat betekent het?** Een *landmark* (oriëntatiepunt) is een gebied op de pagina met een vaste betekenis, zoals de header, navigatie, de hoofdinhoud en de footer. Screen reader-gebruikers kunnen met één toets van landmark naar landmark springen. Deze pagina heeft geen `<main>`, dus iemand met een screen reader kan niet direct naar de hoofdinhoud springen.

**Hoe los je het op?** De hoofdinhoud staat nu in een `<div id="bw-main-content">`. Maak daar een `<main>` van:

```html
<!-- nu -->
<div id="bw-main-content"> ... </div>

<!-- beter -->
<main id="bw-main-content"> ... </main>
```

De skiplink "Ga direct naar de inhoud" (`href="#bw-main-content"`) blijft gewoon werken, want het id blijft hetzelfde.

## Geslaagde controles die mij opvielen

| Controle | Wat betekent het (in mijn woorden) |
| --- | --- |
| `image-alt` – Afbeeldingen hebben een `alt` | Elke `<img>` heeft een alt-attribuut. Decoratieve plaatjes hebben `alt=""` zodat een screen reader ze overslaat, het logo heeft `alt="Bibliotheek Amstelland"`. |
| `color-contrast` – Genoeg kleurcontrast | Tekst en achtergrond verschillen genoeg in kleur, zodat ook slechtzienden en kleurenblinden de tekst kunnen lezen. |
| `link-name` / `button-name` | Elke link en knop heeft een naam die een screen reader kan voorlezen (bv. de zoekknop heet "Vind"). |
| `label` – Formulierelementen hebben labels | Het zoekveld heeft een `<label>`, dus een screen reader weet wat je moet invullen. |
| `html-has-lang` / `html-lang-valid` | `<html lang="nl-NL">` staat goed, zodat de screen reader met een Nederlandse stem voorleest. |
| `skip-link` – Skiplinks werken | Er zijn skiplinks naar inhoud, zoekveld en hoofdmenu, en hun doel bestaat echt. |
| `heading-order` | De koppen in de content slaan geen niveau over (h2 → h3). |
| `target-size` | Klikbare elementen zijn groot genoeg om makkelijk te raken (fijn voor mensen met trillende handen of op touchscreens). |
| `meta-viewport` | Inzoomen is niet geblokkeerd, dus je kunt de pagina vergroten. |
| `aria-hidden-focus` | Elementen die verborgen zijn voor screen readers (`aria-hidden="true"`) kun je ook niet met Tab bereiken. Goed gedaan bij de afbeeldingslinks in "Uitgelicht". |

## Handmatig te controleren (volgens Lighthouse)

Lighthouse noemt 10 dingen die hij níet automatisch kan testen, o.a.: zijn alle knoppen met het toetsenbord te bereiken, is de tab-volgorde logisch, wordt de focus niet "gevangen", worden landmarks gebruikt en is content buiten beeld verborgen. Deze heb ik getest op de pagina [Handmatige tests](Handmatige-tests).
