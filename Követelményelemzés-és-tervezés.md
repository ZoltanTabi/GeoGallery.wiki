# GeoGallery Követelményleírás

## Megvalósíthatósági elemzés

* Humán erőforrások: kettő tervező/fejlesztő (~60 óra), tesztelés (~20 óra)
* Hardver erőforrások: fejlesztők személyi számítőgépei
* Szoftver erőforrások: fejlesztői környezet: Visual Studio Code, verziókövető: GitHub
* Üzemeltetés: nincs üzemeltetői feladat
* Karbantartás: esetleges funkcionális hibák javítása
* Megvalósítás időtartama körülbelül 80 óra

## Az alkalmazás célja

A cél egy olyan android alkalmazás készítése, amely segítségével lehetőségünk van képeink böngészésére, mind listában, mind a térképen elhelyezett pozíciójukban.\
* A programban szükség van egy lista nézetre, valamint egy térkép nézetre a képek kényelmes és a pozíció alapú böngészéséhez, kiválasztásához.
* A lista nézetben ikonok segítségével alapértelmezetten meg kell jelennie minden olyan képnek amely a telefon tárhelyéről hozzá lett adva, vagy az alkalmazásól lett fényképezve.
* A térkép nézetben alapértelmezetten meg kell jelennie minden olyan képnek, amely az alapértelmezett lista nézetben szerepel, a kép információiból kinyert helyzet szerinti pozicióban.
* A lista nézetben legyen lehetőség a képek kategória, valamint címke szerinti szűrésére.
* Legyen lehetőség a térképen kiválasztani képekek koppintással, kör valamint téglalap szerinti kijelöléssel. Ezek a lista nézetben egy kitűntetett címkével, szűrt listaként jelenjenek meg ezután a lista nézetben.
* Egy képet legyen lehetőség megnyitni, megnyitás után törölni az alkalmazás tárhelyéről, címkét hozzárendelni vagy eltávolítani.
* A térkép nézetben húzás segítségével legyen lehetőség a zoomolásra, és a térkép méreteitől függően az egymáshoz közel álló képek kerüljenek egy pozíciót jelölő pin alá. Ebben az esetben meg kell jeleníteni az egy pozíció alá eső képek számát a pin-en.

## Felhasználói követelmények

### Rendszerkövetelmények

Az alkalmazáshoz szükség van egy mobiltelefonra, amely rendelkezik:
* Android 10-es operációs rendszerrel,
* Helymeghatározással,
* Működő kamerával,
* Legalább 500 MB szabad memóriával az alkalmazás, valamint a tárolt képek számára

### Felületi terv

A felület három fő oldalra bontható.

#### Galéria
![Galéria](https://drive.google.com/uc?export=view&id=1go6ff4wTJfQO0ntdgHIzjmU0BltZ4vHJ)

#### Térkép
![Térkép](https://drive.google.com/uc?export=view&id=1fZ2smUuOdGEwm6-WVaKuZIMSUMAX8LfY)

#### Kamera
![Térkép](https://drive.google.com/uc?export=view&id=1ylZ6sGsGEXznz_D6jH_6ZIoowSzAodpr)

### Alkalmazás használata

## Fejlesztői követelmények

### Felhasználói esetdiagram
![Felhasználói esetdiagram](https://drive.google.com/uc?export=view&id=1rArj4YHfH8y8IeUmYCffyegdKEC-5xTd)

### Felhasználói történetek
table
### Implementációs terv
##### Hatékonyság
Megfelelő hálózat biztosítása mellett az alkalmazás gyors válaszidővel rendelkezik, nincs nagy rendszerigénye.

##### Megbízhatóság
Az alkalmazás nem áll le váratlanul, megfelelő használat esetén nem történik hiba.

##### Biztonság
Az alkalmazás futtatásához szükség van a kamera, a helymeghatározás és a tárhelyhez való hozzáférés megadásához. A szoftver az ezekből kinyert információkat nem küldi tovább, a telefonban tárolja.

##### Hordozhatóság
Az alkalmazás minden, a rendszerkövetelményeknek megfelelő Android eszközön fut.

##### Felhasználhatóság
A program használata intuitív, nincs szükség hozzá informatikai vagy egyéb szaktudást adó képzettségre.

##### Fejlesztés
React Native környezetben, Typescript nyelven....

##### Karbantartás
A program az esetleges hibák kijavításán kívül nem igényel más karbantartást.

##### Környezet
Nem önállóan fut...


### Kopmonenes diagram
### Osztály diagram

