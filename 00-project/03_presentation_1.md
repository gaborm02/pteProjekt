---
project_outline: "[[00-project/01-project-outline]]"
---

<!-- @slide Cím -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
<!-- @gap 10 -->
# Alacsony költségű headless CMS és statikus weboldalgenerátor

<!-- @gap 6 -->
<!-- @color gray -->
Szerző: Mándity Gábor  
Neptun: F0I4OY  
Témavezető: Laborci Gergely  
Projektazonosító: 2026-LG-03  

---
<!-- @slide Probléma és kutatási kérdés -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
## _Probléma és kutatási kérdés_

<!-- @gap 3 -->
<!-- @color gray -->
- **Kis szervezet igénye:** bemutatkozó oldal, szerkeszthető aloldalak, blog, egyszerű admin felület.
- **Hagyományos CMS ára:** folyamatosan futó alkalmazásszerver és külön adatbázis, magas állandó RAM/CPU-igény, karbantartás, nagyobb támadási felület.

<!-- @gap 4 -->
> **Központi kérdés:** Mely architektúra biztosítja a legkisebb folyamatos RAM- és CPU-igényt egy kis szervezet CMS-éhez, ha a publikus oldal és az admin felület is tisztán statikus?

---
<!-- @slide A projekt ötlete -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _A projekt ötlete_

<!-- @gap 4 -->
<!-- @color gray -->
1. A szerkesztő statikus admin felületen dolgozik (0 szerver RAM/CPU).
2. Egyetlen kis lábnyomú backend tárolja az adatot, fájlokat és felhasználókat.
3. A „Publikálás” gomb eseményvezérelt buildet indít.
4. A build a publikált tartalomból, becsomagolt fájlokból és külső blogból statikus oldalt készít.
5. A látogató kizárólag statikus fájlokat kap (0 szerver RAM/CPU).

<!-- @gap 2 -->
<!-- @align center -->
<!-- @scale 85% -->
```text
statikus admin → kis backend → build → statikus weboldal
                                 ↑
                             külső blog
```

---
<!-- @slide Célfelhasználók -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
## _Célfelhasználók_

<!-- @gap 3 -->
<!-- @color gray -->
<!-- @scale 85% -->
| Szerep | Mit szeretne? |
| --- | --- |
| Szerkesztő | Kódolás nélkül frissíteni az oldalt. |
| Adminisztrátor | Felhasználókat és beállításokat kezelni. |
| Telepítő | Minimális erőforrással, olcsón üzemeltetni. |
| Látogató | Gyors, megbízható oldalt látni. |

<!-- @gap 2 -->
##### *___A látogatónak nincs fiókja, nem látja a piszkozatokat.___*

---
<!-- @slide Kutatási fókusz -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _Kutatási fókusz és összehasonlítás_

<!-- @gap 3 -->
<!-- @color gray -->
<!-- @scale 80% -->
| Vizsgált terület | Összehasonlított változatok |
| --- | --- |
| Backend és hitelesítés | PocketBase vs. Firebase vs. Git-alapú CMS |
| Hostingmegközelítés | Mikropéldány vs. VPS vs. PaaS; GitHub vs. CF Pages |
| Értékelési szempontok | RAM/CPU, költség, korlátok, tulajdonjog, biztonság |
| Validáció (2. félév) | Súlyozott döntési mátrix + Docker benchmark |

---
<!-- @slide Tervezett hatókör -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
## _Tervezett hatókör_

<!-- @gap 5 -->
<!-- @color gray -->
- Backend- és hosting-összehasonlítás, súlyozott döntés, erőforrás-mérés
- Meghívásos regisztráció, belépés, két szerepkör (admin, szerkesztő)
- Oldalak, strukturált rekordok, fájlok kezelése
- Statikus admin felület és egyedi SvelteKit sablon
- Külső blog beépítése és fájlok becsomagolása buildkor
- Publikálás egy gombbal, csak a publikált tartalom kerül ki
- Validáció és hibakezelés (tartalom, fájl, build)

---
<!-- @slide Nem része és bővítések -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _Nem része / lehetséges bővítések_

<!-- @gap 5 -->
<!-- @color gray -->
- **Nem része az MVP-nek**
  - nyilvános önregisztráció, közös valós idejű szerkesztés
  - blogbejegyzések tárolása és szerkesztése a CMS-ben
  - futó alkalmazásszerver a weboldalhoz vagy az adminhoz
- **Lehetséges bővítések**
  - második sablon (Vue), sitemap, saját RSS
  - piszkozat-előnézet, időzített publikálás
  - több weboldal egy példányból

---
<!-- @slide Felhasználói utak -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
## _Kezdeti felhasználói utak_

<!-- @gap 3 -->
```mermaid
flowchart LR
  A[Belépés] --> B[Oldal szerkesztése]
  B --> C[Fájl feltöltése]
  C --> D[Mentés]
  D --> E[Publikálás]
  E --> F[Build]
  F --> G[Élő oldal]
  F -. hiba .-> H[Sikertelen]
```

<!-- @gap 3 -->
<!-- @color gray -->
<!-- @scale 85% -->
- **Szerkesztő:** belépés → tartalom és fájl → publikálás → élő oldal
- **Látogató:** statikus oldalak → bloglista → átlépés a külső bloghoz
- **Telepítő:** mikropéldány backend → titkok → első admin → első build

---
<!-- @slide Következő lépések -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
## _Következő lépések_

<!-- @gap 4 -->
<!-- @color gray -->
- A backend- és hosting-megközelítések részletes összehasonlítása
- Súlyozott döntési mátrix és a választás indoklása
- Adatmodell, tartalom-szerződés és wireframe-ek véglegesítése
- A 2. féléves erőforrás-benchmark megtervezése

---
<!-- @slide Köszönöm -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
<!-- @gap 17 -->
<!-- @align center -->
# Köszönöm a figyelmet!

<!-- @color gray -->
<!-- @align center -->
Kérdések, észrevételek?