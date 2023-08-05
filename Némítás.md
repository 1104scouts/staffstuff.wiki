Amikor egy menedzser elnémít egy játékost, az adott játékos nem fog tudni írni a chatre egy megadott időre.

## Az idő megadása
Az idő megadására egy sajátos rendszert fejlesztettnünk ki, ahol mindenféle elválasztás nélkül kell megadni az időt az alábbi mértékegységek segítségével:
* **h** - óra
* **m** - perc 
* **s** - másodperc

Tehát például: 1m42s ⇒ 1 perc 42 másodperc, a 180s ⇒ 3 perc, a 1h30m29s ⇒ másfél óra és fél perc egy másodperc híján, stb...
Fontos szabály, hogy senkit sem némíthatsz el 2 óránál tovább.

## A parancs használata
A parancs használatához staff, néhány részéhez viszont admin jog kell.
Maga a rendszer nagyon egyszerű: a `/tm` vagy `/timeout` , beütése után al parancsot kell választani, melyek az `add` (némítás), a `list` (listázás) és a `remove` (némítás feloldása) - utóbbi kettőhöz admin jog szükséges.

### Játékos némítása
> A parancs egyetlen olyan része, amit staffok is tudnak használni. 

Az alparancs kiválasztása után meg kell adnod a némítandó játékos nevét és a némítás időtartamát. A kiválasztott játékos ezután nem fogja tudni a chatet használn az általad megadott időre.

### Némítások listázása 
Az alparancs kiválasztása után a plugin kilistázza az összes jelenleg nemított játékost és hogy mennyi van még hátra a büntetéséből.
> Figyelem! Ezt az alparancsot már csak adminok használhatják.

### Némítás feloldása
Az alparancs kiválasztása után meg kell adnod azt a némított játékost amit fel akarsz oldani. A plugin ezután törli a megadott játékos némítását és erről tájékoztatja az összes érintett felet.
> Ezt az alparancsot is csak adminok használhatják!