# Voetanatomie

Interactieve 3D-voetanatomie (Nederlands) voor uitleg aan klanten: botten, spieren en pezen aantikken, beweging van enkel, hiel en grote teen, en alle namen in het Nederlands en Latijn.

Open `index.html` via GitHub Pages. Bovenaan kiest u tussen twee weergaven:

- **Anatomie** (`anatomie.html`, model `foot.b64.txt`, banden `banden.json`): onderdelen en banden aantikken, klachten, zool en schoen, loopanimatie.
- **Bewegende voet** (`beweging.html`, model `foot_rig.b64.txt`): voet met gewrichten, vervormende spieren en huid die over de grond rolt.

De pagina laadt three.js van cdn.jsdelivr.net. De tweede weergave laadt pas als u die kiest.

## Bronvermelding

Banden, bandlussen en peesplaat: Z-Anatomy (Kervyn, Zielinski) en BodyParts3D, via [lucgrn3/anatomy-models](https://github.com/lucgrn3/anatomy-models), licentie CC BY-SA 4.0. De banden zijn op de botten van dit model gepast (afwijking ongeveer 1 mm). De Nederlandse namen zijn vertaald en niet klinisch gecontroleerd. Omdat CC BY-SA geldt, moet een bewerkte versie van `banden.json` onder dezelfde licentie worden gedeeld.

Anatomiegegevens: BodyParts3D, © The Database Center for Life Science, licentie CC BY 4.0 (Mitsuhashi et al., 2009). Vereenvoudigd door het open project Human Atlas (MIT-licentie). Bewerkt: een voet gekozen, in onderdelen verdeeld en boven de enkel bijgesneden. De peesplaat is schematisch toegevoegd. In de bewegende voet zijn de botten van een skelet met gewrichten voorzien, is het kuitbeen opnieuw gesloten opgebouwd en is de huid berekend (geen scan van een echte voet); de gewrichtshoeken zijn schematisch.

Algemene uitleg, geen diagnose.

## Heel been

De pagina `been.html` toont het hele rechterbeen uit het **Open3DModel** (onderste ledemaat) van het Open3D-project (Jan Kooloos, RadboudUMC; Eungyeol Lee, LUMC; en anderen), gebaseerd op BodyParts3D en Z-Anatomy, licentie **CC BY-SA 4.0**. Het model is gebruikt via het open project `kadinelbak/anatomyeducation` (assets/source/open3dmodel). Bewerkt: minder driehoeken, wervelkolom en ruggenmerg weggelaten, kleuren per groep, meshopt-compressie. Dit bewerkte model (`been.b64.txt`) valt onder dezelfde licentie. De Nederlandse namen zijn door Claude vertaald en niet klinisch gecontroleerd.

## Zenuwen en bloedvaten (Voet-pagina)

`vaten.json` bevat de zenuwen, slagaders en aders van de voet en het onderbeen (tot 320 mm boven de zool), uit het **Open3DModel** (Open3D project; Jan Kooloos, RadboudUMC; Eungyeol Lee, LUMC; en anderen), gebaseerd op BodyParts3D en Z-Anatomy, licentie **CC BY-SA 4.0**. Bewerkt: vereenvoudigd, op de botten van dit model gepast (afwijking ongeveer 1,5 mm) en afgesneden. Dit bewerkte bestand valt onder dezelfde licentie. Namen deels door Claude vertaald, niet klinisch gecontroleerd.
