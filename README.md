# Tuli — produktová stránka s 3D medvídkem

Jednostránková prezentace plyšového medvídka Tuli. Při scrollování medvídek plynule mění polohu a natočení včetně jednoho backflipu s bočním náklonem; scroll se zastavuje na každé scéně. Výběr ze čtyř samostatných GLB modelů mění také barevné téma celé stránky. Odkazy „Poznat Tuliho“ vedou do samostatné retro hry Tuli Snake na `/hra.html`: medvídek sbírá med, roste a nesmí narazit do stěny ani do vlastního ocasu. Hra má ovládání klávesnicí i dotykovými tlačítky, ukládá nejlepší skóre v prohlížeči a nabízí výběr medvídka. Projekt používá Vue, Three.js a anime.js; modely jsou uložené lokálně v `public/models`.

## Spuštění

```sh
npm install
npm run dev
```

Produkční sestavení ověříš příkazem `npm run build`.

## Zdroje

- Vue: https://vuejs.org/
- Three.js: https://threejs.org/
- anime.js: https://animejs.com/
- „Teddy bear“ od Innerscene, licence CC0: https://www.innerscene.com/tools/library/3d-parts/teddy-bear-8cc03913
- „Brown Teddy Bear“, licence CC0: https://mint.gg/free-3d-models/brown-teddy-bear
- „Plush Teddy Bear White“, licence CC0: https://mint.gg/free-3d-models/plush-teddy-bear-white
- „Valentine Teddy Bear“, licence CC0: https://mint.gg/free-3d-models/valentine-teddy-bear
- Google Fonts (Montserrat): https://fonts.google.com/
