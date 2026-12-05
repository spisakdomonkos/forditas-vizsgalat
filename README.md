# A programfordítási folyamat vizsgálata

## 1. Miről a vizsgálat célja?

A vizsgálat célja a programfordítás működésének megismerése és bemutatása egy konkrét, kis példaprogramon keresztül. A fókusz a **fordítási folyamaton** van: attól kezdve, hogy a programozó beírja a forráskódot, egészen addig, amíg a gép számára futtatható formává alakul.

A vizsgálat menete:
1. A fordítóprogram fő szerepének és a fordítási fázisok (lexikai, szintaktikai, szemantikai elemzés, köztes kód, optimalizálás, célkód) tisztázása, valamint annak bemutatása, hogyan jut el a forráskód a kettes számrendszerű gépi utasításokig.
2. Egy kétfájlos C példaprogram (`osszead.c` és `main.c`) végigkövetése a build lépésein (`-E` előfeldolgozás `.i`, `-S` fordítás `.s`, `-c` assemblálás `.o`), majd linkelése (`ld`) futtatható binárissá (`nm` szimbólumok vizsgálatával).
3. Az optimalizálás hatásának összehasonlítása `-O0` és `-O2` kapcsolókkal, külön kitérve a konstans-összevonásra (*constant folding*, pl. `10 + 5` -> `15`).
4. A Python (`osszead.py`) végrehajtási modelljének vizsgálata: bájtkód megjelenítése (`python -m dis`), a veremalapú PVM működésének áttekintése és a `__pycache__` (`.pyc`) gyorsítótár szerepének bemutatása.

---

## 2. Diasor vázlat és miről fogok beszélni

## 2. Diasor vázlat és miről fogok beszélni

- **1. dia – Címoldal**
- **2. dia – Alapvető különbség: Fordítás és bájtkód-végrehajtás**
  - *Miről beszélek:* Natív fordítás (C: előzetes fordítás, fordítási idejű hibaszűrés, közvetlen hardveres futás) vs. bájtkód + PVM (Python: bájtkód, futásidejű virtuális gép, `__pycache__` gyorsítótár).
- **3. dia – Kísérleti környezet: A vizsgált példaprogramok**
  - *Miről beszélek:* Az `osszead.c` (`a = 10`, `b = 5`, `a + b`), a `main.c` (`#include <stdio.h>`, `osszead()`, `printf`) és az `osszead.py` kódjának bemutatása.
- **4. dia – C build folyamat: A C fordítás négy szakasza**
  - *Miről beszélek:* `.c -> .i` előfeldolgozás (`gcc -E`), `.i -> .s` fordítás assemblyre (`gcc -S`), `.s -> .o` assemblálás tárgyfájlba (`gcc -c`), `.o -> .exe` linkelés.
- **5. dia – C fordító (frontend): Elemzési lépések az `osszead.c` példáján**
  - *Miről beszélek:* A tokenizált példa (`int a = 10;` -> `[KEYWORD: int]`, `[ID: a]`, `[OP: =]`, `[LITERAL: 10]`, `[SEMI: ;]`), valamint a lexikai, szintaktikai és szemantikai elemzés szerepe.
- **6. dia – Optimalizálás: Konstans-összevonás (`-O0` vs. `-O2`)**
  - *Miről beszélek:* Az assembly kódok összevetése `-O0` és `-O2` mellett, külön kiemelve a konstans-összevonást (`10 + 5 -> 15` fordítási időben).
- **7. dia – C build – Linkelés: Tárgyfájlok összekötése (`ld`)**
  - *Miről beszélek:* Szimbólumfeloldás (`main.o` és `osszead.o` összekapcsolása), `printf` bekötése a `libc`-ből, relokáció, a fordítási/linkelési parancsok (`gcc -c ...`, `gcc main.o osszead.o -o program.exe`) és a futtatás (`./program.exe` -> `15`).
- **8. dia – Python végrehajtási modell: Út a forráskódtól a PVM-ig**
  - *Miről beszélek:* A négy fő állomás: `01 | AST` (elemzés), `02 | Bytecode` (bájtkód), `03 | .pyc` (`__pycache__` gyorsítótár), `04 | PVM` (veremalapú végrehajtás).
- **9. dia – Python bájtkód: Az `osszead.py` bájtkódja (`python -m dis`)**
  - *Miről beszélek:* A bájtkód-utasítások (`LOAD_CONST`, `STORE_FAST`, `BINARY_OP`, `RETURN_VALUE`) és a PVM veremműveleteinek működése.
- **10. dia – Kód gyorsítótárazása: `__pycache__` és a `.pyc` fájlok szerepe**
  - *Miről beszélek:* Hogyan jön létre importáláskor az `osszead.cpython-312.pyc`, mit tárol (verzió/magic number, időbélyeg, szerializált bájtkód), és mikor frissül.
- **11. dia – Összegzés: C és Python végrehajtási modell összevetése**
  - *Miről beszélek:* A táblázat pontjai mentén a kimeneti forma (`.exe` vs. `.pyc`), a modulkezelés (`ld` vs. futásidejű import) és az optimalizálás (`-O2` konstans-összevonás vs. futásidejű végrehajtás) összevetése.
- **12. dia – Források és zárás**

---

## 3. Források

* **Constant folding (konstans-összevonás):** [Constant folding – Wikipedia](https://en.wikipedia.org/wiki/Constant_folding) — keresés: `Constant folding Wikipedia`
* **GCC kapcsolók:** [Optimize Options – GCC](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html) — keresés: `Optimize Options Using the GNU Compiler Collection GCC`
* **Python `.pyc` cache:** [PEP 3147 – PYC Repository Directories](https://peps.python.org/pep-3147/) — keresés: `PEP 3147 PYC Repository Directories`
* **Magyar egyetemi jegyzet:** [Funkcionális programnyelvek implementációja – ELTE IK](https://www.inf.elte.hu/dstore/document/224766/Funkcionalis_programnyelvek_implementacioja.pdf) — keresés: `Funkcionális programnyelvek implementációja ELTE Informatikai Kar`
