# A programfordítási folyamat vizsgálata

## 1. Mit és hogyan vizsgálok?
A vizsgálat célja a programfordítás működésének megismerése és bemutatása egy konkrét, kis példaprogramon keresztül. A fókusz a **fordítási folyamaton** van: attól kezdve, hogy a programozó beírja a forráskódot, egészen addig, amíg a gép számára futtatható formává alakul.

A vizsgálat menete:
1. A fordítási folyamat fő lépéseinek és a fordítóprogram szerepének áttekintése.
2. Annak tisztázása, hogyan kapcsolódnak a parancsszavak a gép kettes számrendszerű működéséhez.
3. Egy egyszerű összeadó függvény lépésről lépésre való végigkövetése a fordítás során (tokenizálás, nyelvtani és típusellenőrzés, optimalizálás, tárgykód és linkelés).
4. Rövid összevetés bájtkódos megközelítéssel.

- **1. dia – Címoldal:** 
  ↓
- **2. dia – Fordítás vs. interpretálás:** Alapvető különbségek (fókusz: fordítás)
  ↓
- **3. dia – Fordítóprogram 4 fő feladata:** Feldolgozás, ellenőrzés, átalakítás, tárgykód
  ↓
- **4. dia – Ismert fordítóprogramok:** Nyelv vs. fordító (GCC, Clang/LLVM, MSVC, rustc)
  ↓
- **5. dia – Fordítás 6 lépése:** Lexikai, szintaktikai, szemantikai, IR, optimalizálás, célkód
  ↓
- **6. dia – Parancsszavak és kettes számrendszer:** Beépített szabályok, gépi kód
  ↓
- **7. dia – Példaprogram**
  ↓
- **8. dia – Lexikai és szintaktikai elemzés:** Tokenek, zárójelek, pontosvessző
  ↓
- **9. dia – Szemantikai elemzés:** 
  ↓
- **10. dia – Köztes kód és optimalizálás:** 
  ↓
- **11. dia – Futtatható fájl:**
  ↓
- **12. dia – Python kitekintés:** 
  ↓
- **13. dia – Zárás:** 
