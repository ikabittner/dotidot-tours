# Vložení tour na web (místo Storylane)

Build (`python3 tools/build.py <id>`) dává statickou složku `dist/<id>/`. Nepotřebuje server ani knihovny, jen soubory.

## Astro web

1. Zkopírovat `dist/<id>/` do repa webu jako `public/tours/<id>/`. Astro složku `public/` servíruje beze změn, tour pak běží na `https://dotidot.io/tours/<id>/`.
2. Na stránku dát iframe s parametrem `?embed` (bez bílého okraje kolem fialového bloku, mezery dělá sekce webu):

```astro
---
// src/components/ProductTour.astro
const { id, title = 'Dotidot product tour' } = Astro.props;
---
<iframe src={`/tours/${id}/?embed`} title={title} data-dotidot-tour loading="lazy"
  style="display:block;width:100%;border:0;height:900px"></iframe>

<script is:inline>
  // tour posílá svou výšku (mění se s šířkou a na telefonu s kartou pod oknem) a přesah Hoppyho (bleed)
  if (!window.__dotidotTourListener) {
    window.__dotidotTourListener = true;
    window.addEventListener('message', (e) => {
      if (!e.data || e.data.type !== 'dotidot-tour:height') return;
      document.querySelectorAll('iframe[data-dotidot-tour]').forEach((f) => {
        if (f.contentWindow !== e.source) return;
        f.style.height = e.data.height + 'px';
        // Hoppy přesahuje přes okraj fialového bloku: iframe se o přesah rozšíří do obou stran
        const b = e.data.bleed || 0;
        f.style.width = `calc(100% + ${2 * b}px)`; f.style.marginInline = `-${b}px`;
      });
    });
  }
</script>
```

Použití: `<ProductTour id="homepage" />`. Tam, kde je dnes vložené Storylane demo (iframe nebo skript Storylane), ho nahradit touto komponentou.

3. Lokální kontrola bez webu: `dist/_embed.html?tour=<id>` je bílá stránka s textem nad a pod a s iframe přesně podle snippetu výše. `tools/test_tour.py` ji kontroluje automaticky (iframe musí mít výšku tour).

Poznámky:
- Výška 900 px v atributu style je jen do první zprávy z tour.
- Tour stahuje scény až při výběru cesty, celkem jednotky MB (fonty jsou vložené v CSS). `loading="lazy"` odloží načtení, dokud není iframe blízko obrazovky.
- Šířka bloku je max. 1320 px, uvnitř se okno appky škáluje. Pod 760 px se karta přesune pod okno.
- Na stránce může být víc tour najednou, listener je jeden.
- **Hoppy přes okraj bloku** (30. 11. 2026): Hoppy sedí na levém dolním rohu okna appky a kus z něj přesahuje přes fialový blok na web. Iframe nemůže kreslit mimo sebe, proto tour s `?embed` má průhledné pozadí a po stranách průhledný okraj široký jako přesah Hoppyho (`bleed` ve zprávě o výšce, asi 31 px na desktopu, 14 px na telefonu). Listener iframe o něj rozšíří do obou stran, takže fialový blok zůstane přesně v řádku s obsahem webu. Všechno ostatní (stíny okna a karty) končí na okraji bloku jako dřív.
  - Sekce webu potřebuje po stranách aspoň tolik místa, jinak vznikne vodorovný posuvník (`overflow-x: clip` na `html` ho vyřeší, Hoppy se pak ořízne až okrajem obrazovky).
  - Průhlednost iframe funguje jen při stejném `color-scheme` jako web (tour má `light`).
  - Starý listener bez `bleed` tour nerozbije: blok bude jen o přesah užší a Hoppy zůstane celý.

## Události z tour

Rám posílá rodiči `postMessage({ type: 'dotidot-tour:event', tour, event, path, step, ... })` (`step` je index kroku, -1 před startem):
- `start` (`auto`: true, když ji spustil autoplay), `end` (`auto`: dohrál ji autoplay až do konce),
- jen s `autoplay` v tour.json: `autoplay_start`, `autoplay_turn` (zastavil se na „Your turn“), `takeover` (návštěvník převzal ovládání), `pause` (tlačítko Pause).

Listener na výšku je nechává být (filtruje `type`). Pro přeposlání do GA4 přidat vedle něj:

```js
window.addEventListener('message', (e) => {
  if (!e.data || e.data.type !== 'dotidot-tour:event') return;
  (window.dataLayer = window.dataLayer || []).push({ event: 'tour_' + e.data.event, tour_id: e.data.tour, tour_path: e.data.path, tour_step: e.data.step, tour_auto: !!e.data.auto });
});
```

Autoplay jde pro konkrétní vložení vypnout parametrem: `src="/tours/homepage-v2/?embed&noauto"`.

## Měření (zatím jen události výše)

Plán z homepage tour, udělá Jiří (GA4 a HubSpot jsou na webu, GA4 přes Google Tag Manager):
- Události: `tour_view`, `tour_start`, `tour_step` (step_number, step_name), `tour_miss_click`, `tour_complete`, `tour_cta_click` (cta_location), `tour_replay`, všechny s `tour_path` a nově i `tour_id` (id z tour.json).
- Tour běží v iframe, takže `dataLayer` webu nevidí. Rám (`shell/shell.html`) má události posílat rodiči přes `postMessage({ type: 'dotidot-tour:event', ... })` a listener na webu (vedle toho na výšku) je přepošle do `window.dataLayer.push(...)`.
- V GTM jeden trigger Custom Event s regexem `^tour_` a jeden GA4 Event tag s parametry (Data Layer Variables). V GA4 zaregistrovat vlastní dimenze ještě před spuštěním (nejsou zpětné), klíčové události `tour_complete` a `tour_cta_click`, funnel exploration od `tour_start` po `tour_cta_click`.
- Try for free s parametrem `?ref=product_tour`, cross-domain s app.dotidot.io, pokud má aplikace vlastní GA4. Ověřit v Tag Assistant / DebugView.

## Náhled jako claude.ai artifact (volitelné)

Pro sdílení náhledu odkazem z Claude: stránka `dist/<id>/artifact.html` (bez obalu dokumentu) a ostatní soubory z `dist/<id>/` jako `files` s root `dist/<id>/`. Homepage tour je takhle publikovaná v artifactu, který vlastní Jiří; do cizího artifactu publikovat nejde, vlastní náhled si každý udělá zvlášť.
