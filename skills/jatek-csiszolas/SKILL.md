---
name: jatek-csiszolas
description: 🧩 SKILL · AI-val készülő játék csiszolása, hogy ne legyen „slop”. Használd játékfejlesztésnél új funkció, képernyő, felirat vagy kezelőfelület-elem tervezésekor és megírása után, kiadás és megosztás előtt, és amikor tesztelői visszajelzést kell gyűjteni. Egyszerűsítés, egységes UI stílusútmutatóval, ikon szöveg helyett, élményt gyűjtő naplózás, kiadás előtti söprés.
---

# 🧩 Játékcsiszolás – AI-segítséggel, slop nélkül

Az Amatőr Játékfejlesztők csoport egyik posztja alapján (4 év kézi és 1 év AI-s fejlesztés tapasztalata). Az AI hajlamos mindent túltolni: több szöveg, szín, részlet és változó, mint amennyi kell. Ez a skill ezt fogja vissza. A játék sok embernek készül, nem csak a készítőjének.

## 1. Egyszerűsíts
- Új elem előtt kérdezd meg: **kell ez a játékhoz, vagy csak tetszik?** Ha csak tetszik, ne kerüljön bele.
- Kész munka után húzz: kevesebb szöveg, szín, részlet, változó, beállítás. Ha egy kört ki lehet hagyni, hagyd ki.
- Kéretlen funkciót, „biztos, ami biztos” opciót ne adj hozzá. Ha mégis javasolnád, kérdezd meg előbb.

## 2. Egységes kezelőfelület
- Már a projekt elején legyen **UI stílusútmutató** (pl. `UI-STILUS.md` vagy egy szakasz a `CLAUDE.md`-ben). Ha nincs, készíts egyet, és kérd jóvá.
- Benne legyen: sarokkerekítés, távolságok, vonalvastagság, színpaletta, betűméretek, áttetszőség, árnyék, gombok kinézete. Kevés, rögzített érték.
- Új elem csak az útmutató értékeit használja, lehetőleg közös rajzoló- vagy stílusfüggvényen át. Ne találj ki új árnyalatot vagy kerekítést.
- Ha eltérést látsz (a saját kódodban vagy a meglévőben), jelezd, és igazítsd az útmutatóhoz.

## 3. Ikon és ábra szöveg helyett
- Minden új, játékosnak szóló szövegnél kérdezd meg: **elmondja ezt egy ikon, szín, animáció vagy ábra?** Ha igen, azt használd.
- Ami szöveg marad, legyen rövid: egy felirat néhány szó, egy üzenet egy rövid mondat. Ne lógjon ki a képből, és ne takarjon el mást.
- A szöveg a naplóban, a beállításokban és a hibaüzenetekben is számít: amit más elolvashat, azt a készítő is olvassa el, és döntse el, kell-e.

## 4. Élményt gyűjtő diagnosztika
- Építs be naplót, amely a **játékos élményéről** gyűjt adatot: mit csinált, meddig, hol akadt el vagy adta fel, mit hagyott ki, mit ismételt. Az FPS- és teljesítményadat csak kiegészítés.
- A napló a játék végén (vagy kérésre) egy JSON-fájlként legyen elküldhető vagy menthető. Személyes adat ne kerüljön bele.
- A tesztelőket arról kérdezd, mi tetszett és mi nem. A számokat a napló adja.
- Ami a fejlesztőt érdekli, azt a napló gyűjtse, ne a tesztelőtől kérdezd.

## 5. Söprés kiadás vagy megosztás előtt
1. Végignézni minden képernyőt (képernyőképen is): kilóg-e, takar-e valami, egységes-e a stílus.
2. Kigyűjteni a játékosnak látszó összes szöveget, és röviden ítélni: marad, rövidül, ikonra cserélhető, törlendő. A listát a felhasználó kapja meg.
3. Holt kód, nem használt beállítás, félkész funkció: jelezni (és kérésre törölni).
4. Csak akkor mondd, hogy kész, ha ez lefutott. A kód minőségét a `kod-audit` skill nézi, ez a skill a játékos szemével néz.
