---
project_outline: "[[00-project/01-project-outline]]"
---
# Alacsony költségű headless CMS és statikus weboldalgenerátor

## 1. Szereplők és jogosultságok

Az admin felületnek egyfajta felhasználói fiókja van, amelyhez szerepkör tartozik. A publikus látogatónak nincs fiókja. A kiírásban szereplő felhasználói regisztráció biztonsági okokból **adminisztrátor által kezdeményezett (meghívásos) regisztrációként** valósul meg: nyilvános önregisztráció nincs, az új felhasználói fiókokat az adminisztrátor hozza létre, és a felhasználó az első belépéskor véglegesíti a saját jelszavát. A külső blogszolgáltató nem a rendszer felhasználója: a nyilvános feedjét a build olvassa.

| Szerep | Igény | Felelősség / hozzáférés |
| --- | --- | --- |
| Publikus látogató | A gyors, statikus weboldal megtekintése | Böngészi a publikált oldalakat és a külső blog bejegyzéseit. Nincs hozzáférése adminisztrációs funkciókhoz, piszkozatokhoz vagy belső adatokhoz. |
| Tartalomszerkesztő | Oldalak, strukturált rekordok és fájlok biztonságos kezelése, publikálás | Bejelentkezik, oldalakat, rekordokat és fájlokat kezel, publikálást indít. Nem kezel felhasználókat és weboldal-beállításokat. |
| Adminisztrátor | A rendszer és a weboldal konfigurálása | Mindent tehet, amit a szerkesztő, továbbá felhasználókat regisztrál (hoz létre) és tilt le, weboldalt (site) konfigurál, sablont választ, a blog feed címét állítja. |
| Telepítő / üzemeltető | Új példány üzembe helyezése minimális erőforrással, mentés, frissítés | Telepíti a backendet erőforrás-korlátozott környezetbe, beállítja a buildfolyamatot és a titkokat, létrehozza az első adminisztrátort. Nem napi tartalomkezelő. |
| Témavezető / értékelő | A kutatás, a döntésindoklás és a megvalósítás ellenőrzése | Ellenőrzi az összehasonlítást, az erőforrás-méréseket, kipróbálja a fő folyamatokat, megvizsgálja a generált kimenetet. |

## 2. Use case-ek / user storyk

### Use case 1: Bejelentkezés

- **Szereplő:** Szerkesztő, Adminisztrátor
- **Fő folyamat:**
  1. A felhasználó megadja az e-mail-címét és a jelszavát.
  2. A rendszer azonosítja, és a szerepkörének megfelelő felületet nyitja meg.
- **Alternatív / hibafolyamatok:** Hibás adatoknál a rendszer általános hibaüzenetet ad (nem árulja el, melyik adat hibás), és nem létesít munkamenetet.
- **Utófeltétel:** A felhasználó csak a szerepkörének megfelelő funkciókat éri el.

### Use case 2: Felhasználók regisztrációja és kezelése

- **Szereplő:** Adminisztrátor
- **Előfeltétel:** Az adminisztrátor be van jelentkezve.
- **Fő folyamat:**
  1. Az adminisztrátor új felhasználót hoz létre e-mail-címmel, szerepkörrel és ideiglenes jelszóval (vagy meghívóval).
  2. A felhasználó az első belépéskor új, saját jelszót állít be.
  3. Az adminisztrátor szükség esetén letiltja vagy törli a felhasználót.
- **Alternatív / hibafolyamatok:** Már létező e-mail-cím vagy érvénytelen szerepkör esetén a rendszer hibát jelez, és nem hoz létre felhasználót.
- **Utófeltétel:** Letiltott felhasználó nem tud belépni.

### Use case 3: Weboldal (site) konfigurálása

- **Szereplő:** Adminisztrátor
- **Fő folyamat:** Az adminisztrátor megadja a weboldal nevét, kiválasztja a sablont, és beállítja a külső blog feedjének címét valamint a megjelenítendő bejegyzések számát (alapértelmezetten 10).
- **Alternatív / hibafolyamatok:** Érvénytelen vagy nem https feedcímnél a rendszer hibaüzenetet ad, és nem menti a módosítást.
- **Utófeltétel:** A következő build a beállított sablonnal és feeddel készül.

### Use case 4: Oldal létrehozása, szerkesztése és törlése

- **Szereplő:** Tartalomszerkesztő
- **Előfeltétel:** A szerkesztő be van jelentkezve.
- **Fő folyamat:**
  1. A szerkesztő új oldalt hoz létre, megadja a címet és a slugot.
  2. Blokkokat ad hozzá, módosít, átrendez és töröl.
  3. Beállítja az állapotot (*piszkozat* vagy *publikált*), és ment.
  4. A rendszer érvényesíti a mezőket, és elmenti az oldalt.
  5. A szerkesztő meglévő oldalt módosíthat vagy törölhet.
- **Alternatív / hibafolyamatok:** Üres, érvénytelen karaktert tartalmazó vagy már foglalt slug esetén mezőszintű hibaüzenet jelenik meg, és a rendszer nem ment.
- **Utófeltétel:** A mentett vagy törölt oldal változásai a következő publikálásig nem jelennek meg a publikus oldalon.

### Use case 5: Strukturált rekord kezelése

- **Szereplő:** Tartalomszerkesztő
- **Fő folyamat:** A szerkesztő kiválasztja a rekord típusát (pl. esemény), kitölti a típus mezőit, és menti. A rekord piszkozat vagy publikált állapotú, módosítható és törölhető.
- **Alternatív / hibafolyamatok:** Hiányzó vagy rossz formátumú mezőnél hibaüzenet jelenik meg, mentés nélkül.
- **Utófeltétel:** A publikált rekordot a sablon a következő buildben megjeleníti.

### Use case 6: Fájl feltöltése és használata

- **Szereplő:** Tartalomszerkesztő
- **Fő folyamat:**
  1. A szerkesztő kiválaszt egy fájlt (pl. képet) és képek esetén megadja az alt-szöveget.
  2. A rendszer ellenőrzi a típust és a méretet, majd tárolja a fájlt.
  3. A fájl megjelenik a fájllistában, és a szerkesztő beillesztheti egy oldal blokkjába.
  4. A szerkesztő törölheti a fájlt; ha egy oldal használja, a rendszer figyelmeztet.
- **Alternatív / hibafolyamatok:** Nem engedélyezett típus vagy túl nagy fájl esetén hibaüzenet jelenik meg, és a rendszer nem tárol semmit. Megszakadt feltöltésnél a fájl nem jelenik meg a listában.
- **Utófeltétel:** A feltöltött fájl használható a tartalomban, és publikáláskor a generátor becsomagolja a statikus kimenetbe.

### Use case 7: Publikálás

- **Szereplő:** Tartalomszerkesztő
- **Előfeltétel:** Van mentett, publikált állapotú tartalom.
- **Fő folyamat:**
  1. A szerkesztő a „Publikálás” gombra kattint.
  2. A rendszer elindítja a buildet, és a felület mutatja az állapotát (sorban áll, fut, sikeres, sikertelen).
  3. A build lekéri a publikált tartalmat és a weboldal publikus konfigurációját, letölti és becsomagolja a hivatkozott fájlokat, beépíti a külső blog feedjét, legenerálja a statikus oldalt, és telepíti.
- **Alternatív / hibafolyamatok:** Sikertelen build esetén az állapot „sikertelen” lesz a hiba okával, és az élő oldal változatlan marad. Elérhetetlen feednél a build az utolsó sikeres bejegyzéslistát használja, figyelmeztetéssel.
- **Utófeltétel:** Az élő oldalon kizárólag a publikált állapotú tartalom jelenik meg, a hivatkozott fájlok pedig lokálisan, a statikus kimenet részeként szolgálódnak ki.

### Use case 8: Böngészés és blog

- **Szereplő:** Publikus látogató
- **Fő folyamat:** A látogató megnyitja az oldalt, böngészi a publikált oldalakat, és a blogbejegyzések listájából megnyitja a bejegyzést a külső szolgáltatónál.
- **Alternatív / hibafolyamatok:** Nem létező vagy nem publikált URL esetén a látogató egyértelmű „nem található” (404) oldalt kap.

### Use case 9: Telepítés

- **Szereplő:** Telepítő
- **Fő folyamat:** A dokumentált lépések szerint üzembe helyezi a backendet egy erőforrás-korlátozott mikropéldányon (Oracle Cloud Always Free Micro, 256 MB memória-limittel), beállítja a titkokat és a buildfolyamatot (GitHub Actions + Pages), létrehozza az első adminisztrátort, majd lefuttatja az első buildet.
- **Utófeltétel:** Működő admin felület és élő mintaoldal.

### Oldal életciklusa

```mermaid
stateDiagram-v2
  [*] --> DRAFT: létrehozás
  DRAFT --> PUBLISHED: publikált állapot, mentés
  PUBLISHED --> DRAFT: visszavonás
  PUBLISHED --> LIVE: sikeres build
  LIVE --> DRAFT: visszavonás és új build
  DRAFT --> [*]: törlés
```

## 3. Funkcionális követelmények

A **Kötelező** prioritás a 2. féléves MVP elemeit jelöli.

| Követelmény | Elfogadási kritérium | Prioritás |
| --- | --- | --- |
| A felhasználó bejelentkezhet. | Adott érvényes e-mail-cím és jelszó, amikor a felhasználó belép, megnyílik a szerepkörének megfelelő felület. Hibás adatoknál a rendszer elutasít, és nem ad ki munkamenetet. | Kötelező |
| Az admin felület jogosultság nélkül nem használható. | Adott bejelentkezés nélküli kérés, amikor védett admin API-t hív, a rendszer 401/403 hibával elutasítja, és nem ad adatot. | Kötelező |
| A rendszer két szerepkört kezel (adminisztrátor, szerkesztő). | Adott szerkesztő, amikor felhasználó- vagy weboldal-beállítási műveletet próbál, a rendszer elutasítja, API szinten is. | Kötelező |
| Az adminisztrátor felhasználókat regisztrál (hoz létre) és tilt le. | Adott létrehozott felhasználó, amikor az első belépéskor jelszót állít be, belép. Letiltott felhasználó nem tud belépni. Nyilvános önregisztráció nem lehetséges. | Kötelező |
| Az adminisztrátor weboldalt (site) konfigurál. | Adott érvényes beállítás (név, sablon, blog feed, bejegyzésszám), amikor az adminisztrátor menti, a következő build ezt használja. Nem https feedcímet a rendszer visszautasít. | Kötelező |
| A szerkesztő oldalakat kezel (létrehozás, olvasás, módosítás, törlés). | Adott érvényes cím és slug, amikor a szerkesztő létrehozza, módosítja vagy törli az oldalt, a változás elmentődik, megjelenik az oldallistában, törlés esetén pedig eltűnik onnan. | Kötelező |
| A slug érvényes és weboldalon belül egyedi. | Adott üres, nem engedélyezett karaktert tartalmazó, 80 karakternél hosszabb vagy már foglalt slug, amikor a szerkesztő menti, mezőszintű hibaüzenet jelenik meg, és nincs mentés. Engedélyezett: kisbetűs ASCII betű, szám, kötőjel. | Kötelező |
| Az oldal szerkeszthető, típusos blokkokból áll. | Adott oldal, amikor a szerkesztő blokkot ad hozzá, módosít, átrendez vagy töröl, a változás elmentődik. Blokktípusok: cím, szöveg (Markdown), kép, lista, hivatkozás, blogfeed. | Kötelező |
| A Markdown-tartalom biztonságosan jelenik meg. | Adott szkriptet tartalmazó Markdown, amikor az oldal legenerálódik, a kimenet nem tartalmaz végrehajtható szkriptet. | Kötelező |
| A szerkesztő strukturált rekordokat kezel. | Adott rekordtípus (pl. esemény) és érvényes mezők, amikor a szerkesztő létrehozza, módosítja vagy törli, a változás elmentődik. Érvénytelen mezőnél hibaüzenet jelenik meg, mentés nélkül. | Kötelező |
| A szerkesztő fájlt tölthet fel. | Adott megengedett típusú (JPEG, PNG, WebP, PDF) és 5 MB alatti fájl, amikor a szerkesztő feltölti, a fájl megjelenik a listában. Képhez alt-szöveg kötelező. | Kötelező |
| A rendszer elutasítja az érvénytelen fájlt. | Adott nem engedélyezett típusú vagy a korlátnál nagyobb fájl, amikor a szerkesztő feltölti, érthető hibaüzenet jelenik meg, és a rendszer nem tárol semmit. | Kötelező |
| A fájlok listázhatók, törölhetők és használhatók a tartalomban. | Adott feltöltött fájl, amikor a szerkesztő beilleszti egy blokkba, a generátor build időben letölti és becsomagolja, így a generált oldalon lokális hivatkozásként jelenik meg. Használatban lévő fájl törlése előtt a rendszer figyelmeztet. | Kötelező |
| A build beépíti a külső blog bejegyzéseit. | Adott érvényes feed, amikor a build lefut, a legutóbbi (konfigurálható számú, alapértelmezetten 10) bejegyzés listája megjelenik az eredeti szolgáltatóra mutató hivatkozásokkal. A CMS nem tárol és nem szerkeszt bejegyzést. | Kötelező |
| A blogintegráció hibatűrő. | Adott elérhetetlen vagy hibás feed, amikor a build lefut, az utolsó sikeres lista jelenik meg figyelmeztetéssel, és a build nem hibázik. | Kötelező |
| A headless API jól definiált határt ad. | Adott hitelesítés nélküli kérés, amikor publikált tartalmat vagy publikus weboldal-beállítást kér, a válasz megfelel a tartalom-szerződésnek. Nem publikált tartalmat és más rekordtípusokat csak hitelesített, jogosult felhasználó olvashat. | Kötelező |
| Legalább egy SvelteKit alapú publikus sablon jeleníti meg a tartalmat. | Adott publikált oldal, rekord és blogfeed, amikor a build lefut, a sablon legenerálja az oldalt a tartalom-szerződés alapján. | Kötelező |
| A kimenet tiszta statikus HTML/CSS/JS és becsomagolt média. | Adott generált kimenet, amikor egyszerű statikus szerverrel kiszolgáljuk, minden oldal és hivatkozott kép/PDF megjelenik futó alkalmazásszerver és futó backend nélkül. | Kötelező |
| A publikus kimenetben csak publikált tartalom szerepel. | Adott piszkozat állapotú oldal egyedi jelölő szöveggel, amikor a build lefut, a jelölő szöveg nincs a kimenetben. | Kötelező |
| A „Publikálás” gomb buildet indít, és mutatja az állapotát. | Adott publikált tartalom, amikor a szerkesztő a gombra kattint, a build elindul, és az állapot sorban áll, fut, sikeres vagy sikertelen jelenik meg. | Kötelező |
| A sikertelen build nem módosítja az élő oldalt. | Adott érvénytelen tartalom, amikor a build hibázik, az állapot „sikertelen” lesz az okkal, és az élő oldal változatlan marad. | Kötelező |
| Az admin felület statikus. | Adott admin build, amikor statikus hoszton (GitHub Pages) szolgáljuk ki, a felület futó alkalmazásszerver nélkül használható. | Kötelező |
| Az admin és a publikus oldal elkülönül. | Adott publikus oldal, amikor a látogató böngészi, nem érhet el admin funkciót, és az oldal kódja nem tartalmaz admin kódot. Az admin külön eredetről szolgálódik ki. | Kötelező |
| A validáció a szerver oldalon is érvényesül. | Adott a böngészőt megkerülő, érvénytelen API-kérés, amikor a szerver fogadja, elutasítja. | Kötelező |
| A build ütemezve és kézzel is indítható. | Adott beállított időzítés vagy kézi indítás, amikor aktiválódik, a build lefut, a gomb nélkül is. | Ajánlott |
| A kimenet sitemap.xml-t tartalmaz. | Adott legenerált oldal, amikor a build lefut, érvényes sitemap.xml jön létre. | Ajánlott |
| A weboldalhoz második sablon rendelhető. | Adott két sablon, amikor az adminisztrátor átállít a másikra, a következő build azt használja, kódmódosítás nélkül. | Ajánlott |
| A szerkesztő publikálás előtt előnézetet lát. | Adott piszkozat, amikor a szerkesztő előnézetet kér, az oldal megjelenik az élő oldal módosítása nélkül. | Lehetséges |
| Időzített publikálás. | Adott beállított időpont, amikor elérkezik, automatikus build indul. | Lehetséges |
| Tartalomverziók. | Adott oldal korábbi verziója, amikor a szerkesztő visszaállítja, az oldal tartalma a régi verzióra áll vissza. | Lehetséges |
| Több weboldal egy példányból. | Adott két weboldal, amikor a build lefut, mindkettő külön kimenetet kap. | Lehetséges |

Prioritás: **Kötelező** = a végtermékhez szükséges; **Ajánlott** = fontos; **Lehetséges** = idő esetén opcionális.

## 4. Üzleti szabályok és korlátok

| Szabály vagy korlát | Indoklás |
| --- | --- |
| A publikus oldalon csak *publikált* állapotú tartalom jelenhet meg. A szabályt két rétegben érvényesítjük: a publikus API csak publikált rekordot ad, és a generátor is szűr. | Megelőzi a piszkozatok kiszivárgását, egyetlen réteg hibája esetén is. |
| A publikált tartalomban hivatkozott fájlokat a generátor build időben letölti és becsomagolja a statikus kimenetbe. | Garantálja, hogy a publikus oldal a backend leállása esetén is hibátlanul, törött képek nélkül működjön. |
| Titkos kulcsok és emelt jogosultságú tokenek nem kerülhetnek a generált klienskódba és a repóba. | Megakadályozza az illetéktelen hozzáférést a backendhez és a build-folyamathoz. |
| A külső blogbejegyzéseket a CMS nem tárolja és nem szerkeszti, csak build időben olvassa. A build gyorsítótára buildartefaktum, nem CMS-tartalom. | A kiírás szerint a blog külső szolgáltatótól érkezik. |
| A generált publikus oldal és az admin felület alkalmazásszerver nélkül, statikusan fut. A backend az egyetlen folyamatosan futó komponens, szigorú RAM/CPU-korláton belül. | Garantálja a minimális folyamatos erőforrás-igényt és a gyors betöltődést. |
| A slug weboldalon belül egyedi. | Az URL-ütközés elkerülése. |
| A sikertelen build nem módosítja az élő oldalt. | A hibás build ne tegye elérhetetlenné az oldalt. |
| Felhasználót csak adminisztrátor hozhat létre (meghívásos regisztráció), nyilvános önregisztráció nincs. | Az admin felület védelme. |
| Minden tartalom egy weboldalhoz (site) tartozik. | Az adatmodell támogatja a későbbi több weboldalas működést. |
| Képhez alt-szöveg kötelező, a feltölthető fájltípusok listája zárt, SVG nem tölthető fel. | Akadálymentesség és a kártékony tartalom (XSS) elkerülése. |

## 5. Felhasználói felület és munkafolyamat

Az admin felület statikus, reszponzív SPA bejelentkezés után négy menüponttal: Oldalak, Rekordok, Fájlok és Beállítások (utóbbi csak az adminisztrátornak, benne a felhasználók és a weboldal-beállítások). A felső sávban mindig látszik a „Publikálás” gomb és az utolsó build állapota. A publikus oldal a sablonból generált statikus weboldal, admin elemek nélkül.

```mermaid
flowchart LR
  L[Bejelentkezés] --> O[Oldalak]
  L --> R[Rekordok]
  L --> F[Fájlok]
  L --> B[Beállítások - csak admin]
  O --> E[Oldalszerkesztő]
  E --> O
  O --> P[Publikálás]
  P --> S[Build állapota]
```

**Oldallista**

```text
+--------------------------------------------+
| CMS    Oldalak | Rekordok | Fájlok | Beáll.|
|                    [Publikálás]  [Kilépés] |
+--------------------------------------------+
| [+ Új oldal]                               |
|                                            |
| Cím          Slug        Állapot           |
| Főoldal      /           publikált         |
| Rólunk       /rolunk     piszkozat         |
| Események    /esemenyek  publikált         |
+--------------------------------------------+
| Build: sikeres, 2 perce                    |
+--------------------------------------------+
```

**Oldalszerkesztő**

```text
+--------------------------------------------+
| Cím:     [Rólunk______________________]    |
| Slug:    [rolunk_____]  (egyedi, ok)       |
| Állapot: (•) piszkozat  ( ) publikált      |
+--------------------------------------------+
| Blokkok                       [+ Blokk]    |
| 1 Cím     "Rólunk"                 ↑ ↓ ✕   |
| 2 Szöveg  "Az egyesület..."        ↑ ↓ ✕   |
| 3 Kép     csapat.jpg               ↑ ↓ ✕   |
+--------------------------------------------+
| [Mentés]                         [Mégse]   |
+--------------------------------------------+
```

**Rekordok**

```text
+--------------------------------------------+
| Rekordok  Típus: [Esemény v]  [+ Új rekord]|
+--------------------------------------------+
| Cím               Dátum       Állapot      |
| Tavaszi gyűlés    2027-04-12  publikált    |
| Nyári tábor       2027-07-05  piszkozat    |
+--------------------------------------------+
```

**Fájlok**

```text
+--------------------------------------------+
| Fájlok                      [+ Feltöltés]  |
+--------------------------------------------+
| Név          Típus   Méret   Használatban  |
| csapat.jpg   JPEG    1,2 MB  Rólunk        |
| program.pdf  PDF     0,4 MB  -             |
+--------------------------------------------+
| Hiba: a fájl túl nagy (max. 5 MB).         |
+--------------------------------------------+
```

**Beállítások (csak adminisztrátor)**

```text
+--------------------------------------------+
| Weboldal beállítások                       |
| Név:      [Egyesület honlapja__________]   |
| Sablon:   [Alapértelmezett SvelteKit v ]   |
| Blog RSS: [https://pelda.substack.com/feed]|
| Max elem: [10]                 [Mentés]    |
+--------------------------------------------+
| Felhasználók              [+ Új felhasználó]|
| admin@pelda.hu   Adminisztrátor   Aktív    |
| szerk@pelda.hu   Szerkesztő       Aktív    |
+--------------------------------------------+
```

**Publikus oldal (generált statikus kimenet)**

```text
+--------------------------------------------+
| Egyesület honlapja   Főoldal | Események   |
+--------------------------------------------+
| Üdvözöljük az egyesület oldalán!           |
| [csapat.jpg - lokálisan becsomagolt kép]   |
|                                            |
| Legfrissebb blogbejegyzések (külső feed)   |
| - Hírlevél #12 (2026-11-20) -> [Tovább ↗]  |
| - Őszi beszámoló (2026-11-05) -> [Tovább ↗]|
+--------------------------------------------+
```

## 6. Nem funkcionális követelmények

| Követelmény | Ellenőrzés módja |
| --- | --- |
| A backend üresjáratban **100 MB alatti RAM-ot** és **1% alatti CPU-t**, terhelés alatt **200 MB alatti RAM-ot** használ, és 256 MB memória-limitű konténerben stabilan üzemel. | Összehasonlító erőforrás-benchmark Docker konténerben (üresjárat és szimulált szerkesztői terhelés). |
| A publikus oldal és az admin felület **0 folyamatos szerveroldali RAM/CPU-igénnyel** fut (tisztán statikus kiszolgálás). | Statikus fájlszerveres ellenőrzés futó alkalmazásszerver nélkül. |
| A havi üzemeltetési költség 0 EUR/hó (mikropéldány + GitHub ingyenes csomag; tartalék VPS esetén legfeljebb 5 EUR/hó). | Költségelemzés, csomaglimitek és tényleges számlák ellenőrzése. |
| A mintaoldal mobil Lighthouse Performance pontszáma legalább 90, az LCP legfeljebb 1,5 s szimulált gyors 4G hálózaton. | Lighthouse a generált mintaoldalon. |
| Mintatartalommal (50 oldal, 20 blogbejegyzés, 50 kép) a build legfeljebb 5 perc alatt lefut. | A CI futási idejének mérése. |
| Kizárólag HTTPS használatos, a jelszó legalább 10 karakter, a bejelentkezésen kérésszám-korlát van, az API alapértelmezetten tilt, a CORS az admin eredetre korlátozott. | Manuális és automatikus jogosultsági és biztonsági tesztek. |
| A kimenet és a repó titokmentes. | Secret scanning a CI-ban, a kimenet átvizsgálása tipikus tokenmintákra. |
| A backend leállása esetén a publikus oldal (a hivatkozott képekkel és fájlokkal együtt) tovább működik; a sikertelen fájlművelet vagy érvénytelen formátum nem omlasztja össze a rendszert. | Backend-leállítási teszt, negatív tesztek a fájlkezelő modulon. |
| Az adatok rendszeresen mentődnek, és a visszaállítás dokumentált. | Visszaállítási teszt. |
| Egy új példány a dokumentáció alapján egy órán belül üzembe helyezhető. | Telepítési próba tiszta környezetben. |
| A publikus sablon szemantikus HTML-t használ, az Accessibility pontszám legalább 90. | Lighthouse és manuális ellenőrzés. |
| Az admin felület az aktuális Chrome, Firefox, Safari és Edge böngészőben használható, 360 px szélességtől. | Kézi teszt. |
| A kód TypeScript szigorú módban fordul, linter és automatikus tesztek futnak a CI-ban. | CI eredmények. |

## 7. Nyitott kérdések és kockázatok

| Kérdés / kockázat | Hatás | Felelős | Feloldás / döntés |
| --- | --- | --- | --- |
| Hol fut a backend és milyen erőforrás-korláttal? | Erőforrás-lábnyom, költség, stabilitás. | Hallgató | **Eldöntve:** Oracle Cloud Always Free Micro (1 GB RAM, 1/8 OCPU) 256 MB Docker memória-limittel; tartalék: kis VPS (≤ 5 EUR/hó). |
| Hol fut az admin felület és a publikus oldal? | Szétválasztás, 0 állandó szerverigény. | Hallgató | **Eldöntve:** GitHub Pages, két elkülönített eredeten; tartalék: Cloudflare Pages. |
| Hány blogbejegyzést jelenítsünk meg a feedből? | A blogrész tartalma és frissessége. | Hallgató | **Eldöntve:** Alapértelmezetten a legutóbbi 10 bejegyzés, a weboldal-beállításokban konfigurálható. |
| Van-e levelezés (SMTP) a jelszó-beállításhoz? | Felhasználók bevezetése. | Hallgató | Az MVP-ben nincs külső SMTP függőség: az adminisztrátor ideiglenes jelszót ad, amelyet az első belépéskor kötelező lecserélni. |
| Szükséges-e piszkozat-előnézet az első verzióban? | Szerkesztői kényelem. | Hallgató, témavezető | Bővítés, az MVP-ben nem szerepel. |
| Mi legyen a tartalommal, ha a sablont cserélik? | Az oldalak megjelenése, a blokkok kompatibilitása. | Hallgató | A blokkok sablonfüggetlenek; a sablon csak megjelenít. |

## 8. Kezdeti technikai javaslat és kutatási összehasonlítás

### Kutatási módszertan

A projekt központi kérdése, hogy egy kisebb szervezet számára mely architektúra biztosítja a **legkisebb folyamatos erőforrás-igényt (RAM, CPU, futó folyamatok száma)** úgy, hogy közben teljesíti a biztonsági, adattulajdonjogi és funkcionális elvárásokat. A kutatás két szakaszból áll:

1. **1. félév — Elméleti és dokumentáció-alapú összehasonlítás:** Három eltérő paradigmát képviselő backend-megközelítés (egyetlen natív bináris: PocketBase; menedzselt BaaS: Firebase; Git-alapú: GitHub + Decap CMS), valamint a hozzájuk tartozó hostingopciók értékelése hivatalos, dátummal ellátott adatok és súlyozott döntési mátrix alapján.
2. **2. félév — Empirikus erőforrás-benchmark:** Egységes, reprodukálható mérőkörnyezetben (Docker konténer, 256 MB RAM-limit) a kiválasztott PocketBase backend és a Git-alapú OAuth-proxy üresjárati és terhelés alatti RAM/CPU-fogyasztásának, indítási idejének, valamint a teljes publikálási ciklus (build + deploy) futási idejének mérése és dokumentálása.

### 1. Backend-megközelítések összehasonlítása

*Az alábbi adatok a szolgáltatók hivatalos dokumentációi alapján rögzítve (ellenőrzés dátuma: 2026. december 1.; források: pocketbase.io, oracle.com/cloud/free, firebase.google.com/pricing, docs.github.com).*

| Szempont | PocketBase (saját üzemeltetés) | Firebase (Spark ingyenes csomag) | Git-alapú (GitHub + Decap CMS) |
| --- | --- | --- | --- |
| **Folyamatos erőforrás-igény (RAM / CPU / folyamat)** | **1 natív Go bináris + beágyazott SQLite:** ~30–80 MB üresjárati RAM, <1% üresjárati CPU, nincs külön adatbázis-szerver. | **0 saját állandó RAM/CPU** (szervermentes, menedzselt infrastruktúra). | **Nincs adatbázis**, de a böngészős hitelesítéshez jellemzően külön futó OAuth-proxy (Node/Go, ~20–60 MB RAM) vagy serverless függvény kell. |
| **Költség** | **0 EUR/hó** (nyílt forráskódú; Always Free Micro példányon ingyenes, tartalék VPS ≤ 5 EUR/hó). | **0 EUR/hó** a Spark csomagban; szerver oldali publikálási hookhoz (Cloud Functions) és új Storage vödrökhöz bankkártyás **Blaze** csomag szükséges. | **0 EUR/hó** publikus repóval GitHub Free csomagban. |
| **Ingyenes csomag korlátai** | A választott mikropéldány szabja meg (Oracle Always Free Micro: 1/8 OCPU, 1 GB RAM, 200 GB Block Volume, 10 TB/hó forgalom); nincs API-hívásszám-kvóta. | Firestore: 1 GiB tárhely, 50 000 olvasás / 20 000 írás naponta, 10 GiB/hó kimenő forgalom. Auth: 50 000 MAU. Hosting: 10 GB tárhely, 360 MB/nap. | GitHub Pages: max. 1 GB publikált oldal, 1 GB ajánlott repóméret, 100 GB/hó sávszélesség, csak publikus repó. Actions: publikus repón ingyenes (priváton 2 000 perc/hó). |
| **Adatok tulajdonjoga** | **Teljes:** egyetlen SQLite fájl és fájlkönyvtár, bármikor szabadon menthető és költöztethető. | **Korlátozott (vendor lock-in):** a szolgáltató NoSQL infrastruktúráján, exportáláshoz külön eszközök kellenek. | **Teljes:** Markdown/JSON fájlok a Git repóban, verziózva. |
| **Telepítési és üzemeltetési ráfordítás** | Közepes: 1 bináris, reverse proxy (pl. Caddy) HTTPS-hez, automatizált mentési szkript és verziófrissítés. | Alacsony: nincs szerverüzemeltetés, csak projekt- és SDK-konfiguráció. | Közepes: nincs DB, de külső OAuth-átjáró konfigurálása és üzemeltetése szükséges. |
| **Hitelesítési biztonság és szerepkörök** | Beépített jelszavas hitelesítés, JWT és kollekciószintű szerepkör-szabályok; a frissítés az üzemeltető feladata. | Érett, Google által menedzselt hitelesítés és finom szemcséjű Security Rules. | GitHub-fiók kötelező minden szerkesztőnek; a szerepkör-szintű jogosultságkezelés durva szemcséjű (repó-jogosultságokra épül). |
| **Várható terhelés és funkcionális illeszkedés** | Kis szervezetnél (néhány szerkesztő, ritka írás) bőséges; beépített fájltárolás és szerver oldali hook a titokvédő publikáláshoz. | Terhelésre bőséges, de a titokvédő publikálási végpont (Cloud Functions) fizetős csomagot igényel. | Strukturált rekordok relációi és bináris médiafájlok tárolása a Git repóban gyorsan eléri az 1 GB-os ajánlott korlátot. |

### Súlyozott döntési mátrix (1–5 skála, 5 = legjobb)

A súlyozás a kiírás prioritásait tükrözi: legnagyobb súlyt a **folyamatos erőforrás-igény (25%)** és a **költség / ingyenes korlátok (20%)** kapnak.

| Szempont | Súly | PocketBase | Firebase (Spark) | Git-alapú (Decap) |
| --- | ---: | ---: | ---: | ---: |
| Folyamatos erőforrás-igény (RAM/CPU) | 25% | 5 (1,25) | 5 (1,25) | 4 (1,00) |
| Költség és ingyenes csomag korlátai | 20% | 4 (0,80) | 3 (0,60) | 4 (0,80) |
| Adatok tulajdonjoga és hordozhatósága | 15% | 5 (0,75) | 2 (0,30) | 5 (0,75) |
| Hitelesítési biztonság és szerepkörök | 15% | 4 (0,60) | 5 (0,75) | 2 (0,30) |
| Telepítési és üzemeltetési ráfordítás | 15% | 3 (0,45) | 5 (0,75) | 3 (0,45) |
| Várható terhelés és funkcionális illeszkedés | 10% | 5 (0,50) | 3 (0,30) | 2 (0,20) |
| **Súlyozott összpontszám** | **100%** | **4,35** | **3,95** | **3,50** |

**A választás indoklása (PocketBase — 4,35 pont):**
- **Minimális erőforrás-lábnyom önállóan:** Egyetlen statikusan fordított Go bináris beágyazott SQLite adatbázissal, külön adatbázis-szerver nélkül. A 256 MB RAM-korlátos mikropéldányon is kényelmesen elfut, miközben a publikus forgalom egyáltalán nem terheli.
- **Teljes funkcionális illeszkedés fizetős kiegészítők nélkül:** A Firebase a szervermentes működés ellenére azért marad alul, mert a publikálást indító szerver oldali végponthoz (hogy a GitHub token ne kerüljön a kliensbe) és új fájltároló vödrökhöz bankkártyás Blaze csomag kell, emellett erős a szolgáltatóhoz kötöttség.
- **Jobb szerepkör- és médiakezelés, mint a Git-alapú megközelítésnél:** A Git-alapú CMS-eknél minden szerkesztőnek GitHub-fiók kell, a bináris fájlok növelik a repót, és a finom szerepkör-szabályozás korlátozott. A PocketBase ezeket beépítve, teljes adattulajdonjog mellett oldja meg.

### 2. Hostingmegközelítések összehasonlítása és választása

| Réteg | Jelöltek | Fő jellemzők és korlátok | Választás és indoklás |
| --- | --- | --- | --- |
| **Backend host** | **Oracle Cloud Always Free Micro** (1/8 OCPU, 1 GB RAM, 0 EUR/hó) vs. **Kis VPS** (pl. Hetzner/Contabo, 2 GB RAM, ~4–5 EUR/hó) vs. **PaaS** (pl. Render/Fly.io ingyenes/mikro, alvó mód / hidegindítás) | A PaaS ingyenes csomagok alvó módja lassítja az admin belépést és megszakíthatja a hookokat; a kis VPS megbízható, de havi díjas; az Always Free Micro 0 EUR/hó és szigorú hardveres korláton (1 GB RAM) bizonyítja a kis erőforrás-igényt. | **Oracle Cloud Always Free Micro** (256 MB Docker memória-limittel). Tartalék: **kis VPS (≤ 5 EUR/hó)**, ha a régiós kapacitás korlátozott. |
| **Statikus host (publikus + admin)** | **GitHub Pages** (0 EUR/hó, 1 GB oldal, 100 GB/hó, publikus repó) vs. **Cloudflare Pages** (0 EUR/hó, korlátlan sávszélesség, privát repó is) | Mindkettő 0 állandó alkalmazásszerver RAM/CPU-igényű CDN-alapú statikus kiszolgálás. A kiírás kifejezetten előnyben részesíti a GitHub-alapú generálást és telepítést. | **GitHub Pages** (szoros GitHub Actions integráció, egységes ökoszisztéma). Tartalék: **Cloudflare Pages**, ha privát repó vagy nagyobb sávszélesség szükséges. |

### Javasolt megoldás

A rendszer egyetlen folyamatosan futó komponense a 256 MB memória-limittel futtatott **PocketBase** backend (Oracle Cloud Always Free Micro példányon), amely az adatokat, a hitelesítést, a fájlokat és az API-szabályokat kezeli. Az admin felület statikus SvelteKit SPA (GitHub Pagesen, külön eredeten), amely a backend API-ját hívja a felhasználó tokenjével. A „Publikálás” gomb nem a GitHub API-t hívja, mert ehhez a tokent a böngészőkódba kellene tenni. Helyette a backend saját, hitelesítést és szerepkört ellenőrző végpontját hívja, amelynek szerver oldali hookja a GitHub Actions buildet indítja; a GitHub tokent csak a backend ismeri. A build a publikus API-ból lekéri a weboldal publikus beállításait (`sites`) és a publikált tartalmat, validálja a megosztott tartalom-szerződéssel, letölti és becsomagolja a hivatkozott fájlokat, letölti a külső blog nyilvános feedjét, SvelteKit sablonnal statikus oldalt generál, és GitHub Pagesre telepíti. A build végén állapotot jelez vissza a backendnek.

### Technológiai irány

| Terület | Jelölt technológia / megközelítés | Megfontolás oka | Nyitott kérdés / kockázat |
| --- | --- | --- | --- |
| Backend, hitelesítés, fájltárolás | PocketBase (SQLite), Oracle Always Free Micro (256 MB limit) | Legkisebb állandó RAM/CPU-lábnyom, 0 EUR/hó, teljes adattulajdonjog, beépített auth és fájlkezelés | Always Free kapacitás-elérhetőség; verziófrissítések kompatibilitása. |
| Admin felület | SvelteKit statikus adapterrel, SPA módban, TypeScript (GitHub Pages) | 0 állandó szervererőforrás, közös stack a sablonnal, elkülönített eredet | A statikus SPA hitelesítésének és CORS-beállításainak kezelése. |
| Publikus sablon | SvelteKit előrenderelve, TypeScript | A kiírás szerint Vue vagy SvelteKit, 0 szerveroldali futásidejű igény | Második sablon (Vue) csak bővítésként. |
| Generátor | Node.js alapú TypeScript szkript a buildben | Tartalom lekérése, validálás, fájlok becsomagolása, feed feldolgozása | A feed formátumának változása. |
| Tartalom-szerződés és validáció | Megosztott TypeScript-csomag típusokkal és Zod-sémákkal | Az admin, a generátor és a sablon közötti jól definiált határ | A séma és a backend modell szinkronban tartása. |
| Backend hookok | TypeScript forrás, `esbuild`-del Goja-kompatibilis JS-re fordítva | A „teljes egészében TypeScript” követelmény teljesítése | A PocketBase JS-motorja (Goja) által támogatott ES-funkciók köre. |
| Build és hosting | GitHub Actions, GitHub Pages | Kiírás szerinti preferencia, 0 állandó alkalmazásszerver | A publikus repó követelménye ingyenes csomagon; 1 GB kimeneti korlát. |
| Repó és minőség | Monorepó, linter, tesztek, secret scanning, Docker benchmark | Reprodukálható mérések, közös típusok, egységes verziókezelés | Titok ne kerüljön a repóba. |

### Kezdeti architektúravázlat

```mermaid
flowchart LR
  ED["Szerkesztő"]
  VIS["Látogató"]
  FEED["Külső blog<br/>RSS / Atom"]
  subgraph ADM["Védett zóna"]
    ADMIN["Admin felület<br/>statikus SPA - GitHub Pages<br/>0 szerver RAM/CPU"]
    PB[("PocketBase - Micro VM<br/>egyedüli futó komponens<br/>≤ 100 MB üresjárati RAM")]
  end
  subgraph CI["Build zóna - eseményvezérelt"]
    GA["GitHub Actions<br/>generátor + fájlcsomagolás + sablon"]
  end
  subgraph PUB["Nyilvános zóna"]
    SITE["Publikus oldal<br/>GitHub Pages<br/>0 szerver RAM/CPU"]
  end
  ED --> ADMIN
  ADMIN -->|"JWT, REST"| PB
  PB -->|"repository_dispatch<br/>token csak itt"| GA
  GA -->|"publikus API:<br/>sites, publikált tartalom, fájlok"| PB
  FEED -->|"RSS / Atom"| GA
  GA -->|"deploy (HTML + média)"| SITE
  VIS --> SITE
```

A publikálás folyamata:

```mermaid
sequenceDiagram
  actor E as Szerkesztő
  participant A as Admin felület
  participant P as Backend
  participant G as GitHub Actions
  participant H as GitHub Pages
  E->>A: Publikálás gomb
  A->>P: POST /api/cms/publish (JWT)
  P->>P: szerepkör-ellenőrzés, build rekord: queued
  P->>G: repository_dispatch (szerver oldali token)
  G->>P: sites és publikált tartalom + fájlok lekérése (publikus API)
  G->>G: validálás, fájlok becsomagolása, feed letöltése, statikus build
  G->>H: telepítés
  G->>P: állapot visszajelzése (success vagy failed)
  A->>P: állapot lekérdezése
  P-->>A: sikeres vagy hibaüzenet
```

Egymás után indított buildeknél a CI csak a legfrissebb futást tartja meg (concurrency csoport), és a telepítés csak sikeres build után történik.

### Adatmodell és hozzáférési szabályok

```mermaid
erDiagram
  SITES ||--o{ PAGES : tartalmaz
  SITES ||--o{ RECORDS : tartalmaz
  SITES ||--o{ FILES : tartalmaz
  SITES ||--o{ BUILDS : "build-jei"
  USERS ||--o{ BUILDS : inditja
  PAGES }o--o{ FILES : hivatkozik
```

| Kollekció | Főbb mezők | Publikus olvasás | Szerkesztő | Adminisztrátor |
| --- | --- | --- | --- | --- |
| users | e-mail, jelszó, szerepkör | Nem | Csak saját profil | Teljes kezelés |
| sites | név, slug, sablon, blog feed URL, max bejegyzésszám | Igen (csak publikus konfigurációs mezők) | Olvasás | Teljes kezelés |
| pages | weboldal, cím, slug, állapot, blokkok, leírás, sorrend | Csak publikált | Teljes kezelés | Teljes kezelés |
| records | weboldal, típus, cím, állapot, adatok | Csak publikált | Teljes kezelés | Teljes kezelés |
| files | weboldal, fájl, cím, alt-szöveg | Csak publikált tartalomban használt fájl (build idejű letöltéshez) | Feltöltés, olvasás, törlés | Teljes kezelés |
| builds | állapot, kezdés és befejezés, üzenet, futás URL | Nem | Olvasás | Teljes kezelés |

A hozzáférési szabályok alapértelmezetten tiltanak, és csak a táblázatban szereplő műveleteket engedik. Automatikus jogosultsági teszt ellenőrzi őket. A blokkok típusos szerkezetét (cím, szöveg, kép, lista, hivatkozás, blogfeed) a megosztott tartalom-szerződés írja le, amellyel az admin mentés előtt, a generátor build előtt validál.

### Titokkezelés

| Titok / adat | Hol tárolva | Ki használja | Kerülhet a kimenetbe vagy a repóba? |
| --- | --- | --- | --- |
| GitHub dispatch token | A backend szerver környezeti változója | A backend hookja | Nem |
| Build-állapot visszajelzési titok | A CI titkai és a backend környezete | A CI és a backend | Nem |
| Telepítési jogosultság | A CI beépített, szűkített jogosultsága | A CI | Nem |
| Backend címe, `sites` publikus mezők (név, sablon, blog feed URL) | Nyilvános konfiguráció / publikus API | A build, a publikus oldal | Igen, nem titok |

A külső blog feedje nyilvános, ezért a blogintegrációhoz nem kell titok. A build a publikus, csak a `sites` publikus mezőit és a publikált tartalmat adó API-t olvassa, így olvasási token sem kell hozzá.

### Megvalósíthatóság és technikai kockázatok

| Kockázat / feltételezés | A 2. félévre tervezett validáció | Tartalék megközelítés |
| --- | --- | --- |
| A PocketBase terhelés alatt is 200 MB RAM és 256 MB konténer-limit alatt marad. | Összehasonlító Docker benchmark üresjáratban és párhuzamos szerkesztői + build-lekérdezési terheléssel. | SQLite cache-méret hangolása vagy memórialimit növelése 512 MB-ra. |
| A backend hookja megbízhatóan és gyorsan indítja a GitHub Actions buildet. | Teszt build-indítás valós tartalomváltozással, az indulási idő és a sikeresség mérése. | Ütemezett és kézi build. |
| A GitHub token nem kerülhet a kliensbe. | A gomb a backend végpontját hívja, secret scanning és a kimenet átvizsgálása a CI-ban. | Token visszavonása és cseréje. |
| A külső blog feedje formátumot vált, nem elérhető vagy korlátozott. | Feldolgozó szkript tesztelése több feeddel és hibás bemenettel. | Hibatűrő feldolgozás, az utolsó sikeres lista használata, figyelmeztetés. |
| Az Oracle Cloud Always Free Micro kapacitás korlátozott vagy az adat elveszik. | VM létrehozása és tesztelése a 2. félév elején, rendszeres SQLite + fájl mentés, visszaállítási próba. | Kis VPS (≤ 5 EUR/hó, pl. Hetzner) ugyanazzal a PocketBase adatkészlettel. |
| A GitHub Pages az ingyenes csomagon publikus repót és max. 1 GB kimenetet enged. | A generált kimenet méretének ellenőrzése mintatartalommal (50 oldal, 50 kép). | Cloudflare Pages (korlátlan statikus sávszélesség, ingyenes privát repó). |
| A PocketBase verziófrissítései törhetik a kompatibilitást. | Verzió rögzítése, migrációs fájlok, frissítés előtti mentés. | Visszaállítás az előző verzióra. |
| A TypeScript hookok futtathatók a PocketBase Goja JS-környezetében. | A publikálási hook prototípusa TypeScriptben, `esbuild` ES2019/CommonJS targettel fordítva. | Szigorúbb `esbuild` target (ES5/ES6) vagy külön kis TypeScript worker végpont. |
| Rosszindulatú tartalom (XSS) kerül a Markdownba vagy a fájlokba. | Biztonsági tesztek, Markdown-megtisztítás, SVG tiltása. | Szigorúbb tartalombiztonsági irányelv (CSP) és típuslista. |