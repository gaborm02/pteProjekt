---
name: Mándity Gábor
neptun: F0I4OY
id: 2026-LG-03
github: https://github.com/gaborm02/pteProjekt
---
# Alacsony költségű headless CMS és statikus weboldalgenerátor

Egy kisebb szervezetnek általában bemutatkozó oldalra, néhány szerkeszthető aloldalra és blogra van szüksége. A hagyományos, monolitikus CMS-ek ehhez folyamatosan futó szervert, adatbázist és rendszeres karbantartást igényelnek, ami állandó költség és állandó támadási felület. A projekt egy alacsony költségű headless CMS, amelyben csak az adat- és hitelesítési backend fut folyamatosan, minden más statikus. A szerkesztő egy statikusan kiszolgált admin felületen kezeli az oldalakat, a strukturált rekordokat és a fájlokat, majd egy gombbal publikál. A publikálás GitHub Actions alapú buildet indít, amely a publikált tartalomból, a hivatkozott fájlokból és egy külső blog (Substack vagy Medium) feedjéből SvelteKit sablonnal statikus weboldalt generál, és GitHub Pagesre telepíti. A projekt kutatást is tartalmaz: a backend-, hitelesítési, fájltárolási és hostingmegközelítéseket (PocketBase, Firebase, Git-alapú) költség, ingyenes korlátok, adat-tulajdonjog, telepítési ráfordítás, hitelesítési biztonság és terhelés szerint hasonlítom össze, és a választást indokolom. A projekt végére a szerkesztő bejelentkezhet, oldalt és fájlt kezelhet, publikálhat, és a generált statikus oldal alkalmazásszerver nélkül, a backend leállása esetén is kiszolgálható.

## Célok

- **Elsődleges cél:** Működő, verziókezelt, alacsony költségű headless CMS és statikus weboldalgenerátor elkészítése, dokumentált technológiai döntésekkel.
- **Célfelhasználók / érintettek:** Kisebb szervezetek (egyesületek, kisvállalkozások) szerkesztői és adminisztrátorai, a rendszert telepítő webfejlesztők, valamint a generált oldal látogatói. Érintett még a témavezető és az értékelők.
- **Mérhető sikerkritériumok:**
  - A szerkesztő bejelentkezhet, oldalt hozhat létre, módosíthat és törölhet, fájlt tölthet fel és használhat a tartalomban, majd publikálhat; a teljes folyamat automatizált végponttól végpontig tesztelt.
  - A publikus kimenetben 0 piszkozat tartalom szerepel (automatikus teszt a generált kimeneten).
  - A publikálástól az élő oldal frissüléséig legfeljebb 5 perc telik el mintatartalommal.
  - A publikus kimenet (a hivatkozott médiafájlokkal együtt) és az admin felület alkalmazásszerver nélkül, statikusan kiszolgálható; a backend az egyetlen folyamatosan futó komponens.
  - A kimenetben és a repóban 0 titok található (secret scanning a CI-ban).
  - A backend üresjáratban 100 MB alatti RAM-ot használ, és a havi üzemeltetési költség 0 EUR/hó (Oracle Cloud Always Free + GitHub ingyenes csomag; tartalék megoldásként legfeljebb 5 EUR/hó kis VPS).
  - A mintaoldal Lighthouse (mobil) Performance és Accessibility pontszáma legalább 90.
  - Az összehasonlítás legalább két megközelítést vizsgál a kiírás hat szempontja szerint, hivatalos, dátummal ellátott adatokkal, és az architektúra indokolt.
- **Korlátok:** TypeScript az alkalmazás teljes egészében; SvelteKit (vagy Vue) az egyedi sablonokhoz és a publikus oldalhoz; ingyenes, alacsony költségű vagy saját üzemeltetésű backend; titkos kulcsok és emelt jogosultságú adatok nem kerülhetnek a generált klienskódba vagy a repóba; a külső blogbejegyzéseket a CMS nem tárolja és nem szerkeszti.

## Hatókör

### Benne van a hatókörben

- Felhasználói regisztráció (adminisztrátor által kezdeményezett, meghívásos regisztráció első belépéses jelszóbeállítással), hitelesítés és szerepkörök (adminisztrátor, szerkesztő) az admin felülethez.
- Weboldalak (site), oldalak, strukturált tartalmi rekordok és feltöltött fájlok kezelése; az oldalak metaadatokkal, slugokkal, publikációs állapottal és szerkeszthető blokkokkal.
- Headless tartalom-API és megosztott, típusos tartalom-szerződés a tartalomkezelés és a megjelenítés között.
- Statikusan generált és kiszolgált admin felület (GitHub Pages).
- Legalább egy SvelteKit alapú egyedi publikus sablon.
- Külső blog RSS/Atom feedjének build idejű beépítése, titok nélkül.
- A publikált tartalomban hivatkozott fájlok build idejű letöltése és becsomagolása a statikus kimenetbe.
- Statikus oldalgenerálás, GitHub Actions alapú publikálás, GitHub Pages telepítés.
- Validáció és hibakezelés érvénytelen tartalomra, sikertelen fájlműveletre és buildhibára.
- Kutatási összehasonlítás és az architektúra indoklása.

### Nincs benne a hatókörben

- Nyilvános önregisztráció az admin felületre.
- Valós idejű, kollaboratív szerkesztés.
- A külső blogbejegyzések szerkesztése vagy tárolása a CMS-ben.
- Folyamatosan futó alkalmazásszerver a publikus oldal vagy az admin felület kiszolgálásához.
- Webáruház, hozzászólások, látogatói fiókok.

## Jegyzetek

A 2. féléves MVP: bejelentkezés és két szerepkör, oldalak, rekordok és fájlok kezelése, egy SvelteKit sablon, blogintegráció, publikálás gombbal indított automatikus build (a hivatkozott fájlok becsomagolásával), és a csak publikált tartalom megjelenítése. Az adatmodell minden tartalmat weboldalhoz köt, de az első verzió egy weboldalt épít és telepít.

Lehetséges bővítés: második sablon (pl. Vue), sitemap és saját RSS-feed, piszkozat-előnézet, időzített publikálás, tartalomverziók, több weboldal egy példányból, keresés. Ezek csak az alapfolyamat megbízható működése után kerülnek sorra.

A szolgáltatók (Oracle Cloud, GitHub, Firebase, Substack, Medium) feltételei és ingyenes csomagjai változhatnak, ezért a kutatásban rögzített adatokat hivatalos forrással és dátummal látom el.