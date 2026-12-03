---
name: Mándity Gábor
neptun: F0I4OY
id: 2026-LG-03
github: https://github.com/gaborm02/pteProjekt
---
# Alacsony költségű headless CMS és statikus weboldalgenerátor

Egy kisebb szervezetnek általában bemutatkozó oldalra, néhány szerkeszthető aloldalra és blogra van szüksége. A hagyományos, monolitikus CMS-ek ehhez folyamatosan futó alkalmazásszervert, külön adatbázist és állandó karbantartást igényelnek, ami feleslegesen magas állandó RAM- és CPU-terhelést, üzemeltetési költséget és nagyobb támadási felületet jelent. A projekt egy kutatás- és mérésalapú, alacsony erőforrás-igényű headless CMS és statikus weboldalgenerátor: a rendszerben kizárólag a kis lábnyomú adat-, fájl- és hitelesítési backend fut folyamatosan, míg a publikus weboldal és az adminisztrációs felület is teljes egészében statikus kimenetként, alkalmazásszerver nélkül működik.

A projekt hangsúlyos kutatási része összehasonlítja a szóba jövő adattárolási, hitelesítési, fájltárolási és hostingmegközelítéseket (PocketBase, Firebase, Git-alapú CMS; illetve mikropéldányos és statikus hosztok) erőforrás-igény (RAM/CPU), költség, ingyenes korlátok, adattulajdonjog, telepítési ráfordítás, hitelesítési biztonság és várható terhelés mentén, majd súlyozott döntési mátrixszal és a 2. félévben elvégzett erőforrás-mérésekkel indokolja a választott architektúrát. A szerkesztő statikusan kiszolgált admin felületen kezeli a tartalmat, a publikálás pedig GitHub Actions buildet indít, amely a publikált tartalomból, a becsomagolt fájlokból és egy külső blog (Substack vagy Medium) feedjéből SvelteKit sablonnal statikus weboldalt generál, és GitHub Pagesre telepíti.

## Célok

- **Elsődleges cél:** Erőforrás-hatékony, verziókezelt headless CMS és statikus weboldalgenerátor kutatása, összehasonlító értékelése és működő megvalósítása, objektív adatokkal és mérésekkel alátámasztott technológiai döntésekkel.
- **Célfelhasználók / érintettek:** Kisebb szervezetek (egyesületek, kisvállalkozások) szerkesztői és adminisztrátorai, a rendszert telepítő webfejlesztők, valamint a generált oldal látogatói. Érintett még a témavezető és az értékelők.
- **Mérhető sikerkritériumok:**
  - A kutatás legalább három backend-megközelítést (PocketBase, Firebase, Git-alapú) és a kapcsolódó hostingopciókat értékeli a kiírás hat szempontja és az erőforrás-igény mentén, hivatalos, dátummal ellátott adatokkal, súlyozott döntési mátrixszal és részletes indoklással.
  - A backend folyamatos futás közben szigorú erőforrás-korláton belül marad: üresjáratban **100 MB alatti RAM**, terhelés alatt **200 MB alatti RAM** (256 MB konténer-limit mellett), **1% alatti üresjárati CPU-terhelés**, összehasonlító benchmarkkal igazolva a 2. félévben.
  - A publikus kimenet (a hivatkozott médiafájlokkal együtt) és az admin felület alkalmazásszerver nélkül, **0 állandó szerveroldali RAM/CPU-igénnyel**, statikusan kiszolgálható; a havi üzemeltetési költség 0 EUR/hó (tartalék mikropéldány esetén legfeljebb 5 EUR/hó).
  - A szerkesztő bejelentkezhet, oldalt hozhat létre, módosíthat és törölhet, fájlt tölthet fel és használhat a tartalomban, majd publikálhat; a teljes folyamat automatizált végponttól végpontig tesztelt.
  - A publikus kimenetben 0 piszkozat tartalom szerepel (automatikus teszt a generált kimeneten).
  - A publikálástól az élő oldal frissüléséig legfeljebb 5 perc telik el mintatartalommal.
  - A kimenetben és a repóban 0 titok található (secret scanning a CI-ban).
  - A mintaoldal Lighthouse (mobil) Performance és Accessibility pontszáma legalább 90.
- **Korlátok:** TypeScript az alkalmazás teljes egészében; SvelteKit (vagy Vue) az egyedi sablonokhoz és a publikus oldalhoz; alacsony erőforrás-igényű, ingyenes, alacsony költségű vagy saját üzemeltetésű backend; titkos kulcsok és emelt jogosultságú adatok nem kerülhetnek a generált klienskódba vagy a repóba; a külső blogbejegyzéseket a CMS nem tárolja és nem szerkeszti.

## Hatókör

### Benne van a hatókörben

- Kutatási összehasonlítás (PocketBase, Firebase, Git-alapú CMS; backend- és statikus hostingopciók), súlyozott döntési mátrix, az architektúra indoklása, valamint a 2. félévben összehasonlító erőforrás-mérés (benchmark).
- Felhasználói regisztráció (adminisztrátor által kezdeményezett, meghívásos regisztráció első belépéses jelszóbeállítással), hitelesítés és szerepkörök (adminisztrátor, szerkesztő) az admin felülethez.
- Weboldalak (site), oldalak, strukturált tartalmi rekordok és feltöltött fájlok kezelése; az oldalak metaadatokkal, slugokkal, publikációs állapottal és szerkeszthető blokkokkal.
- Headless tartalom-API és megosztott, típusos tartalom-szerződés a tartalomkezelés és a megjelenítés között.
- Statikusan generált és kiszolgált admin felület (GitHub Pages).
- Legalább egy SvelteKit alapú egyedi publikus sablon.
- Külső blog RSS/Atom feedjének build idejű beépítése, titok nélkül.
- A publikált tartalomban hivatkozott fájlok build idejű letöltése és becsomagolása a statikus kimenetbe.
- Statikus oldalgenerálás, GitHub Actions alapú publikálás, GitHub Pages telepítés.
- Validáció és hibakezelés érvénytelen tartalomra, sikertelen fájlműveletre és buildhibára.

### Nincs benne a hatókörben

- Nyilvános önregisztráció az admin felületre.
- Valós idejű, kollaboratív szerkesztés.
- A külső blogbejegyzések szerkesztése vagy tárolása a CMS-ben.
- Folyamatosan futó alkalmazásszerver a publikus oldal vagy az admin felület kiszolgálásához.
- Webáruház, hozzászólások, látogatói fiókok.

## Jegyzetek

A projekt két egymásra épülő pillére a **technológiai kutatás és erőforrás-elemzés**, valamint a **2. féléves MVP megvalósítása** (bejelentkezés és két szerepkör, oldalak, rekordok és fájlok kezelése, egy SvelteKit sablon, blogintegráció, publikálás gombbal indított automatikus build a hivatkozott fájlok becsomagolásával, és csak publikált tartalom megjelenítése). Az adatmodell minden tartalmat weboldalhoz köt, de az első verzió egy weboldalt épít és telepít.

Lehetséges bővítés: második sablon (pl. Vue), sitemap és saját RSS-feed, piszkozat-előnézet, időzített publikálás, tartalomverziók, több weboldal egy példányból, keresés. Ezek csak a kutatási mérések és az alapfolyamat megbízható működése után kerülnek sorra.

A szolgáltatók (Oracle Cloud, GitHub, Firebase, Substack, Medium) feltételei és ingyenes csomagjai változhatnak, ezért a kutatásban rögzített adatokat hivatalos forrással és dátummal látom el.