---
name: koltseghatekonysag
description: 🧩 SKILL · Költséghatékony munka és GitHub kímélő üzemmód. Használd minden push, kiadás, CI-futtatás, nagyobb átalakítás vagy subagent-indítás előtt, ha a GitHub Actions-perc, a modellhasználat vagy a heti keret számít; és ha egy CI-job azonnal, lépés nélkül „failure”-rel áll meg (számlázási keret). Megmondja, mit lehet olcsóbban, és mit tilos spórolásból kihagyni.
---

# 🧩 Költséghatékonyság – GitHub kímélő üzemmód

Cél: ugyanaz a minőség kevesebb Actions-percből, kevesebb tokenből. **A spórolás soha nem a minőségkapu kihagyása**: teszt, audit, biztonsági ellenőrzés nem kapcsolható ki a felhasználó kifejezett döntése nélkül.

## 1. Kímélő üzemmód – mikor kapcsold be
Be, ha: a felhasználó „kímélő üzemmódot / költséghatékonyságot” kér; a havi Actions-keret fogy; egy job ~2 mp alatt, lépés nélkül hibával zárult; vagy sok kis javítás vár. Be van kapcsolva = az alábbi 2–5. pont kötelező.

## 2. Push-fegyelem (a legnagyobb tétel)
1. **Kötegelés.** Egy logikai kiadás = egy push. Előbb helyben fusson minden teszt zölden, aztán egyszer menjen fel. Pushonkénti „apró javítás” tilos.
2. **Helyi teszt a CI helyett.** Amit helyben le lehet futtatni (build, lint, egység- és felületi teszt), azt futtasd helyben; a CI a megerősítés, nem a próbapad.
3. **Dokumentum-változás ne indítson teljes kört.** Csak `docs/`, `*.md` változásnál ne külön push legyen: vidd a következő kódos kiadással együtt. (Ha a projekt CI-je engedi, `paths-ignore`; de ha a védett ágra „zöld CI” kell, a szűrés nem hagyhatja ki az egyetlen kötelező ellenőrzést.)
4. **Ne indíts újra futást reflexből.** Előbb olvasd el a hibát; flaky tesztet javíts vagy jelöld, ne „rerun”-ozd háromszor.
5. **Egy ág, egy futás.** `concurrency` + `cancel-in-progress` maradjon bekapcsolva: az újabb push megállítja a régit.
6. **A fő ágon ne fusson újra, amit az ágon már lefutott.** Az ágon zöld commit fast-forwarddal kerüljön a fő ágra; a fő ágon a kiadás igazolása a telepítési állapot.

## 3. Workflow-tervezés (új vagy módosított CI-nél)
1. **Olcsó kapu elöl.** A gyors, olcsó ellenőrzések (build-egyezés, lint, őrök) előbb; a drága (böngészős, képernyőképes, több motoros) job csak azután – `needs:` vagy külön, kézi indítású job.
2. **Gyorsítótár.** `actions/setup-*` beépített cache; böngészőt, csomagot ne töltsön le minden futás nulláról, ha a cache-elés megbízható.
3. **Időkorlát minden jobra** (`timeout-minutes`), és minden telepítő lépésre külön: egy beragadt letöltés ne égesse el a teljes keretet.
4. **Mátrix csak indokkal.** Minden mátrix-elem külön perc; egy böngésző / egy verzió az alap, a többi ütemezve (éjszaka, hetente) vagy kézzel.
5. **Artifact és napló megőrzés rövidre** (pl. 7 nap), nagy melléklet csak hibánál.
6. **Privát vs. nyilvános repó.** Nyilvános repón az Actions ingyenes; privát repónál van havi keret (a csomagtól függ). A mérés: Settings › Billing › Usage. Mielőtt a nehéz munkát átrakod, a számokat nézd meg, ne becsüld.
7. **Mérés után optimalizálj:** perc / job / futás táblázat, a legdrágább elsőként.

## 4. Keret-leállás felismerése (nem kódhiba)
Jel: a jobok ~2 mp alatt, **lépés nélkül** „failure”-rel zárulnak; a check-run annotációja számlázási / költséglimit üzenetet ad.
- **Ne** javíts kódot, **ne** írj át tesztet, **ne** élesíts.
- Mondd meg a felhasználónak: a számlázási beállításban (Billing › Budgets and alerts) kell a keretet vagy a fizetést rendezni.
- Rendezés után indítsd újra a **megállt** futást (nem újat).

## 5. Modell- és tokenköltség
1. **Szűk kontextus.** Csak a szükséges fájlt / sávot olvasd (`offset` / `limit`, célzott keresés); ne tölts be egész nagy fájlt „biztos, ami biztos” alapon.
2. **Olcsó modell a rutinra,** erős modell a döntésre: keresés, olvasás, kivonatolás → `haiku`; ellenőrzés → `sonnet`; tervezés, kódírás, szintézis → főmodell (lásd `kis-botok`).
3. **Subagent csak, ha megéri:** 3+ független részfeladat vagy nagy kimenet. Egy fájlos változtatásnál a bot csak költség.
4. **Párhuzamos, szűk megbízás;** a botok nyers kimenete nem kerül a kódba.
5. **Ismételt olvasás tiltása.** Amit már beolvastál és nem változott, ne olvasd újra; a hosszú kimenetet szűrd (`head`, `grep`), ne öntsd a kontextusba.
6. **Mérj előtte-utána,** és a mért számot jelentsd.

## 6. Mit TILOS spórolásból
- Teszt, lint, audit, biztonsági ellenőrzés kikapcsolása vagy kihagyása (`--no-verify`, kikommentelt teszt, törölt job).
- Piros CI-vel élesítés; védett ág megkerülése.
- A fő ágra kerülő kód ellenőrizetlenül.
- Titkok, hitelesítő adatok kezelésének egyszerűsítése.
Ha a felhasználó kifejezetten kéri valamelyik kikapcsolását, a döntést idézd a commit-üzenetben / dokumentációban.

## 7. Ellenőrzőlista a push előtt (30 mp)
- [ ] Helyi tesztek zöldek?
- [ ] Egyetlen logikai kiadás van a pushban, nincs rá várakozó apró javítás?
- [ ] Csak dokumentum változott? → várj a következő kódos kiadásra.
- [ ] A munkaágra megy (nem a fő ágra), `cancel-in-progress` él?
- [ ] Van friss mérés (perc / futás), vagy legalább becslés a költségről?

## 8. Projektspecifikus rész
Egy konkrét projekt adatai (percek, jobnevek, ágszabályok) a **projekt saját** adapter-skilljében / `CLAUDE.md`-jében legyenek, ne ebben az általános skillben; ez a repó nyilvános lehet.
