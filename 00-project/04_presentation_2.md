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
<!-- @slide Specifikáció és MVP -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
## _Specifikáció és MVP-követelmények_

<!-- @gap 2 -->
<!-- @color gray -->
#### ___Cél: minimális állandó RAM/CPU-igényű CMS, statikus kimenettel___

<!-- @gap 2 -->
<!-- @scale 72% -->
| Terület | MVP-követelmény |
| --- | --- |
| Szereplők és auth | Meghívásos regisztráció, belépés, 2 szerepkör (admin, szerkesztő) |
| Tartalom és fájlok | Oldalak (blokkok, egyedi slug), rekordok, fájlok build idejű csomagolással |
| Blog és sablon | Külső RSS/Atom feed buildkor (10 elem), egyedi SvelteKit sablon |
| Határ és publikálás | Headless API + Zod-szerződés, publikálás gombbal, 0 piszkozat |
| Hibakezelés | Szerveroldali validáció, fájl- és buildhiba kezelése (élő oldal nem törik) |

---
<!-- @slide Fő út és mérhető kritériumok -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _Fő felhasználói út és mérhető kritériumok_

<!-- @gap 1 -->
<!-- @scale 75% -->
```mermaid
flowchart LR
  A[Belépés] --> B[Szerkesztés / Fájl]
  B --> C[Publikálás]
  C --> D[GitHub Actions Build]
  D --> E[Élő oldal]
  D -. hiba .-> F[Sikertelen]
```

<!-- @gap 1 -->
<!-- @color gray -->
<!-- @scale 65% -->
| Terület | Célérték | Ellenőrzés |
| --- | --- | --- |
| Backend erőforrás | <100 MB idle / <200 MB RAM, <1% CPU | Docker benchmark (256 MB) |
| Statikus réteg | 0 szerver RAM/CPU (admin + publ.) | Backend-leállítási teszt |
| Biztonság / kimenet | 0 piszkozat, 0 titok | CI secret scan, kimenet-teszt |
| Teljesítmény | Build ≤ 5 perc, Lighthouse ≥ 90 | CI időmérés, Lighthouse |

---
<!-- @slide Backend-összehasonlítás -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _Backend-összehasonlítás (2026. dec.)_

<!-- @gap 1 -->
<!-- @color gray -->
<!-- @scale 68% -->
| Szempont | PocketBase (saját) | Firebase (Spark) | Git-alapú (Decap) |
| --- | --- | --- | --- |
| RAM / CPU | 1 bináris, ~30–80 MB, <1% CPU | 0 saját (szervermentes) | Nincs DB, OAuth-proxy kell |
| Költség | 0 EUR (Micro) / ≤ 5 EUR VPS | 0 EUR (Func.: Blaze kell) | 0 EUR (publ. repó) |
| Korlátok | 1 GB RAM, 200 GB (Micro) | 1 GiB DB, 50k read/nap | 1 GB oldal/repó, 100 GB/hó |
| Tulajdonjog | Teljes (SQLite + fájl) | Szolgáltatóhoz kötött | Teljes (Git repó) |
| Telepítés | 1 bináris + HTTPS + mentés | SDK, nincs szerver | OAuth-átjáró kell |
| Auth / Szerep | JWT + finom API-szabályok | Érett, menedzselt | GitHub-fiók, durva szerep |

---
<!-- @slide Súlyozott döntési mátrix -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _Súlyozott döntési mátrix és indoklás_

<!-- @gap 1 -->
<!-- @color gray -->
<!-- @scale 64% -->
| Szempont (Súly) | PocketBase | Firebase | Git-alapú |
| --- | ---: | ---: | ---: |
| Folyamatos RAM / CPU (25%) | 5 (1,25) | 5 (1,25) | 4 (1,00) |
| Költség és korlátok (20%) | 4 (0,80) | 3 (0,60) | 4 (0,80) |
| Adattulajdonjog (15%) | 5 (0,75) | 2 (0,30) | 5 (0,75) |
| Hitelesítés és szerepkörök (15%) | 4 (0,60) | 5 (0,75) | 2 (0,30) |
| Telepítés (15%) / Illeszkedés (10%) | 3 / 5 (0,95) | 5 / 3 (1,05) | 3 / 2 (0,65) |
| **Összpontszám (100%)** | **4,35** | **3,95** | **3,50** |

<!-- @gap 1 -->
<!-- @scale 72% -->
- **PocketBase (4,35):** 1 bináris + SQLite (≤100 MB RAM), teljes tulajdonjog, beépített hook.
- **Nem Firebase (3,95):** titokvédő hookhoz fizetős Blaze csomag kell + vendor lock-in.
- **Nem Git-alapú (3,50):** GitHub-fiók kényszer, gyenge szerepkörök, média terheli a repót.

---
<!-- @slide Hosting választása -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _Hosting választása és indoklása_

<!-- @gap 2 -->
<!-- @color gray -->
<!-- @scale 72% -->
| Réteg | Összehasonlított opciók | Választás és indoklás |
| --- | --- | --- |
| Backend host | Oracle Always Free Micro (1 GB RAM) vs. Kis VPS (~5 EUR) vs. PaaS (alvó mód) | **Oracle Micro (256 MB Docker limit):** 0 EUR/hó, nincs hidegindítás, kis hardveren bizonyítja a hatékonyságot. Tartalék: kis VPS. |
| Statikus host | GitHub Pages (1 GB, publ. repó) vs. Cloudflare Pages (korlátlan, privát is) | **GitHub Pages:** 0 állandó RAM/CPU, szoros Actions integráció, kiírás szerinti preferencia. Tartalék: Cloudflare Pages. |

---
<!-- @slide Megoldás -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
## _Kezdeti technikai javaslat_

<!-- @gap 3 -->
<!-- @scale 85% -->
```mermaid
flowchart LR
  ED[Szerkesztő] --> ADM[Admin SPA - GitHub Pages]
  ADM -->|JWT, REST| PB[(PocketBase - Micro VM ≤100 MB)]
  PB -->|repository_dispatch| GA[GitHub Actions]
  GA -->|sites, publikált tartalom, fájlok| PB
  FEED[Külső blog RSS] --> GA
  GA -->|deploy: HTML + média| SITE[Publikus oldal - GitHub Pages]
  VIS[Látogató] --> SITE
```

<!-- @gap 2 -->
<!-- @color gray -->
<!-- @scale 80% -->
- **Titokmentes publikálás:** a gomb a backend végpontját hívja (JWT + szerep-ellenőrzés), a GitHub tokent csak a szerver oldali hook ismeri.
- **Backend-független publikus oldal:** a build letölti és becsomagolja a hivatkozott fájlokat; a backend leállásakor sem törnek el a képek.

---
<!-- @slide Technológia és adatmodell -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _Technológiai irány és adatmodell_

<!-- @gap 2 -->
<!-- @color gray -->
<!-- @scale 70% -->
| Terület | Technológia | Kollekció | Publikus olvasás |
| --- | --- | --- | --- |
| Backend / Hookok | PocketBase (SQLite) + TS (`esbuild`) | `users`, `builds` | Nem |
| Admin / Sablon | SvelteKit (SPA + előrenderelés) | `sites` | Publikus mezők |
| Generátor / Szerződés | Node.js TS + Zod + fájlcsomagolás | `pages`, `records` | Csak publikált |
| CI / Minőség | GitHub Actions, secret scanning, Docker | `files` | Használt fájl (buildhez) |

<!-- @gap 2 -->
<!-- @scale 80% -->
Alapértelmezetten tiltó API-szabályok; az admin és a publikus oldal külön eredetről fut.

---
<!-- @slide Kockázatok és validáció -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _Technikai kockázatok és validáció_

<!-- @gap 2 -->
<!-- @color gray -->
<!-- @scale 72% -->
| Kockázat | Validáció (2. félév) | Tartalék |
| --- | --- | --- |
| RAM/CPU túllépés | Docker benchmark (256 MB): PocketBase vs. OAuth-proxy | SQLite hangolás / 512 MB |
| Token kliensbe kerül | CI secret scanning, kimenet-teszt | Token cseréje |
| Blog feed változik | Hibatűrési teszt több feeddel | Utolsó sikeres lista |
| Micro VM / mentés | VM próba, visszaállítási teszt | Kis VPS (≤ 5 EUR/hó) |
| TS hook (Goja) | Hook prototípus (`esbuild` ES2019) | Szigorúbb ES target |

---
<!-- @slide Megvalósítási terv -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
## _A 2. félév megvalósítási terve_

<!-- @gap 2 -->
<!-- @color gray -->
<!-- @scale 72% -->
| Sprint | Fő mérföldkő |
| --- | --- |
| 1 | Monorepó, CI, Docker mérőkörnyezet (256 MB), backend séma, Zod-szerződés |
| 2 | Admin SPA: belépés, oldalak, blokkok, validáció |
| 3 | Fájlok, rekordok, szerepkörök, jogosultsági tesztek |
| 4 | SvelteKit sablon, generátor, fájlcsomagolás, blogintegráció |
| 5 | Publikálás: TypeScript hook, GitHub Actions build, kimenet-tesztek |
| 6 | Összehasonlító Docker benchmark, telepítési útmutató, dokumentáció |

<!-- @gap 1 -->
<!-- @scale 80% -->
A feladatok a GitHub Projects táblán követhetők.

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