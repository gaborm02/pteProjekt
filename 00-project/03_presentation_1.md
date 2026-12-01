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
<!-- @slide Probléma -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
## _Probléma_

<!-- @gap 4 -->
<!-- @color gray -->
#### ___Egy kis szervezet weboldala___  
- Kell neki
  - bemutatkozó oldal és szerkeszthető tartalom
  - blog
  - egyszerű admin felület
- A hagyományos CMS
  - folyamatosan futó szerver és adatbázis
  - állandó költség
  - karbantartás és frissítés
  - nagyobb támadási felület

---
<!-- @slide Központi kérdés -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
<!-- @gap 6 -->
## _Központi kérdés_

<!-- @gap 6 -->
<!-- @color gray -->
> Mi marad egy CMS-ből, ha csak az adatot és a belépést kell üzemeltetni, minden más pedig statikus?

---
<!-- @slide A projekt ötlete -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _A projekt ötlete_

<!-- @gap 4 -->
<!-- @color gray -->
1. A szerkesztő statikus admin felületen dolgozik.
2. Egy kis backend tárolja az adatot, a fájlokat és a felhasználókat.
3. A „Publikálás” gomb automatikus buildet indít.
4. A build a publikált tartalomból, a hivatkozott fájlokból és egy külső blogból statikus oldalt készít.
5. A látogató csak statikus fájlokat kap.

<!-- @gap 2 -->
<!-- @align center -->
<!-- @scale 85% -->
```text
admin felület → backend → build → statikus weboldal
                            ↑
                        külső blog
```

---
<!-- @slide Célfelhasználók -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
## _Célfelhasználók_

<!-- @gap 4 -->
<!-- @color gray -->
| Szerep         | Mit szeretne?                                  |
| -------------- | ---------------------------------------------- |
| Szerkesztő     | Kódolás nélkül frissíteni az oldalt.           |
| Adminisztrátor | Felhasználókat és beállításokat kezelni.       |
| Telepítő       | Olcsón, karbantartás nélkül üzemeltetni.       |
| Látogató       | Gyors, megbízható oldalt látni.                |

##### *___A látogatónak nincs fiókja, nem látja a piszkozatokat.___*

---
<!-- @slide Tervezett hatókör -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
## _Tervezett hatókör_

<!-- @gap 7 -->
<!-- @color gray -->
- Meghívásos regisztráció, belépés, két szerepkör
- Oldalak, strukturált rekordok, fájlok
- Statikus admin felület
- Egyedi SvelteKit sablon
- Külső blog beépítése és fájlok becsomagolása buildkor
- Publikálás egy gombbal, csak a publikált tartalom kerül ki
- Hibakezelés: validáció, fájlműveletek, build

---
<!-- @slide Kutatási rész -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _Kutatási rész_

<!-- @gap 6 -->
<!-- @color gray -->
| Vizsgálat                  | Összehasonlítás                      |
| -------------------------- | ------------------------------------ |
| Backend és hitelesítés     | PocketBase vs. Firebase vs. Git-alapú |
| Szempontok                 | Költség, korlátok, tulajdonjog, biztonság |
| Build indítása             | Hook vs. ütemezett vs. kézi          |

---
<!-- @slide Lehetséges bővítések -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _Nem része / bővítések_

<!-- @gap 7 -->
<!-- @color gray -->
- Nem része
  - nyilvános önregisztráció
  - közös, valós idejű szerkesztés
  - blogbejegyzések tárolása és szerkesztése
  - futó szerver a weboldalhoz
- Lehetséges bővítés
  - második sablon, sitemap, RSS
  - piszkozat-előnézet, időzített publikálás
  - több weboldal egy példányból

---
<!-- @slide Felhasználói utak -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
## _Felhasználói utak_

<!-- @gap 15 -->
```mermaid
flowchart LR
  A[Belépés] --> B[Oldal szerkesztése]
  B --> C[Fájl feltöltése]
  C --> D[Mentés]
  D --> E[Publikálás]
  E --> F[Build]
  F --> G[Élő oldal]
  F -. hiba .-> H[Állapot: sikertelen]
```

---
<!-- @slide Fő utak -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _A három fő út_

<!-- @gap 4 -->
<!-- @color gray -->
**1. Szerkesztő publikál**  
Belépés → oldal és fájl → publikálás → élő oldal

<!-- @gap 3 -->
**2. Látogató böngész**  
Oldalak → blogbejegyzések → átlépés az eredeti bloghoz

<!-- @gap 3 -->
**3. Telepítő üzembe helyez**  
Backend → titkok → első adminisztrátor → első build

---
<!-- @slide Következő lépések -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
## _Következő lépések_

<!-- @gap 4 -->
<!-- @color gray -->
- A backend-megközelítések összehasonlítása és költségelemzés
- Adatmodell és tartalom-szerződés véglegesítése
- Teljes wireframe-készlet elkészítése
- Hosting és telepítési terv rögzítése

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