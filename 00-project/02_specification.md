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
| Telepítő / üzemeltető | Új példány üzembe helyezése, mentés, frissítés | Telepíti a backendet, beállítja a buildfolyamatot és a titkokat, létrehozza az első adminisztrátort. Nem napi tartalomkezelő. |
| Témavezető / értékelő | A megvalósítás ellenőrzése | Kipróbálja a fő folyamatokat, megvizsgálja a generált kimenetet és a tesztjelentést. |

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
- **Fő folyamat:** A dokumentált lépések szerint üzembe helyezi a backendet (Oracle Cloud Always Free), beállítja a titkokat és a buildfolyamatot (GitHub Actions + Pages), létrehozza az első adminisztrátort, majd lefuttatja az első buildet.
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
| A generált publikus oldal és az admin felület alkalmazásszerver nélkül, statikusan fut. A backend az egyetlen folyamatosan futó komponens. | Garantálja az alacsony költséget és a gyors betöltődést. |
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
| A mintaoldal mobil Lighthouse Performance pontszáma legalább 90, az LCP legfeljebb 1,5 s szimulált gyors 4G hálózaton. | Lighthouse a generált mintaoldalon. |
| A backend üresjáratban 100 MB alatti, terhelés alatt 200 MB alatti RAM-ot használ. | Erőforrás-mérés tesztkörnyezetben, mintaterheléssel. |
| A havi üzemeltetési költség 0 EUR/hó (Oracle Cloud Always Free + GitHub ingyenes csomag; tartalék VPS esetén legfeljebb 5 EUR/hó). | Költségelemzés, tényleges számlák / csomaglimitek ellenőrzése. |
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
| Hol fut a backend? | Költség, stabilitás, adatbiztonság. | Hallgató | **Eldöntve:** Oracle Cloud Always Free ARM VM (0 EUR/hó); tartalék: kis VPS (≤ 5 EUR/hó). |
| Hol fut az admin felület? | Szétválasztás és telepítési egyszerűség. | Hallgató | **Eldöntve:** GitHub Pages, a publikus oldaltól elkülönített eredeten / repóban. |
| Hány blogbejegyzést jelenítsünk meg a feedből? | A blogrész tartalma és frissessége. | Hallgató | **Eldöntve:** Alapértelmezetten a legutóbbi 10 bejegyzés, a weboldal-beállításokban konfigurálható. |
| Van-e levelezés (SMTP) a jelszó-beállításhoz? | Felhasználók bevezetése. | Hallgató | Az MVP-ben nincs külső SMTP függőség: az adminisztrátor ideiglenes jelszót ad, amelyet az első belépéskor kötelező lecserélni. |
| Szükséges-e piszkozat-előnézet az első verzióban? | Szerkesztői kényelem. | Hallgató, témavezető | Bővítés, az MVP-ben nem szerepel. |
| Mi legyen a tartalommal, ha a sablont cserélik? | Az oldalak megjelenése, a blokkok kompatibilitása. | Hallgató | A blokkok sablonfüggetlenek; a sablon csak megjelenít. |

## 8. Kezdeti technikai javaslat

### Javasolt megoldás

A rendszer egyetlen folyamatosan futó komponense egy kis erőforrás-igényű PocketBase backend (Oracle Cloud Always Free VM-en), amely az adatokat, a hitelesítést, a fájlokat és az API-szabályokat kezeli. Az admin felület statikus SvelteKit SPA (GitHub Pagesen, külön eredeten), amely a backend API-ját hívja a felhasználó tokenjével. A „Publikálás” gomb nem a GitHub API-t hívja, mert ehhez a tokent a böngészőkódba kellene tenni. Helyette a backend saját, hitelesítést és szerepkört ellenőrző végpontját hívja, amelynek szerver oldali hookja a GitHub Actions buildet indítja; a GitHub tokent csak a backend ismeri. A build a publikus API-ból lekéri a weboldal publikus beállításait (`sites`) és a publikált tartalmat, validálja a megosztott tartalom-szerződéssel, letölti és becsomagolja a hivatkozott fájlokat, letölti a külső blog nyilvános feedjét, SvelteKit sablonnal statikus oldalt generál, és GitHub Pagesre telepíti. A build végén állapotot jelez vissza a backendnek.

### Kutatási kérdések

| Vizsgálat | Összehasonlított változatok | Mért értékek |
| --- | --- | --- |
| Adattárolási, hitelesítési, fájltárolási és hostingmegközelítés | PocketBase (Oracle Cloud Always Free), Firebase (Spark), Git-alapú (GitHub + Decap CMS) | Költség, ingyenes csomag korlátai, adatok tulajdonjoga, telepítési ráfordítás, hitelesítési biztonság, várható terhelés |
| Build indítása tartalomváltozáskor | Backend hook és repository dispatch, ütemezett build, kézi indítás | Indulási idő, megbízhatóság, titokkezelés |
| Blogintegráció | Build idejű RSS/Atom feldolgozás gyorsítótárral, illetve gyorsítótár nélkül | Hibatűrés, frissesség, a feed korlátai |
| Üzemeltetési igény | A választott backend tesztkörnyezetben | RAM, CPU, havi költség |

### Backend- és hostingmegközelítések összehasonlítása

*Az alábbi adatok a szolgáltatók hivatalos dokumentációi alapján rögzítve (ellenőrzés dátuma: 2026. december 1.; források: oracle.com/cloud/free, firebase.google.com/pricing, docs.github.com).*

| Szempont | PocketBase (Oracle Cloud Always Free) | Firebase (Spark ingyenes csomag) | Git-alapú (GitHub + Decap CMS) |
| --- | --- | --- | --- |
| **Költség** | **0 EUR/hó** (szoftver nyílt forráskódú, Always Free VM ingyenes; tartalék VPS ≤ 5 EUR/hó). | **0 EUR/hó** a Spark csomagban; Cloud Functions és új Cloud Storage vödrök használatához bankkártyás Blaze csomag kell. | **0 EUR/hó** publikus repóval GitHub Free csomagban. |
| **Ingyenes csomag korlátai** | Oracle Always Free: 2 ARM OCPU, 12 GB RAM, 200 GB Block Volume, 10 TB/hó kimenő forgalom (kapacitás-elérhetőség régiónként változó). | Firestore: 1 GiB tárhely, 50 000 olvasás / 20 000 írás naponta, 10 GiB/hó egress. Auth: 50 000 MAU (Identity Platformmal 3 000 DAU). Hosting: 10 GB tárhely, 360 MB/nap forgalom. | GitHub Pages: max. 1 GB publikált oldal, 1 GB ajánlott repóméret, 100 GB/hó sávszélesség (soft limit), 10 perc deploy timeout, csak publikus repó. Actions: publikus repón ingyenes (priváton 2 000 perc/hó). |
| **Adatok tulajdonjoga** | Teljes: egyetlen SQLite fájl és fájlkönyvtár, bárhová szabadon költöztethető. | Szolgáltatóhoz kötött (vendor lock-in), exportáláshoz külön eszközök kellenek. | Teljes: az adatok Markdown/JSON fájlként a Git repóban, verziózva vannak. |
| **Telepítési ráfordítás** | Közepes: egyetlen bináris, reverse proxy (pl. Caddy) HTTPS-hez és mentési szkript beállítása. | Alacsony: nincs szerverüzemeltetés, csak projekt- és SDK-konfiguráció. | Közepes: nincs adatbázis, de a hitelesítéshez külön OAuth-átjáró (proxy) szükséges. |
| **Hitelesítési biztonság** | Beépített jelszavas hitelesítés és JWT, szerepkör-alapú API-szabályok; a frissítés az üzemeltető feladata. | Érett, Google által menedzselt hitelesítés és biztonsági szabályok. | GitHub-fiókra épül; minden szerkesztőnek GitHub-fiók kell, a jogosultságkezelés durva szemcséjű. |
| **Várható terhelés** | Kis szervezetnél (néhány szerkesztő, ritka írás) bőven elegendő, ~30–80 MB RAM üresjáratban. | Kis szervezetnél bőségesen elegendő. | Kis szervezetnél elegendő, de nagyobb médiafájloknál a Git repó méretkorlátja szűk keresztmetszet. |

**Döntés:** PocketBase (Oracle Cloud Always Free VM-en) + GitHub Actions és GitHub Pages kombináció. Indoklás: a folyamatos költség 0 EUR/hó, az adatok teljes tulajdonjoga megmarad, a hitelesítés, a szerepkör-szabályok és a fájlkezelés egyetlen alacsony erőforrás-igényű komponensben elérhető, és a szerver oldali hookkal megvalósítható a titokvédő publikálási végpont (amihez Firebase-ben már fizetős Blaze csomagú Cloud Functions kellene).

### Technológiai irány

| Terület | Jelölt technológia / megközelítés | Megfontolás oka | Nyitott kérdés / kockázat |
| --- | --- | --- | --- |
| Backend, hitelesítés, fájltárolás | PocketBase (SQLite), Oracle Cloud Always Free VM | Kis erőforrásigény, 0 EUR/hó, beépített hitelesítés, fájlkezelés, API-szabályok | Always Free kapacitás-elérhetőség; verziófrissítések kompatibilitása. |
| Admin felület | SvelteKit statikus adapterrel, SPA módban, TypeScript (GitHub Pages) | Egy stack az admin és a sablon számára, statikus kimenet, elkülönített eredet | A statikus SPA hitelesítésének és CORS-beállításainak kezelése. |
| Publikus sablon | SvelteKit előrenderelve, TypeScript | A kiírás szerint Vue vagy SvelteKit | Második sablon (Vue) csak bővítésként. |
| Generátor | Node.js alapú TypeScript szkript a buildben | Tartalom lekérése, validálás, fájlok becsomagolása, feed feldolgozása | A feed formátumának változása. |
| Tartalom-szerződés és validáció | Megosztott TypeScript-csomag típusokkal és Zod-sémákkal | Az admin, a generátor és a sablon közötti jól definiált határ | A séma és a backend modell szinkronban tartása. |
| Backend hookok | TypeScript forrás, `esbuild`-del Goja-kompatibilis JS-re fordítva | A „teljes egészében TypeScript” követelmény teljesítése | A PocketBase JS-motorja (Goja) által támogatott ES-funkciók köre. |
| Build és hosting | GitHub Actions, GitHub Pages | Ingyenes, verziókezelt, statikus oldalakhoz illő | A publikus repó követelménye ingyenes csomagon; 1 GB kimeneti korlát. |
| Repó és minőség | Monorepó, linter, tesztek, secret scanning a CI-ban | Közös típusok, egységes verziókezelés | Titok ne kerüljön a repóba. |

### Kezdeti architektúravázlat

```mermaid
flowchart LR
  ED["Szerkesztő"]
  VIS["Látogató"]
  FEED["Külső blog<br/>RSS / Atom"]
  subgraph ADM["Védett zóna"]
    ADMIN["Admin felület<br/>statikus SPA - GitHub Pages"]
    PB[("Backend - Oracle Cloud<br/>adat, auth, fájlok, hookok")]
  end
  subgraph CI["Build zóna"]
    GA["GitHub Actions<br/>generátor + fájlcsomagolás + sablon"]
  end
  subgraph PUB["Nyilvános zóna"]
    SITE["Publikus oldal<br/>GitHub Pages"]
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
| A backend hookja megbízhatóan és gyorsan indítja a GitHub Actions buildet. | Teszt build-indítás valós tartalomváltozással, az indulási idő és a sikeresség mérése. | Ütemezett és kézi build. |
| A GitHub token nem kerülhet a kliensbe. | A gomb a backend végpontját hívja, secret scanning és a kimenet átvizsgálása a CI-ban. | Token visszavonása és cseréje. |
| A külső blog feedje formátumot vált, nem elérhető vagy korlátozott. | Feldolgozó szkript tesztelése több feeddel és hibás bemenettel. | Hibatűrő feldolgozás, az utolsó sikeres lista használata, figyelmeztetés. |
| Az Oracle Cloud Always Free kapacitás korlátozott vagy az adat elveszik. | VM létrehozása és tesztelése a 2. félév elején, rendszeres SQLite + fájl mentés, visszaállítási próba. | Kis VPS (≤ 5 EUR/hó, pl. Hetzner) ugyanazzal a PocketBase adatkészlettel. |
| A GitHub Pages az ingyenes csomagon publikus repót és max. 1 GB kimenetet enged. | A generált kimenet méretének ellenőrzése mintatartalommal (50 oldal, 50 kép). | Cloudflare Pages (korlátlan statikus sávszélesség, ingyenes privát repó). |
| A PocketBase verziófrissítései törhetik a kompatibilitást. | Verzió rögzítése, migrációs fájlok, frissítés előtti mentés. | Visszaállítás az előző verzióra. |
| A TypeScript hookok futtathatók a PocketBase Goja JS-környezetében. | A publikálási hook prototípusa TypeScriptben, `esbuild` ES2019/CommonJS targettel fordítva. | Szigorúbb `esbuild` target (ES5/ES6) vagy külön kis TypeScript worker végpont. |
| Rosszindulatú tartalom (XSS) kerül a Markdownba vagy a fájlokba. | Biztonsági tesztek, Markdown-megtisztítás, SVG tiltása. | Szigorúbb tartalombiztonsági irányelv (CSP) és típuslista. |