# Garáž — osobní web o autech

Statický web bez buildu: jeden `index.html` (HTML + CSS + JS v jednom souboru), složky `img/` (fotky JPG) a `vid/` (klipy MP4 + náhled JPG se stejným názvem), `favicon.png`, `apple-touch-icon.png`.
S uživatelem mluv česky. Chce, abys věci rovnou dělal a zbytečně se neptal.

## Co web dělá
- Vodorovný „deck“: úvodní obrazovka + jedna celá obrazovka na značku, přepíná se do strany (šipky dole, kolečko, klávesy ←/→, záložky nahoře). Neroluje se shora dolů.
- Pořadí značek: Lamborghini, Porsche, Bugatti, Ferrari, Koenigsegg, BMW M, Mercedes-AMG, Audi Sport, McLaren, Aston Martin.
- Úvod: nadpis vlevo, vpravo glóbus z teček (canvas `#globe`, pole `FAB` = továrny ve stejném pořadí jako `B`), najetí na dlaždici značky ho otočí. Písma Clash Display + Satoshi (Fontshare), karty `.sp` se světlem za myší, název značky blur-in po písmenkách (`split()`).
- Na obrazovce značky: vlevo reklamní „spot“ na výšku (styl TikTok/Stories, střídá fotky a textové karty), vpravo tři záložky: Hlavní hvězda / Nejlepší modely / Vyfotil jsem já.
- Modely se samy střídají po 6 s. Model bez vlastní fotky ukazuje animovanou scénu: noční silnice, blížící se světla, výkon, otáčkoměr a tachometr (štítek „Animace“, funkce `scene()`). Model s fotkou/videem ukáže po 3,5 s jako druhou vlnu stejnou scénu (cyklus pak 9,5 s). Prázdná záložka „Vyfotil jsem já“ ukazuje scénu hlavní hvězdy.

## Kde jsou data
Vše je v poli `const B=[...]` ve skriptu v `index.html`. Jedna značka:
- `id, name, place, c` (barva značky), `claim`
- `h` (hlavní hvězda), `p` (odstavce), `specs` ([[hodnota, popisek], ...])
- `slides`: [[obrázek nebo null, text, podtitul]] — `null` = animovaná textová karta
- `end`: [název, podtitul] poslední karty spotu
- `models`: [[název, popis, [[hodnota, popisek] x3], obrázek?]] — obrázek je název souboru v `img/` bez přípony, `'@nazev'` = video z `vid/`
- `mine`: [[obrázek, popisek, kde/kdy]] — vlastní fotky; `clips`: [[video, popisek]]

## Pravidla obsahu
- Fotky a videa na webu jsou jen uživatelovy vlastní (z knihovny Fotek). Cizí záběry z Instagramu/TikToku/webu nestahovat ani nevkládat. Výjimka jen pro soubory, které uživatel sám uloží do složky a má k nim souhlas autora; u nich uvést autora.
- Videa vytvořená AI označit na webu štítkem „AI záběr“.
- Auta nejsou uživatelova (svezl se v nich nebo je fotil) — nepsat „moje auto“.
- Na fotkách jsou čitelné SPZ a lidé v pozadí; před veřejným sdílením nabídnout rozmazání.
- Technická čísla jsou kromě Porsche 911 G Series z paměti a neověřená. Odhadnuté popisky fotek: F12berlinetta, 488 Spider, 300 SLR Uhlenhaut Coupé, zelené Audi RS 3, Aston Martin Vanquish (2012).

## Zdroje na Macu
- Projekt: `~/Pictures/Auta web/web/` (pracovní náhledy v `~/Pictures/Auta web/nahledy/`, lze smazat).
- Knihovna Fotek: `~/Pictures/Photos Library.photoslibrary`. Fotky aut se dají najít přes `database/search/leo.sqlite` (štítky scén jako sportovní auto, supersport, veterán) spárované s `ZASSET` v `database/Photos.sqlite` podle UUID. Pracuj na kopii databáze, ne na originálu.
- HEIC originály převádět přes `sips -s format jpeg` (macOS). Fotky pro web zmenšit na max 1600 px, JPEG kvalita ~80.
- Videa z Lamborghini a BMW M4 jsou jen na iCloudu (nestažená); uživatel je musí vyexportovat z aplikace Fotky.
- Klipy pro web: H.264, výška 960 px, 30 fps, bez zvuku, `-crf 27 -preset veryfast -movflags +faststart`, k tomu náhled JPG.

## Nasazení
Repozitář: `dv7kjkk6kd-star/garaz`
- GitHub Pages, samostatný veřejný repozitář `garaz` (účet `dv7kjkk6kd-star`) → `https://dv7kjkk6kd-star.github.io/garaz/`.
- Repozitář `1` (web „Kompas klidu“) NIKDY neměnit.
- Starý repozitář `auta` měl soubory naplocho v kořeni (proto nešly fotky); nahrazen repozitářem `garaz`.

## Rozpracované / další kroky
1. ~~Opravit fotky na GitHub Pages~~ hotovo (repozitář `garaz`).
2. ~~Animované budíky~~ hotovo: model bez fotky = scéna (silnice, blížící se světla, otáčkoměr s řazením, tachometr na vmax), funkce `dial()`.
3. Až uživatel dodá AI klipy (`znacka-model-cislo.mp4`, např. `bmw-m5cs-1.mp4`) do `~/Pictures/Auta web/`, sestříhat je a dosadit ke správným modelům místo ukazatelů.
4. Uživatel chce celkově „filmovější“ vzhled: auto vyjíždějící proti divákovi, budíky, rychlé střihy jako reklama výrobce.
5. Uživatel nechce nic platit (AI videa jen přes denní kredity zdarma, např. Kling, Google Flow).

## Odkazy
- Náhled stránky (claude.ai artefakt): https://claude.ai/artifact/JQtiFaRPDnghnWaAN66BR2
- Skript promptů pro AI videa (Lamborghini, Ferrari, BMW): https://claude.ai/artifact/EXk2dPQH89DJbZ7QEuUPRR
