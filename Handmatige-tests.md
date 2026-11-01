# 2. Handmatige tests

Lighthouse kan maar een deel van de problemen vinden. Daarom heb ik de homepage van [Bibliotheek Amstelland](https://www.debibliotheekamstelland.nl/) ook met de hand getest, met het artikel [How To Do an Accessibility Review](https://web.dev/articles/how-to-review) en de [A11Y Project Checklist](https://www.a11yproject.com/checklist/) als leidraad.

---

## 2.1 Keyboard navigatie

**Hoe getest:** muis weggelegd, alleen met `Tab`, `Shift+Tab`, `Enter` en `Escape` door de pagina.

| Check | Resultaat |
| --- | --- |
| Skiplinks | ✅ De eerste Tab laat een balk zien: "Ga direct naar de inhoud, het zoekveld of het hoofdmenu". |
| Focus zichtbaar | ✅ Elk element krijgt een gestippelde rand (`outline: dashed`). Werkt, maar is vrij dun (1,6px) en grijs. |
| Submenu's | ✅ `Enter` op "Leren" opent het submenu, met `Tab` ga je erdoor, `Escape` sluit het en de focus gaat terug naar "Leren". |
| Focus trap | ✅ Nergens kwam ik vast te zitten. |
| Logische tab-volgorde | ⚠️ In het zoekformulier staan de keuzerondjes "Catalogus / Website" rechts, maar je komt er met Tab éérst langs, vóór het zoekveld links. Visuele volgorde ≠ DOM-volgorde. |
| Carrousel | ⚠️ Er is alleen een "Volgende"-knop, geen "Vorige". De knop staat in de code vóór de slides, maar visueel eronder. |

![Skiplinks na eerste Tab](https://github.com/SambalSamss/wcag-audit/blob/main/images/skiplinks.jpg?raw=true)

![Submenu met toetsenbord geopend](https://github.com/SambalSamss/wcag-audit/blob/main/images/submenu-toetsenbord.jpg?raw=true)

**Oplossingen**

- Focusstijl duidelijker maken:
  ```css
  :focus-visible {
    outline: 3px solid #e3530f; /* oranje uit de huisstijl */
    outline-offset: 3px;
  }
  ```
- Tab-volgorde zoekformulier: zet in de HTML het zoekveld vóór de keuzerondjes (en plaats ze met CSS rechts, bv. met `grid` of `order`, maar liefst zó dat de visuele volgorde gelijk blijft aan de HTML).
- Carrousel: voeg een "Vorige"-knop toe en zet de knoppen in de HTML ná de slides.

---

## 2.2 Screen reader

**Hoe getest:** ik heb de pagina doorlopen zoals een screen reader hem leest, via de toegankelijkheidsboom (Accessibility tree) in Chrome DevTools: wat wordt er voorgelezen, welke rol en naam heeft elk element.

> ✍️ **Nog te doen:** zelf testen met VoiceOver (Mac: `Cmd + F5`) of NVDA (Windows) en hieronder aanvullen wat ik hoorde.

| Check | Resultaat |
| --- | --- |
| Paginatitel | ✅ "Bibliotheek Amstelland - Amstelveen, Aalsmeer en Uithoorn" – duidelijk. |
| Taal | ✅ `lang="nl-NL"`, dus Nederlandse uitspraak. |
| Logo | ✅ Wordt voorgelezen als link "Bibliotheek Amstelland". |
| Afbeeldingen | ✅ Decoratieve foto's hebben `alt=""` en worden overgeslagen. De dubbele afbeeldingslinks bij "Uitgelicht" zijn verborgen met `aria-hidden="true"` + `tabindex="-1"`, zodat je niet twee keer dezelfde link hoort. Netjes! |
| Linkteksten | ✅ Geen "klik hier" of "lees meer"; links zeggen waar ze heen gaan ("Bekijk alle gratis cursussen"). |
| Landmarks | ❌ Alleen de navigatie is een landmark. Met de landmark-sneltoets (VoiceOver: rotor, NVDA: `D`) kun je niet naar de inhoud of footer springen. |
| Hoofdmenu | ⚠️ Het menu heeft `role="menubar"` en `role="menuitem"`. Een screen reader zegt dan "menubalk" en verwacht dat je met de **pijltjestoetsen** navigeert, maar dat werkt hier niet (alleen Tab). Dat is verwarrend. |
| Carrousel | ⚠️ De teller "Slide 1 van 3" wordt niet aangekondigd als je op "Volgende" drukt (geen `aria-live`). |

**Oplossingen**

- Gewone navigatie gebruiken in plaats van het ARIA-menupatroon:
  ```html
  <!-- nu -->
  <ul role="menubar"><li role="none"><a role="menuitem" href="/doen">Doen</a></li></ul>

  <!-- beter: gewoon een lijst met links -->
  <nav aria-label="Hoofdmenu">
    <ul><li><a href="/doen">Doen</a></li></ul>
  </nav>
  ```
- Slide-teller laten voorlezen:
  ```html
  <p class="struct" aria-live="polite">Slide <span class="this">1</span> van 3</p>
  ```

---

## 2.3 Interactive elements

**Hoe getest:** alle knoppen, links en formulierelementen nagelopen in de code en met het toetsenbord.

| Check | Resultaat |
| --- | --- |
| Echte elementen | ✅ Links zijn `<a href>`, knoppen zijn `<button>`. Geen `<div onclick>` gevonden. |
| Toestand van het menu | ✅ Menuknoppen hebben `aria-expanded="true/false"` en `aria-controls`, dus een screen reader weet of het submenu open is. |
| Zoekformulier | ✅ Zoekveld heeft een `<label>`; keuzerondjes zitten in een `<label>` met tekst. ⚠️ Het label staat er alleen als placeholder-tekst in beeld: als je begint te typen verdwijnt de uitleg. |
| Zoekknop | ✅ Icoon-knop met de verborgen tekst "Vind" als naam. |
| Zichtbaar wat klikbaar is | ✅ Knoppen hebben een rand en een pijltje, links in het menu hebben een pijltje voor het submenu. |

**Oplossingen**

- Een zichtbaar label boven het zoekveld, i.p.v. alleen een placeholder:
  ```html
  <label for="zoek">Zoeken</label>
  <input id="zoek" type="search" name="query" placeholder="bijv. een titel of auteur">
  ```
  `type="search"` geeft op mobiel ook een zoek-toetsenbord.
- Het zoekformulier een `role="search"` geven (of het nieuwe `<search>`-element), zodat het een landmark wordt.

---

## 2.4 Headings en landmarks

**Hoe getest:** koppen en landmarks uit de HTML gehaald (DevTools / HeadingsMap-extensie).

**Koppenstructuur:**

```
h1  (logo-link "Bibliotheek Amstelland")
 h2  Bibliotheek Amstelland - Amstelveen, Aalsmeer en Uithoorn   (visueel verborgen)
  h3  Ik regel nu zelf mijn online bankzaken
  h3  Uitgelicht
  h3  Nieuwe Maakplaats workshops!
  h3  Nieuwe boeken
  h3  Onze digitale collectie
  h3  De Bibliotheek is er voor de jeugd
  h3  Nieuws uit de Bibliotheek
  ...
 h2  Service          (footer)
 h2  Over de bieb     (footer)
 h2  Mensen           (footer)
 h2  Voor organisaties (footer)
```

| Check | Resultaat |
| --- | --- |
| Eén h1 | ✅ Er is één h1, maar ⚠️ die bevat alleen het logo. |
| Logische opbouw | ⚠️ Alle secties ("Uitgelicht", "Nieuwe boeken", "Onze digitale collectie") zijn h3, net als de kaartjes daarbinnen. De hoofdsecties zouden h2 moeten zijn, de kaartjes h3. |
| Landmarks | ❌ Alleen `<nav>`. Geen `<header>`, `<main>`, `<footer>` of search-landmark. De footer is een `<div class="widget-bnl-footer">`. |

**Oplossingen**

```html
<header>
  <a href="/"><img src="/logo/amstelland-logo.png" alt="Bibliotheek Amstelland – home"></a>
  <nav aria-label="Hoofdmenu">...</nav>
  <search><form>...</form></search>
</header>

<main id="bw-main-content">
  <h1>Bibliotheek Amstelland</h1>        <!-- of visueel verborgen -->
  <section aria-labelledby="uitgelicht">
    <h2 id="uitgelicht">Uitgelicht</h2>
    <article><h3>Nieuwe Maakplaats workshops!</h3>...</article>
  </section>
</main>

<footer>
  <h2>Service</h2> ...
</footer>
```

Zo kan een screen reader-gebruiker met één toets naar de hoofdinhoud of de footer springen, en geeft de koppenlijst een echte inhoudsopgave van de pagina.
