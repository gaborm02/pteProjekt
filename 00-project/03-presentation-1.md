---
title: "Alacsony költségű headless CMS és statikus weboldalgenerátor"
text-scale: 110%
h1-scale: 130%
h2-scale: 110%
---

<!-- @slide Projekt bemutató -->
# Alacsony költségű headless CMS és statikus weboldalgenerátor

- Szerző: Mándity Gábor
- Neptun: F0I4OY
- Témavezető: Laborci Gergely
- Projektazonosító: 2026-LG-03

---

<!-- @slide A Probléma -->
# A Probléma

- Kisebb szervezeteknek egyszerű weboldalra, blogra és adminfelületre van szükségük.
- A hagyományos monolitikus CMS-ek üzemeltetése drága és erőforrás-igényes.
- A folyamatosan futó szerverek magas RAM- és CPU-igénye állandó költséget jelent.
- A dinamikus rendszerek sérülékenyebbek és bonyolultabb karbantartást igényelnek.

---

<!-- @slide Célfelhasználók -->
# Célfelhasználók

- Kisebb cégek, egyesületek, non-profit szervezetek és tartalomkészítők.
- Akik minimális infrastruktúra-költséggel, biztonságos és gyors weboldalt szeretnének üzemeltetni.
- Szerkesztők, akik egyszerűen szeretnék kezelni a tartalmat egy átlátható adminisztrációs felületen.

---

<!-- @slide Tervezett hatókör -->
# Tervezett hatókör

- Minimális erőforrásigényű backend (PocketBase) hitelesítéssel és jogosultságkezeléssel.
- Statikusan kiszolgálható adminisztrációs felület a tartalom szerkesztéséhez.
- Normál oldalak, strukturált adatok (slug, metaadatok, tartalmi blokkok) és fájlok kezelése.
- Külső blog (pl. Substack / Medium RSS) integrálása build időben.
- Statikus weboldalgenerálás (SvelteKit / Vue) és automatikus telepítés (GitHub Actions + GitHub Pages).
- Szilárd TypeScript típusbiztonság a teljes rendszerben.

---

<!-- @slide Tervezett hatókör -->
# Tervezett hatókör

- Komplex monolitikus szerveroldali alkalmazás.
- Élesben futó dinamikus tartalomkezelő szerver a publikus oldalon.
- Bonyolult, több bérlős (multi-tenant) felhőszolgáltatás az első verzióban.

---

<!-- @slide Kezdeti felhasználói utak -->
# Kezdeti felhasználói utak

1. A szerkesztő bejelentkezik a statikus adminisztrációs felületre.
2. Új oldalt vagy tartalmi blokkot hoz létre, és fájlokat/képeket tölt fel.
3. Elmenti a tartalmat (piszkozatként vagy publikálásra készen).
4. A "Publikálás" gombra kattintva elindítja az automatizált folyamatot.
5. A GitHub Actions lekéri a publikált CMS adatokat és a külső blog feedjét.
6. Legenerálja a tiszta statikus HTML/CSS/JS kimenetet, és frissíti a publikus weboldalt.

---

<!-- @slide Következő lépések -->
# Következő lépések

- Az adattárolási és hitelesítési opciók (PocketBase vs. Firebase vs. GitHub/Git-alapú CMS) alapos összehasonlítása és költségelemzése.
- A PocketBase backend, az adatmodellek és a TypeScript típusdefiníciók megtervezése.
- A statikus adminisztrációs felület és a SvelteKit/Vue alapú publikus sablon implementálása.
- A webhook-alapú GitHub Actions CI/CD pipeline konfigurálása a statikus publikáláshoz.