# Formát tour: tour.json a tour.js

Každá tour je složka `tours/<id>/` se dvěma soubory. `tools/build.py <id>` je vloží do sdíleného rámu `shell/shell.html` a vyrobí `dist/<id>/`. Vzor: `tours/homepage/`.

## tour.json

```json
{
  "id": "zombies",
  "title": "Dotidot Product Tour: Zombies",
  "cta": { "label": "Try for free", "href": "https://dotidot.io" }
}
```

- `id` musí být stejné jako název složky (malá písmena, pomlčky). Posílá se i do zprávy o výšce pro web (docs/embed.md).
- `title` je titulek stránky (záložka prohlížeče, název iframe).
- `cta` je tlačítko na závěrečné kartě. Dokud není známá adresa registrace, `https://dotidot.io`.
- `start` (volitelné, zatím jen homepage-v2): klíč cesty z `ORDER`, která je po načtení otevřená, např. `"camp"`. Záložky zůstávají v pořadí `ORDER`, takže výchozí může být i prostřední. Bez `start` je výchozí první cesta v `ORDER`. Build odmítne klíč, který v `ORDER` není.
- `autoplay` (volitelné, zatím jen homepage-v2): `{ "turn": 3, "wait": 5 }`. Výchozí cesta (`start`, jinak první v ORDER) nemá úvodní kartu Start the tour: okno ukazuje jen appku a tour se sama spustí, jakmile je okno aspoň z poloviny vidět (po 0,8 s, jednou za načtení stránky). Klik do okna před spuštěním pustí tour ručně, klávesa nebo klik na stepper ukáže úvodní kartu. Ostatní cesty a cesta vybraná znovu úvodní kartu mají. Kurzor v rámu kliká za návštěvníka: karta se nechá přečíst (2,2 až 4,2 s podle délky textu, další akce téže karty 1,4 s), kurzor dojede na zvýrazněný prvek a klikne. Na kroku s indexem `turn` (počítáno od 0 v `steps`) se zastaví s nápovědou „Your turn: …“ a po `wait` s bez reakce hraje dál. Jakýkoli klik nebo klávesa v tour (ne najetí myší ani scroll) předá ovládání návštěvníkovi natrvalo („You're in control“); klik na zvýrazněný prvek ten krok rovnou provede. Tlačítko Play/Pause pod oknem autoplay ručně vypne a zapne (pak už bez „Your turn“). Mimo obrazovku nebo ve skryté záložce čeká. Vypnuté při `prefers-reduced-motion` a s `?noauto` v adrese (používá test). Během autoplay se nefokusuje, aby iframe nebral stránce klávesnici, a na telefonu karta pod oknem drží místo, aby stránka pod tour neposkakovala. `turn` dávat na krok s klikem.

## tour.js

Obyčejný JavaScript, který se vloží do skriptu rámu. Musí definovat čtyři konstanty: `PATHS`, `ORDER`, `ICONS`, `SCENES`. K dispozici jsou pomocné funkce z rámu:

| Funkce | Vrací | Použití |
|---|---|---|
| `q('#id')` | `(doc) => doc.querySelector('#id')` | prvek ve scéně |
| `root('#input')` | rodič `[data-input-root]` | celé pole formuláře (DS Input), ne jen `<input>` |
| `frameAround('#a', '#b')` | kamera kolem dvou prvků | `cam:` u kroku, kde vlastní kamera scény prvek neukazuje |

Vlastní selektor jde napsat i přímo: `el: (d) => d.querySelectorAll('#seg button')[1]`.

### SCENES

```js
const SCENES = {
  sets: { src: 'scenes/sets.html', title: 'Dotidot product set editor' },
  mcp: { src: 'scenes/mcp.html', title: 'AI assistant with Dotidot MCP', url: '' },
};
```

- Klíč je jméno, kterým se na scénu odkazují kroky (`sc`). Jen scény, které tour opravdu používá.
- `title` je přístupný název iframe (čtečky obrazovky).
- `url` je text v adresním řádku okna, výchozí `app.dotidot.io`. Prázdný řetězec adresu skryje (chat AI asistenta není Dotidot).

### ORDER a ICONS

```js
const ORDER = ['feed', 'zombies', 'ai'];
const ICONS = { feed: `<svg class="pic" ...>`, zombies: `...` };
```

- `ORDER` je pořadí cest v záložkách. První cesta je výchozí, pokud tour.json neurčí jinou přes `start`. **Jedna cesta = žádné záložky** a závěrečná karta bez odkazů na další cesty.
- `ICONS` jsou SVG ikony cest na závěrečné kartě (32 px, třída `pic`, zdroje v brand/icons). Může být `{}`.

### PATHS

```js
const PATHS = {
  zombies: {
    label: 'Revive zombies',                       // text záložky a karty „další cesta“
    intro: { title: '...', body: '...' },          // úvodní karta s tlačítkem Start the tour
    end: { title: '...', body: '...' },            // závěrečná karta s CTA
    groups: [ /* karty = dílky stepperu */ ],
    steps: [ /* zastávky na časové ose scén */ ],
  },
};
```

#### groups: karty

Jedna skupina = jedna karta a jeden dílek stepperu. Skupina může mít víc zastávek (víc kliků po sobě se stejným textem).

| Pole | Povinné | Význam |
|---|---|---|
| `title` | ano | nadpis karty (krátký, věcný, bez tečky) |
| `body` | ano | 1 až 2 věty, co se děje a proč |
| `hints` | u klikacích skupin | text nápovědy pro každý klik ve skupině, v pořadí (`h: 0, 1, 2…`), např. `'Click Add condition'` |
| `next` | ne | vlastní text tlačítka u kroku na čtení (výchozí Next, u poslední karty Finish) |
| `eye` | ano | oči Hoppyho: `?` `•` `*` `!` `+` `#` `^` `$` `\|` |

#### steps: zastávky

Kroky jdou za sebou. Mezi dvěma kroky ve stejné scéně tour přehraje časovou osu scény od `tc` k dalšímu `tc` (rychlost 0,9) a kamera se přesune.

| Pole | Povinné | Význam |
|---|---|---|
| `g` | ano | index skupiny (karty) |
| `h` | u kliku | kolikátý klik ve skupině (0, 1, 2…), vybírá text z `hints` |
| `sc` | ano | klíč scény ze `SCENES` |
| `tc` | ano | čas na ose scény (sekundy), kde tour zastaví a čeká |
| `cam` | ne | kamera: čas na kamerové ose scény (číslo), obdélník `{x, y, w}` nebo funkce `(win, doc) => obdélník` (např. `frameAround`). Výchozí = `tc` |
| `establish` | ne | `true`: nejdřív celá obrazovka appky, pak přiblížení. Dávat na první krok každé scény |
| `el` | ano | `(doc) => prvek`, který se zvýrazní. U kliku musí návštěvník kliknout právě do něj |
| `act` | ano | `'click'` (klik do appky) nebo `'read'` (tlačítko Next) |
| `near` | ne | `(doc) => větší prvek`, o kterém krok je. Karta stojí vždy hned u `el` (šipka ukazuje na něj) a z možných stran vybere tu, kde `near` nezakryje; když to nejde, zakryje ho |
| `dd` | ne | otevře dropdown scény: `{ id: 'ddVar', at: (doc) => kotva, align: 'right' }`. Dropdown je prvek `.tour-dd` s tímto id ve scéně |
| `exit` | u posledního kroku scény a cesty | čas, kam se scéna dohraje při odchodu (do jiné scény nebo na závěr) |

Karta se staví hned u zvýrazněného prvku: vpravo, když se nevejde nebo by zakryla `near`, tak vlevo, pod nebo nad (od 22. 11. 2026, dřív stála u `near` a šipka mířila mimo). Na telefonu je vždy pod oknem.

`establish` nedávat na první krok cesty, když kamera v tom čase už ukazuje celou obrazovku: rám jinak drží obrazovku 1,1 s a zoomuje 1,3 s a první karta naběhne pozdě.

### Jak najít časy (tc, cam, exit)

Časy jsou na ose scény (sekundy od začátku její animace, viz `frame(t)` a `track([...])` ve `scenes/<scéna>.js`). Scéna jde otevřít samostatně v čase t: `dist/<tour>/scenes/sets.html?nocap&t=3.45`. Postup:
1. V JS scény najít, kdy se prvek objeví a kdy na něj klikne kurzor videa (`clicks = [...]`). Tour má zastavit těsně před tím klikem.
2. Zkusit `?nocap&t=<čas>` a podívat se (screenshot), jestli je prvek vidět a v klidu.
3. Po buildu pustit test a projít kontaktní archy.

## Texty

- Anglicky, krátce, konkrétní čísla a produkty z dat scény (Canon EOS 2000D, 312 products, €679.60).
- Bez em dashes (build je odmítne), Google Merchant Center celým jménem (GMC build odmítne).
- Nadpis karty bez „Step 1“ a bez nadpisů nad nadpisem. Pořadí ukazuje stepper.
- Nápověda začíná slovesem: Click…, Pick…, Open…, Switch…, Send…
