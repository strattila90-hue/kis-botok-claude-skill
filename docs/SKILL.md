---
name: github-meroora
description: GitHub keret mérőóra PWA. Akkor használd, ha a felhasználó a GitHub API keretét (pull, merge, feltöltés – REST "core" limit, GraphQL, keresés) akarja látni egy kör alakú, nyomásmérő-szerű, önállóan frissülő kijelzőn, vagy ezt az appot kéri letöltésre / telepítésre / hosztolásra.
---

# GitHub Mérőóra (PWA)

Egyetlen kör alakú mérőóra, ami a `https://api.github.com/rate_limit` végpontból mutatja,
hány százalékon áll a GitHub kereted. A lekérdezés maga nem fogyasztja a keretet.

## Fájlok
- `index.html` – a teljes app (SVG óra + logika, inline)
- `manifest.webmanifest`, `sw.js` – PWA telepítés és offline indulás
- `icon-180.png`, `icon-192.png`, `icon-512.png` – ikonok

## Működés
- 60 másodpercenként és az app előtérbe kerülésekor magától frissül.
- Az órára koppintva vált: **PULL · MERGE · FELTÖLTÉS** (REST core) → **GRAPHQL** → **KERESÉS**.
- Zöld 0–60 %, sárga 60–80 %, piros 80–100 %.
- ⚙: opcionális GitHub token (jogosultság nélküli fine-grained PAT elég). Token nélkül
  IP-nkénti 60/óra keretet mutat, tokennel a fiók saját 5000/óra keretét. Csak a böngésző
  localStorage-ében tárolódik.

## Telepítés
A PWA-hoz HTTPS kell. Legegyszerűbb: a mappát feltölteni egy GitHub repóba, és bekapcsolni
a GitHub Pages-t (Settings → Pages → Deploy from branch). Utána a telefonon megnyitva:
„Hozzáadás a kezdőképernyőhöz” / „Alkalmazás telepítése”.

Helyi próba: `python3 -m http.server` a mappában, majd `http://localhost:8000`.

## Amit a GitHub NEM ad ki
- Nincs külön „merge” vagy „feltöltés” kvóta: ezek az API-n át a core keretből fogynak.
- A tartalom-létrehozási másodlagos limit (kb. 80/perc, 500/óra) nem kérdezhető le.
- A git push és fájlméret határok (100 MB/fájl) fixek, nem fogyó keretek.
