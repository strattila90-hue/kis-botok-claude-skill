---
name: github-meroora
description: 🧩 SKILL · GitHub keret mérőóra PWA. Akkor használd, ha a felhasználó a GitHub API keretét (pull, merge, feltöltés – REST "core" limit, GraphQL, keresés) akarja látni egy kör alakú, nyomásmérő-szerű, önállóan frissülő kijelzőn, vagy ezt az appot kéri letöltésre / telepítésre / hosztolásra.
---

# 🧩 GitHub Mérőóra (PWA)

Egyetlen kör alakú mérőóra, ami a `https://api.github.com/rate_limit` végpontból mutatja,
hány százalékon áll a GitHub kereted. A lekérdezés maga nem fogyasztja a keretet.

## Fájlok
- `index.html` – a teljes app (SVG óra + logika, inline)
- `manifest.webmanifest`, `sw.js` – PWA telepítés és offline indulás
- `icon-180.png`, `icon-192.png`, `icon-512.png` – ikonok

## Működés
Koppintásra váltó 4 kijelzés (alul pöttyök mutatják, hol tartasz):
1. **API · PULL · MERGE · FELTÖLTÉS** – óránkénti REST keret (`/rate_limit`), percenként frissül.
2. **HAVI KERET** – e havi Actions percek a csomagod ingyenes keretéhez képest
   (Free 2000, Pro 3000 perc; macOS ×10, Windows ×2 szorzó; nyilvános repók nem számítanak).
3. **NAPI KERET** – mai Actions percek a havi keret napi arányos részéhez képest.
4. **FIZETENDŐ** – „NEM” zölden, ha semmit nem kell fizetni, különben az összeg pirosan;
   alatta a havi forgalom (bruttó) és az ingyenes keretből fedezett rész.
A 2–4. a `/users/{login}/settings/billing/usage` végpontból jön, 10 percenként frissül.

**Alsó menüsáv három füllel:**
- **Óra** – a mérőóra.
- **Tokenek** – tokenek névvel, kártyákon. Koppintásra lesz aktív (vagy „Token nélkül”).
  Minden kártyán állapot (érvényes, @felhasználó, Plan jog, lejárat), Ellenőrzés / Szerkesztés / Törlés.
  „+ Új token”: alulról felcsúszó ablak (név, token, 👁, Beillesztés, lejárat), mentés előtt a GitHubnál ellenőriz.
  A fül ikonján sárga pötty: 7 napon belül lejár vagy hiányzik a Plan jog; piros: lejárt / érvénytelen.
- **Súgó** – a kijelzések magyarázata és a tokenkészítés lépései.

A 2–4. kijelzéshez fine-grained token kell **Account permissions → Plan: Read-only** joggal.
A tokenek csak a böngésző localStorage-ében tárolódnak.

## Telepítés
A PWA-hoz HTTPS kell. Legegyszerűbb: a mappát feltölteni egy GitHub repóba, és bekapcsolni
a GitHub Pages-t (Settings → Pages → Deploy from branch). Utána a telefonon megnyitva:
„Hozzáadás a kezdőképernyőhöz” / „Alkalmazás telepítése”.

Helyi próba: `python3 -m http.server` a mappában, majd `http://localhost:8000`.

## Amit a GitHub NEM ad ki
- Nincs külön „merge” vagy „feltöltés” kvóta: ezek az API-n át a core keretből fogynak.
- A tartalom-létrehozási másodlagos limit (kb. 80/perc, 500/óra) nem kérdezhető le.
- A git push és fájlméret határok (100 MB/fájl) fixek, nem fogyó keretek.
