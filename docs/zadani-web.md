# Zadání: interaktivní Product Tour na homepage dotidot.io

Na homepage chceme místo Storylane dema vložit naši interaktivní Product Tour. Je to statická složka, která se vloží přes iframe. Nepotřebuje žádný server ani knihovny.

- Repo: https://github.com/ikabittner/dotidot-tours (větev `main`)
- Podrobný návod: `docs/embed.md`

## 1. Sestavení

Stačí Python 3, nic dalšího se instalovat nemusí:

```bash
python3 tools/build.py homepage-v2
```

Výsledek je ve složce `dist/homepage-v2/`.

## 2. Soubory na web

Celou složku `dist/homepage-v2/` zkopíruj do repa webu jako `public/tours/homepage-v2/`. Tour pak poběží na `https://dotidot.io/tours/homepage-v2/`.

## 3. Komponenta

Vytvoř komponentu `src/components/ProductTour.astro` podle snippetu v `docs/embed.md` (část „Astro web“): iframe s `?embed` a listener na zprávy z tour.

Listener vezmi přesně ze snippetu. Kromě výšky iframe totiž rozšiřuje do stran, aby maskot Hoppy mohl přesahovat přes okraj fialového bloku na web.

## 4. Umístění

Na homepage vlož:

```astro
<ProductTour id="homepage-v2" />
```

mezi sekce „One loop. Four steps.“ a „AI and automation do the work“. Pokud tam je Storylane demo, nahraď ho.

## 5. Na co dát pozor

- Sekce s tour potřebuje po stranách aspoň 31 px volného místa, jinak se objeví vodorovný posuvník. Případně stačí dát `overflow-x: clip` na `html`.
- Stránka musí mít `color-scheme: light`, jinak iframe nebude průhledný.
- Tour se sama rozjede, jakmile na ni návštěvník doskroluje. To je záměr, nevypínat.

## 6. Měření (GA4)

Tour posílá události `start`, `autoplay_start`, `autoplay_turn`, `takeover`, `pause` a `end`.

Hotový listener, který je přepošle do `dataLayer`, je v `docs/embed.md` v části „Události z tour“. Přidej ho vedle listeneru na výšku. Do GTM pak stačí jeden trigger Custom Event s regexem `^tour_`.

## 7. Kontrola

- [ ] Desktop i telefon: tour má správnou výšku, pod ní nezůstává prázdné místo a obsah nepřekrývá.
- [ ] Hoppy v levém dolním rohu přesahuje přes fialový blok a není oříznutý.
- [ ] Fialový blok lícuje s obsahem stránky.
- [ ] Na stránce není vodorovný posuvník.
- [ ] Tour se po doskrolování sama rozjede a klik do ní předá ovládání návštěvníkovi.

Lokálně se dá vložení vyzkoušet po buildu takto:

```bash
python3 -m http.server -d dist 8000
```

Pak otevřít `http://localhost:8000/_embed.html?tour=homepage-v2`.
