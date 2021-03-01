# GeoGallery Követelményleírás

## Megvalósíthatósági elemzés

* Humán erőforrások: kettő tervező/fejlesztő (~60 óra), tesztelés (~20 óra)
* Hardver erőforrások: fejlesztők személyi számítőgépei
* Szoftver erőforrások: fejlesztői környezet: Visual Studio Code, verziókövető: GitHub
* Üzemeltetés: nincs üzemeltetői feladat
* Karbantartás: esetleges funkcionális hibák javítása
* Megvalósítás időtartama körülbelül 80 óra

## Az alkalmazás célja

A cél egy olyan android alkalmazás készítése, amely segítségével lehetőségünk van képeink böngészésére, mind listában, mind a térképen elhelyezett pozíciójukban.
* A programban szükség van egy lista nézetre, valamint egy térkép nézetre a képek kényelmes és a pozíció alapú böngészéséhez, kiválasztásához.
* A lista nézetben ikonok segítségével alapértelmezetten meg kell jelennie minden olyan képnek amely a telefon tárhelyéről hozzá lett adva, vagy az alkalmazásól lett fényképezve.
* A térkép nézetben alapértelmezetten meg kell jelennie minden olyan képnek, amely az alapértelmezett lista nézetben szerepel, a kép információiból kinyert helyzet szerinti pozicióban.
* A lista nézetben legyen lehetőség a képek kategória, dátum, valamint címke szerinti szűrésére.
* Legyen lehetőség a térképen kiválasztani képeket koppintással, kör valamint téglalap szerinti kijelöléssel. Ezek a lista nézetben egy kitűntetett címkével, szűrt listaként jelenjenek meg ezután a lista nézetben.
* Egy képet legyen lehetőség megnyitni, megnyitás után törölni az alkalmazás tárhelyéről, címkét hozzárendelni vagy eltávolítani.
* A térkép nézetben húzás segítségével legyen lehetőség a zoomolásra és a mozgatásra, és a térkép méreteitől függően az egymáshoz közel álló képek kerüljenek egy pozíciót jelölő pin alá. Ebben az esetben meg kell jeleníteni az egy pozíció alá eső képek számát a pin-en.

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
<a href="https://drive.google.com/uc?export=view&id=1go6ff4wTJfQO0ntdgHIzjmU0BltZ4vHJ">
<img src="https://drive.google.com/uc?export=view&id=1go6ff4wTJfQO0ntdgHIzjmU0BltZ4vHJ" style="width: 650px; max-width: 100%; height: auto"/>
</a>

A galériában van lehetőségünk a képek között böngészni, ezekre különböző szűrési feltételeket alklmazni. A képeket megnyithatjuk, ahol törölhetjük az alkalmazásból, szerkeszthetjük a címkéit, valamint megtekinthetjük az információkat a képről. Ezenkívül lehetőségünk van új címke létrehozására is.

#### Térkép
<a href="https://drive.google.com/uc?export=view&id=1fZ2smUuOdGEwm6-WVaKuZIMSUMAX8LfY">
<img src="https://drive.google.com/uc?export=view&id=1fZ2smUuOdGEwm6-WVaKuZIMSUMAX8LfY" style="width: 650px; max-width: 100%; height: auto"/>
</a>

A térképen láthatjuk a képeket pozíciójuk szerint.

#### Kamera
<a href="https://drive.google.com/uc?export=view&id=1ylZ6sGsGEXznz_D6jH_6ZIoowSzAodpr">
<img src="https://drive.google.com/uc?export=view&id=1ylZ6sGsGEXznz_D6jH_6ZIoowSzAodpr" style="width: 650px; max-width: 100%; height: auto"/>
</a>

A kamera oldalon lehetőségünk van új fénykép készítésére.

### Alkalmazás használata

Az alkalmazás elindításakor alapértelmezetten a lista nézet fog megjelenni.\
A listanézetben minden olyan kép megtalálható, amelyek hozzá lettek adva az alkalmazáshoz. Alapértelmezetten nem szerepel semmilyen kép a listában, a hozzáadáshoz engedélyeznünk kell a galériához való hozzáférést.\
Képeket hozzáadni a bal alsó sarokban található "+" gombra koppintással lehet. Ekkor megjelenik a telefon galériája, és ki tudjuk választani a tetszőleges képeket. A kiválasztás megerősítése után a képek megjelennek a listában.\
A képernyő felső sávjában található a kereső mező. Erre koppintva tudunk különböző szűréseket megadni. Lehetőség van kategóriák, címkék vagy dátum szerint szűrni. A címkék kiválasztása mellett újak létrehozására is lehetőség van.\
A térkép nézetre az alsó menüsor középső gombjára kattintva léphetünk át. Ekkor megjelenik a térkép, és rajta minden kép ami a lista nézeten szerepelt a listában. Ha történt szűrés, akkor a térképen a szűrési feltételeknek megfelelő képek jelennek meg. \
A képek pozícióját az információkból kinyert helyadatok segítségével helyeződnek el a térképen. A térkép pozíciói kaszterezve vannak attól függetlenül, hogy mennyire van a térkép kicsinyítve/nagyítva. Ha egyes képek nagyon közel vannak egymáshoz, akkor a darabszámuknak megfelelő jelzéssel jelennek meg a térképen. Ha egy képhez nincsen közel másik, akkor pontos helyzetének megfelelően jelenik meg, egy megfelelő thumbnail-lel.\
A térképnézetben is lehetőség van listaszűrést létrehozni úgy, hogy pozíció szerint választjuk ki a képeket. Ezt lehet egyszerűen koppintással egy olyan helyzetjelölőre, amely nem egy darab képre hivatkozik. A bal felső sarokban lévő kijelölés gombra kattintva kiválaszthatunk továbbá két különböző (kör és téglalap) kijelölés módszert. Ebben az esetben a kijelölt területen belül elhelyezkedő képeket választjuk ki. A kiválasztott képek ezután minden esetben megjelennek a listanézetben egy "térképen kiválasztott" címkével ellátva.\
Bármely nézetből elérhető a jobb alsó sarokban található kamera gomb, amellye új képet készíthetünk az alkalmazásban. Ennek használatához szükség van a kamera valamint a helyzetmeghatározáshoz szükséges engedély megadására. A gombra koppintás után a telefon alapértelmezett kamera alkalmazásával készíthetünk képet, amit ezután hozzáadódik az alkalmazáshoz rendelt képekhez.

## Fejlesztői követelmények

### Felhasználói esetdiagram
<a href="https://drive.google.com/uc?export=view&id=1rArj4YHfH8y8IeUmYCffyegdKEC-5xTd">
<img src="https://drive.google.com/uc?export=view&id=1rArj4YHfH8y8IeUmYCffyegdKEC-5xTd" style="width: 650px; max-width: 100%; height: auto"/>
</a>

### Felhasználói történetek

<table>
    <thead>
        <tr>
            <th colspan="2">AS A</th>
            <th>Felhasználó</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th colspan="2">I WANT TO</th>
            <th>Elindítani az alkalmazást</th>
        </tr>
        <tr>
            <th rowspan="3"></th>
            <th>GIVEN</th>
            <td>Az alkalmazás telepítve van.</td>
        </tr>
        <tr>
            <th>WHEN</th>
            <td>Rákoppint az alkalmazásra.</td>
        </tr>
        <tr>
            <th>THEN</th>
            <td>Az alkalmazás elindul.</td>
        </tr>
        <tr>
            <th colspan="2">I WANT TO</th>
            <th>Hozzáadni egy képet a telefon galériájából</th>
        </tr>
        <tr>
            <th rowspan="3">1</th>
            <th>GIVEN</th>
            <td>Listanézetben van, és meg van adva a hozzáférés a telefon fájljaihoz.</td>
        </tr>
        <tr>
            <th>WHEN</th>
            <td>Hozzáadás gombra koppint.</td>
        </tr>
        <tr>
            <th>THEN</th>
            <td>Felugrik az telefon galériája.</td>
        </tr>
        <tr>
            <th rowspan="3">2</th>
            <th>GIVEN</th>
            <td>A telefon galériájában van.</td>
        </tr>
        <tr>
            <th>WHEN</th>
            <td>Kiválasztja a tetszőleges képeket, majd a hozzáadás gombra koppint.</td>
        </tr>
        <tr>
            <th>THEN</th>
            <td>A kiválasztott képek hozzáadódnak a listához.</td>
        </tr>
        <tr>
            <th colspan="2">I WANT TO</th>
            <th>Készíteni egy új képet</th>
        </tr>
        <tr>
            <th rowspan="3">1</th>
            <th>GIVEN</th>
            <td>Listanézetben van, és meg van adva a hozzáférés a telefon kamerájához és helymeghatározáshoz.</td>
        </tr>
        <tr>
            <th>WHEN</th>
            <td>Kamera gombra koppint.</td>
        </tr>
        <tr>
            <th>THEN</th>
            <td>Felugrik az telefon kamerája.</td>
        </tr>
        <tr>
            <th rowspan="3">2</th>
            <th>GIVEN</th>
            <td>A telefon kamera alkalmazásában van.</td>
        </tr>
        <tr>
            <th>WHEN</th>
            <td>Elkészíti a képet.</td>
        </tr>
        <tr>
            <th>THEN</th>
            <td>Az elkészített kép hozzáadódik a listához.</td>
        </tr>
        <tr>
            <th colspan="2">I WANT TO</th>
            <th>Szűrni a listázott képeket kategória/címke/dátum/helyszín szerint.</th>
        </tr>
        <tr>
            <th rowspan="3">1</th>
            <th>GIVEN</th>
            <td>Listanézetben van.</td>
        </tr>
        <tr>
            <th>WHEN</th>
            <td>Rákoppint a keresés mezőre.</td>
        </tr>
        <tr>
            <th>THEN</th>
            <td>Megjelennek a lehetséges szűrési feltételek.</td>
        </tr>
        <tr>
            <th rowspan="3">2</th>
            <th>GIVEN</th>
            <td>Listanézetben van, megjelentek a lehetséges szűrési feltételek.</td>
        </tr>
        <tr>
            <th>WHEN</th>
            <td>Rákoppint a tetszőleges szűrési feltételekre.</td>
        </tr>
        <tr>
            <th>THEN</th>
            <td>A listában csak a szűrési feltételeknek megfelelő képek jelennek meg.</td>
        </tr>
        <tr>
            <th colspan="2">I WANT TO</th>
            <th>Címkét hozzáadni.</th>
        </tr>
        <tr>
            <th rowspan="3">1</th>
            <th>GIVEN</th>
            <td>Listanézetben van.</td>
        </tr>
        <tr>
            <th>WHEN</th>
            <td>Rákoppint a keresés mezőre.</td>
        </tr>
        <tr>
            <th>THEN</th>
            <td>Megjelennek a lehetséges szűrési feltételek.</td>
        </tr>
        <tr>
            <th rowspan="3">2</th>
            <th>GIVEN</th>
            <td>Listanézetben van, megjelentek a lehetséges szűrési feltételek.</td>
        </tr>
        <tr>
            <th>WHEN</th>
            <td>Rákoppint a címke hozzáadása gombra.</td>
        </tr>
        <tr>
            <th>THEN</th>
            <td>A név megadása után a címke megjelenik a szűrési feltételek között.</td>
        </tr>
        <tr>
            <th colspan="2">I WANT TO</th>
            <th>Listanézetre váltani.</th>
        </tr>
        <tr>
            <th rowspan="3"></th>
            <th>GIVEN</th>
            <td>Térképnézetben van.</td>
        </tr>
        <tr>
            <th>WHEN</th>
            <td>Rákoppint a listanézet gombra.</td>
        </tr>
        <tr>
            <th>THEN</th>
            <td>Megjelenik a listanézet.</td>
        </tr>
         <tr>
            <th rowspan="3"></th>
            <th>GIVEN</th>
            <td>Térképnézetben van.</td>
        </tr>
        <tr>
            <th>WHEN</th>
            <td>Rákoppint a térképen szereplő olyan pozícióra, amely több képet tartalmaz.</td>
        </tr>
        <tr>
            <th>THEN</th>
            <td>Megjelenik a listanézet a pozíción található képek listájával.</td>
        </tr>
         <tr>
            <th rowspan="3"></th>
            <th>GIVEN</th>
            <td>Térképnézetben van.</td>
        </tr>
        <tr>
            <th>WHEN</th>
            <td>Rákoppint a kijelölés gombra, és kiválasztja a kijelölés módját.</td>
        </tr>
        <tr>
            <th>THEN</th>
            <td>A kijelölés után megjelenik a listanézet a kijelölt képek listájával.</td>
        </tr>
        <tr>
            <th colspan="2">I WANT TO</th>
            <th>Térképnézetre váltani.</th>
        </tr>
        <tr>
            <th rowspan="3"></th>
            <th>GIVEN</th>
            <td>Listanézetben van.</td>
        </tr>
        <tr>
            <th>WHEN</th>
            <td>Rákoppint a térképnézet gombra.</td>
        </tr>
        <tr>
            <th>THEN</th>
            <td>Megjelenik a térképnézet.</td>
        </tr>
        <tr>
            <th colspan="2">I WANT TO</th>
            <th>Térképen navigálni.</th>
        </tr>
        <tr>
            <th rowspan="3">1</th>
            <th>GIVEN</th>
            <td>Térképnézetben van.</td>
        </tr>
        <tr>
            <th>WHEN</th>
            <td>Zoomolás gesztúrát alkalmaz.</td>
        </tr>
        <tr>
            <th>THEN</th>
            <td>A térkép a gesztúrának megfelelően nagyít/kicsinyít.</td>
        </tr>
        <tr>
            <th rowspan="3">2</th>
            <th>GIVEN</th>
            <td>Térképnézetben van.</td>
        </tr>
        <tr>
            <th>WHEN</th>
            <td>Mozgatás gesztúrát alkalmaz.</td>
        </tr>
        <tr>
            <th>THEN</th>
            <td>A térkép a húzás irányának megfelelően elmozdul.</td>
        </tr>
        <tr>
            <th colspan="2">I WANT TO</th>
            <th>Képet megnyitni.</th>
        </tr>
        <tr>
            <th rowspan="3">1</th>
            <th>GIVEN</th>
            <td>Listanézetben van.</td>
        </tr>
        <tr>
            <th>WHEN</th>
            <td>Rákoppint egy tetszőleges képre.</td>
        </tr>
        <tr>
            <th>THEN</th>
            <td>A kép megjelenik a képernyőn.</td>
        </tr>
        <tr>
            <th rowspan="3">2</th>
            <th>GIVEN</th>
            <td>Térképnézetben van.</td>
        </tr>
        <tr>
            <th>WHEN</th>
            <td>Rákoppint egy olyan pozícióra, amely csak egy képre hivatkozik.</td>
        </tr>
        <tr>
            <th>THEN</th>
            <td>A kép megjelenik a képernyőn.</td>
        </tr>
</table>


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
Fejlesztés során a következő eszközöket, libeket, apikat használjuk:
* React Native keretrendszer (verzió: 0.63)
* Typescript programozási nyelv (verzió: 3.8.4)
* [react-native - AsyncStorage](https://reactnative.dev/docs/asyncstorage)
* [react-native - ImageStore](https://reactnative.dev/docs/imagestore)
* [react-native-maps](https://github.com/react-native-maps/react-native-maps)
* [Google maps api](https://developers.google.com/maps/documentation/javascript)


##### Karbantartás
A program az esetleges hibák kijavításán kívül nem igényel más karbantartást.


### Komponens diagram
<a href="https://drive.google.com/uc?export=view&id=1iw8HCudw5NkKj0y9D3-OGyFd0HHHKyiy">
<img src="https://drive.google.com/uc?export=view&id=1iw8HCudw5NkKj0y9D3-OGyFd0HHHKyiy" style="width: 650px; max-width: 100%; height: auto"/>
</a>

Az alkalmazásunk egy fő komponensből fog állni, amely felhasznál különböző komponenseket.\
A galéria és a kamera a használt fizikai eszköz által szolgáltatott komponensek, melyek lehetőséget nyújtanak kép feltöltésére, valamint új kép készítésére.\
Az AsyncStorage és az ImageStorage a react native keretrendszer által szolgáltaott komponensek, melyek lehetőséget nyújtanak adatok Json formátumban való tárolására, valamint képek tárolására.\
A react-native-maps egy olyan komponens, ami a Google map api felhasználásával szolgáltat az alkalmazás számára egy interface-t, mellyel lehetőség van térkép megjelenítésére, valamint azon képeink, illetve pin-ek elhelyezésére.

### Osztály diagram
<a href="https://drive.google.com/uc?export=view&id=1k6salri8XacWpVmE6rth_mF72HSLJc6j">
<img src="https://drive.google.com/uc?export=view&id=1k6salri8XacWpVmE6rth_mF72HSLJc6j" style="width: 650px; max-width: 100%; height: auto"/>
</a>

<a href="https://drive.google.com/uc?export=view&id=11SYss9fnh1Ovcx0Douxw8XS0fOK_HmCX">
<img src="https://drive.google.com/uc?export=view&id=11SYss9fnh1Ovcx0Douxw8XS0fOK_HmCX" style="width: 650px; max-width: 100%; height: auto"/>
</a>

Az App osztály, az applikáció főosztálya, ahol megvalósításra kerül a navigációra alkalmas alsó sáv.\
A Gallery osztályban kerülnek listázásra a képek.\
A Map osztályban jelenik meg a térkép a rajta szereplő képekkel.\
A Camera osztályban van lehetőség kép készítésére.\
Az EditLabel osztállyal szerkeszthetünk vagy létre hozhatunk új címkét.\
A PhotoView osztályban tekinthetjük meg nagyban a képet. Törölhetjük, címkéit módosíthatjuk, valamint az információit tekinthetjük meg.\
A Storage osztálnyak nincsen vizuális megjelenítése. Itt kerülnek tárolásra a képek, valamint címkék.