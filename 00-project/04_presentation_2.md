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
<!-- @slide A specifikáció összefoglalása -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
## _A specifikáció összefoglalása_

<!-- @gap 4 -->
<!-- @color gray -->
#### ___Cél: kis szervezet weboldala szerver nélkül, 0 EUR/hó___  
- Szereplők
  - látogató, szerkesztő, adminisztrátor, telepítő
- MVP
  - meghívásos regisztráció, belépés és két szerepkör
  - oldalak, rekordok, fájlok (build idejű becsomagolással)
  - egy SvelteKit sablon, blogintegráció (alapértelmezetten 10 elem)
  - publikálás gombbal, csak a publikált tartalom
- Nem része
  - nyilvános önregisztráció, közös szerkesztés, blogtárolás

---
<!-- @slide Fő felhasználói utak -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
## _Fő felhasználói utak_

<!-- @gap 15 -->
```mermaid
flowchart LR
  A[Belépés] --> B[Oldal szerkesztése]
  B --> C[Fájl feltöltése]
  C --> D[Mentés]
  D --> E[Publikálás]
  E --> F[Build]
  F --> G[Élő oldal]
  F -. hiba .-> H[Sikertelen állapot]
```

---
<!-- @slide Fő követelmények -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _Fő követelmények (MVP)_

<!-- @gap 2 -->
<!-- @color gray -->
<!-- @scale 75% -->
| Terület | Követelmény |
| --- | --- |
| Hitelesítés | Meghívásos regisztráció, belépés, 2 szerepkör |
| Tartalom | Oldalak, blokkok, slug, állapot, rekordok |
| Fájlok | Feltöltés, lista, törlés, build idejű csomagolás |
| Blog | RSS/Atom feed beépítése buildkor |
| Határ | Headless API és tartalom-szerződés |
| Generálás | SvelteKit sablon, statikus kimenet |
| Publikálás | Gomb, build, csak publikált tartalom |
| Hibakezelés | Validáció, fájlhiba, buildhiba |

---
<!-- @slide Mérhető kritériumok -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _Elfogadási kritériumok és mérés_

<!-- @gap 2 -->
<!-- @color gray -->
<!-- @scale 80% -->
| Terület | Mérés | Célérték |
| --- | --- | --- |
| Piszkozat | Jelölő szöveg a kimenetben | 0 találat |
| Titok | Secret scanning, kimenet | 0 találat |
| Publikálás | Gombnyomástól élő oldalig | ≤ 5 perc |
| Üzemeltetés | Üresjárati RAM / havi díj | < 100 MB / 0 EUR |
| Publikus oldal | Lighthouse (mobil) | ≥ 90 |
| Hibatűrés | Backend leállítása | Oldal + képek futnak |

---
<!-- @slide Megoldás -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
## _Kezdeti technikai javaslat_

<!-- @gap 8 -->
```mermaid
flowchart LR
  ED[Szerkesztő] --> ADM[Admin SPA - GitHub Pages]
  ADM -->|JWT, REST| PB[(PocketBase - Oracle Cloud)]
  PB -->|repository_dispatch| GA[GitHub Actions]
  GA -->|sites, publikált tartalom, fájlok| PB
  FEED[Külső blog RSS] --> GA
  GA -->|deploy: HTML + média| SITE[Publikus oldal - GitHub Pages]
  VIS[Látogató] --> SITE
```

---
<!-- @slide Titokkezelés -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _Publikálás titok nélkül a kliensben_

<!-- @gap 4 -->
<!-- @color gray -->
1. A gomb a backend saját végpontját hívja, nem a GitHubot.
2. A backend ellenőrzi a belépést és a szerepkört.
3. A GitHub tokent csak a backend hookja ismeri.
4. A build a publikus API-t olvassa (`sites` + publikált tartalom), és becsomagolja a fájlokat.
5. A build állapotot jelez vissza, az admin ezt mutatja.

<!-- @gap 2 -->
<!-- @align center -->
<!-- @scale 85% -->
```text
Admin → backend végpont → hook → GitHub Actions → Pages
        (JWT, szerep)     (token csak itt)
```

---
<!-- @slide Összehasonlítás -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _Összehasonlítás (2026. dec.)_

<!-- @gap 1 -->
<!-- @color gray -->
<!-- @scale 70% -->
| Szempont | PocketBase (Oracle) | Firebase (Spark) | Git-alapú (GitHub) |
| --- | --- | --- | --- |
| Költség | 0 EUR/hó (Always Free) | 0 EUR/hó (Func.: Blaze) | 0 EUR/hó (publ. repó) |
| Korlátok | 2 OCPU, 12 GB RAM, 200 GB | 1 GiB DB, 50k read/nap | 1 GB oldal, 100 GB/hó |
| Tulajdonjog | Teljes (SQLite + fájl) | Szolgáltatóhoz kötött | Teljes (Git repó) |
| Telepítés | 1 bináris + HTTPS | SDK, nincs szerver | OAuth-átjáró kell |
| Auth | Beépített, saját friss. | Érett, menedzselt | GitHub-fiók kell |
| Terhelés | Bőséges | Bőséges | Média korlátos |

---
<!-- @slide Döntés -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
## _Döntés: PocketBase + GitHub Pages_

<!-- @gap 4 -->
<!-- @color gray -->
- **0 EUR/hó** költség: Oracle Cloud Always Free + GitHub Pages
- Az adat teljesen az enyém marad (SQLite)
- Auth, szerepkör-szabályok és fájlkezelés egy helyen
- Szerver oldali hook: titokvédő publikálási végpont (Firebase-ben fizetős lenne)
- Tartalék: kis VPS (≤ 5 EUR/hó) és Cloudflare Pages

---
<!-- @slide Technológiai irány -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _Technológiai irány_

<!-- @gap 2 -->
<!-- @color gray -->
<!-- @scale 75% -->
| Terület | Technológia |
| --- | --- |
| Backend | PocketBase (SQLite), Oracle Always Free |
| Hookok | TypeScript, `esbuild`-del fordítva |
| Admin | SvelteKit SPA (GitHub Pages) |
| Sablon | SvelteKit előrenderelés (GitHub Pages) |
| Generátor | Node.js TypeScript szkript + fájlcsomagolás |
| Szerződés | Megosztott TypeScript-típusok és Zod |
| Minőség | Monorepó, linter, tesztek, secret scanning |

---
<!-- @slide Adatmodell -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _Adatmodell és hozzáférés_

<!-- @gap 2 -->
<!-- @color gray -->
<!-- @scale 80% -->
| Kollekció | Tartalom | Publikus olvasás |
| --- | --- | --- |
| users | e-mail, szerepkör | Nem |
| sites | név, sablon, feed, max elem | Igen (publikus mezők) |
| pages | slug, állapot, blokkok | Csak publikált |
| records | típus, állapot, adatok | Csak publikált |
| files | fájl, alt-szöveg | Használt fájl (buildhez) |
| builds | állapot, üzenet, futás URL | Nem |

---
<!-- @slide Kockázatok -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _Technikai kockázatok_

<!-- @gap 2 -->
<!-- @color gray -->
<!-- @scale 75% -->
| Kockázat | Validáció | Tartalék |
| --- | --- | --- |
| Build-indítás késik | Mérés valós változással | Ütemezett / kézi build |
| Token kliensbe kerül | Secret scanning, teszt | Token cseréje |
| Blog feed változik | Teszt több feeddel | Utolsó sikeres lista |
| Always Free / mentés | VM próba, visszaállítás | Kis VPS (≤ 5 EUR/hó) |
| TS hook (Goja) | Hook prototípus (`esbuild`) | Szigorúbb ES target |

---
<!-- @slide Megvalósítási terv -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
## _A 2. félév megvalósítási terve_

<!-- @gap 2 -->
<!-- @color gray -->
<!-- @scale 75% -->
| Sprint | Tartalom |
| --- | --- |
| 1 | Monorepó, CI, backend séma, jogosultság, szerződés |
| 2 | Admin: belépés, oldalak, blokkok, validáció |
| 3 | Fájlok, rekordok, szerepkörök, jogosultsági tesztek |
| 4 | Sablon, generátor, fájlcsomagolás, blogintegráció |
| 5 | Publikálás: hook, build, állapot, kimenet-tesztek |
| 6 | Mérések, telepítési útmutató, dokumentáció, bővítések |

<!-- @gap 1 -->
<!-- @scale 85% -->
A feladatok a GitHub Projects táblán követhetők.

---
<!-- @slide Tesztelés -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _Hogyan ellenőrzöm_

<!-- @gap 5 -->
<!-- @color gray -->
- Végponttól végpontig teszt: belépés, oldal, fájl, publikálás
- Jogosultsági tesztek több szereppel
- Kimenet-teszt: piszkozat és titok nincs, fájlok becsomagolva
- Negatív tesztek: érvénytelen slug, fájl, feed, build
- Backend-leállítási teszt, Lighthouse és erőforrás-mérés
- Telepítési próba tiszta környezetben

---
<!-- @slide Nyitott kockázatok és következő lépések -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
## _Következő lépések (2. félév eleje)_

<!-- @gap 4 -->
<!-- @color gray -->
- Oracle Cloud Always Free VM és PocketBase alapbeállítás
- Monorepó és megosztott TypeScript + Zod tartalom-szerződés létrehozása
- Prototípus: TypeScript publikálási hook (`esbuild`) és GitHub Actions build
- Első end-to-end teszt a fájlcsomagolással és a blog feeddel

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