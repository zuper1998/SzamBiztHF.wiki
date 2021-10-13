# Követelmények

## Funkcionális követelmények

A project célja a félévsorán, egy olyan elosztott rendszer elkészítése, amelyben a felhasználók egy android applikáción keresztül tudnak feltölteni CAFF fájlokat, illetve megnézni, és kommentelni más felhasználóé alatt. A felhasználóknak továbbá lehetősége (és kötelező) van saját fiókot létrehozni, így meg tudja tekinteni korábbi fájljait és kommentjeit is. 

## Use-case

Az különböző felhasználó típusokhoz tartozó elérhető funkciókat az alábbi use-case diagrammok szemléltetik:

### Felhasználó:

A felhasználónak bejelentkezés után lehetősége van CAFF fájlok feltöltésére, azok keresésére, azok letöltésére, és kommentelésére. Ahhoz hogy sikeresen be tudjon jelentkezni szüksége van egy felhasználói fiókra, ezt a regisztrációval tudja elérni.
 
![user_user_case](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/UseCaseUser.drawio.png)

### Admin:

Az admin felhasználónak hasonlóan az egyszerű felhasználókhoz be tud jelentkezni és be is kell jelentkeznie ahhoz hogy elérhessen a neki biztosított funkciókat. Ilyen funkciók mint a CAFF manage-ment hasonlóan, a felhasználóhoz. Továbbá képes a regisztrált felhasználók adatainak módosítására és azoknak a törlésére [SURE?].

![admin_use_case](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/UseCaseAdmin.drawio.png)

## Biztonsági követelmények és célok

A tervezés során a CIA és az AAA biztonsági követelményeket követtük.

### Bizalmasság 

A felhasználók csak saját adataikat tudják megtekinteni (CAFF fájlok megosztottak), illetve az adminisztrátoroknak van adatok megtekintésére lehetőségük. 

### Integritás 

A felhasználók csak saját adataikat és kommentjeiket tudják módosítani, továbbá az adminisztrátornak van még erre lehetősége (akár felhasználói adatokat is). 
 
### Elérhetőség 
 
A felhasználók időtől függetlenül elérhetik a saját maguk, illetve mások által feltöltött CAFF fájlokat és azok kommentjeit. A felhasználók huzamosabb ideig történő inaktivitás után ki lesznek jelentkeztetve. 
 
### Autentikáció 
 
A felhasználóknak a funkciók használata előtt kötelezően be kell jelentkeznie. Csak akkor tudja használatba venni a rendszer funkcióit, ha a megfelelő adatokat adta meg a bejelentkezéshez. Az első használat előtt szükséges egy felhasználói fiók létrehozása. 

### Autorizáció
 
A felhasználók csak azokat a funkciókat érhetik el, amelyet a saját szerepkörük megenged (felhasználó esetében lásd: Use case I). Az adminisztrátori szerepkör minden funkciót elérhetővé tesz. 

### Auditálás 

A felhasználók tevekénységet naplózni kell. 

### Rendszer és környezete

A rendszerünk két fő belső komponensből áll, az egyik az adatbázis, ahol a perzisztensen tárolandó adatok foglalnak helyet (parse-olt CAFF-ok, user adatok, kommentek). A másik a webszerver, ami a felhasználói és admin kéréseket szolgál ki, megvalósítja az üzleti logikát és kezeli az adatbázishoz fordulást. A rendszer környezetében továbbá megtalálhatóak a felhasználók és az adminisztrátorok, akik a megbízhatósági határon kívül helyezkednek el. Természetesen a működéshez a webszervernek fogadnia és válaszolnia kell a felhasználóknak (kétirányú kommunikáció) így fel kell legyen készülve a támadásokra.   

![rendszer kornyezet](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/kornyezetidiagram.drawio.png)

## Threat assessment

A rendszerünk két külső felhasználói android applikációja a működés során kéréseket küld a Webszervernek. Az alábbi ábrán a Webszerver az implementációban a kontroller osztályoknak felel meg. Itt lesznek definiálva az egyes backend végpontok amik a kérések kiszolgálásáért és az üzleti logika megvalósításáért felelősek. Minden hívás feldolgozása előtt a a kérésről eldöntésre kerül a _Autentikációs komponens_ által hogy az adott hívónak van-e jogosultsága az adott funkció eléréséhez. Abban az esetben ha igen a kiszolgálás végbe mehet. Abban az esetben ha a funkció adatbázis olvasási vagy írási műveletet von magával akkor a szerver az adott erőforrás kezelőhöz (repository) fordul. Ilyen kezelők végzik az adatbázisokkal kapcsolatos műveleteket. Az adatok elérése előtt viszont az autentikált felhasználóról el kell dönteni hogy van-e joga az elérendő adatok használatára, ezt a _Hozzáférés védelmi komponens_ dönti el. Ha ezen az ellenőrzésen is sikeresen átesett egy felhasználó, akkor teljesülhet kérése, ennek a végbemenetelét a naplózási komponensnek továbbá regisztrálnia is kell (itt a pontos idő szükséges).         

![DataFlow](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/DataFlow.drawio.png)

## rendszer struktúra

![architectureI](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/komponensDiagUMLKiterjesztes.drawio.png)

![architectureII](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/komponensDiag.drawio.png)

## misUse-case

Egy általunk megvalósítandó rendszerben, amiben nincsenek védelmi procedúrák, az alábbi misUsecase által reprezentált támadási lehetőségek merülnek fel. A támadó egyik lehetősége egy egyszerű bejelentkezés után olyan adatok módosítása, amelyeket nem lenne szabad elérnie, de van joga az adott funkció használatára egy egyszerű felhasználóként is. Így akár kommenteket, CAFF-okat vagy akár felhasználói adatokat is módosíthat (_Hozzáférés védelmi komponens_ fogja megakadályozni). Abban az esetben ha nincsenek szerepkörhöz rendelt elérési jogok, a támadó bejelentkezés után elérhet akár adminoknak publikált végpontokat is így lehetősége lesz az adatmódosításokon kívül új felhasználók/adminok létrehozására vagy akár azok törlésére is. Továbbá akár más felhasználók adatainak olvasásával könnyen ki is adhatja magát másik usernek is (_Autentikációs komponens_ akadályozza ezt majd meg).     

![misUseccase](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/misUsecase.jpg)

## szekvencia diagrammok