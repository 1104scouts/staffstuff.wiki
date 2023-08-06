A megfigyelés (vagy más néven spectatelés) egy staffok számára is használható rendszer arra, hogy egyes játékosokat a tudtuk nélkül is megfigyelhessünk.

## A megfigyelő mód
Alapértelmezetten minden aktív megfigyelő az alábbi - egyedi - megfigyelő módban ellenőrzi a többieket:
* kaland játékmód (nem építhetsz, blokkot csak a megfelelő eszközzel szedhetsz ki, stb...)
* repülés engedélyezve
* vanish (a többiek számára eltűnsz a szerverről)
* nincs sebződés (megfigyelőként nem tudsz meghalni)

## A megfigyelés
### A megfigyelés elindítása
A megfigyelést a `/spectate` paranccsal indíthatod el. A parancs háromféle képpen indíthat utadra:
1. **nincs paraméter:** Ha nem adsz meg extra infót, a program átvált téged megfigyelő módba és már mehetsz is.
1. **egy játékost adtál meg:** Ebben az esetben a program először átrak megfigyelő módba, majd átteleportál a megadott játékosra.
1. **random játékost adsz meg:** Ha a parancs mögé beírod, hogy `random`, a parancs kiválaszt egy random játékost, akire átteleportál miután megfigyelő módba rakott.

### A megfigyelés befejezése
Ha befejeznéd az aktuális megfigyelésedet, csak írd be újra a `/spectate` parancsot mindenféle paraméter nélkül. Ekkor a program felajánlja, hogy vissza teleportál a kiindulási pontra. Ha elfogadod visszavisz, ha nem ott helyben átváltoztat túlélőbe. Innentől kezdve nem fogsz tudni repülni, sebződhetsz és látnak a többiek is.