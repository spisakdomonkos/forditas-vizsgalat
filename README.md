# A programfordítási folyamat vizsgálata

## 1. Mit és hogyan vizsgálok?
A vizsgálat célja a programfordítás működésének megismerése és bemutatása egy konkrét, kis példaprogramon (`osszead`) keresztül. A fókusz a **fordítási folyamaton** van: attól kezdve, hogy a programozó beírja a forráskódot, egészen addig, amíg a gép számára futtatható (kettes számrendszerű / bináris) formává alakul.

A vizsgálat menete:
1. A fordítási folyamat fő lépéseinek és a fordítóprogram szerepének áttekintése.
2. Annak tisztázása, hogyan kapcsolódnak a magas szintű parancsszavak a gép kettes számrendszerű működéséhez.
3. Egy egyszerű összeadó függvény (`osszead.c`) lépésről lépésre való végigkövetése a fordítás során (tokenizálás, nyelvtani és típusellenőrzés, optimalizálás, tárgykód és linkelés).
4. Rövid összevetés bájtkódos megközelítéssel (Python `.pyc` / virtuális gép).

## 2. A fordítási folyamat áttekintő ábrája
```text
[Forráskód: osszead.c]
         │
         ▼
1. Lexikai elemzés       ──► Tokenek (kulcsszavak, azonosítók, operátorok, literálok)
         │
         ▼
2. Szintaktikai elemzés   ──► Nyelvtani szerkezet és szintaxisfa ellenőrzése
         │
         ▼
3. Szemantikai elemzés    ──► Típusellenőrzés, változók és visszatérési érték ellenőrzése
         │
         ▼
4. Köztes kód (IR) & Optimalizálás (pl. konstans hajtogatás: 10 + 5 -> 15)
         │
         ▼
5. Célkód / Tárgykód (.o) + Linkelés
         │
         ▼
[Futtatható program (.exe / bináris)]
