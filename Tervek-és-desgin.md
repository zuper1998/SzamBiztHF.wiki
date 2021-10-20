# Követelmények

## Funkcionális követelmények

A project célja a félév során, egy olyan elosztott rendszer elkészítése, amelyben a felhasználók egy android applikáción keresztül tudnak feltölteni, illetve megnézni CAFF fájlokat, és kommentelni más felhasználó által feltöltött fájlok alatt. A felhasználóknak továbbá lehetősége van (és kötelező) saját fiókot létrehoznia, így meg tudja tekinteni korábbi fájljait és kommentjeit is.

## Use-case

Jelenleg kétféle szerepkörű felhasználó létezik: alapjogokkal rendelkező felhasználó és adminisztrátor. Az különböző felhasználó típusokhoz tartozó elérhető funkciókat az alábbi use-case diagrammok szemléltetik:

### Felhasználó:

A felhasználónak bejelentkezés után lehetősége van CAFF fájlok feltöltésére, azok keresésére, letöltésére, és kommentelésére. Ahhoz, hogy sikeresen be tudjon jelentkezni szüksége van egy felhasználói fiókra; ezt a regisztrációval tudja elérni. Továbbá bejelentkezés után lehetősége van saját adatainak módosítására is.
 
![user_user_case](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/UseCaseUser.drawio.png)

### Admin:

Az admin felhasználó bejelentkezés után rendelkezik minden olyan jogkörrel, mint a felhasználó. Ezeken felül képes a regisztrált felhasználók adatainak módosítására és azoknak a törlésére, beleértve a mások által feltöltött CAFF fájlokat és kommenteket is melyeket tud módosítani is.

![admin_use_case](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/UseCaseAdmin.drawio.png)

## Biztonsági követelmények és célok

A tervezés során a CIA és az AAA biztonsági követelményeket követtük.

### Bizalmasság 

A felhasználók csak saját adataikat tudják megtekinteni (CAFF fájlok megosztottak), illetve az adminisztrátoroknak van más felhasználók adatainak megtekintésére lehetőségük. 

### Integritás 

A felhasználók csak saját adataikat és kommentjeiket tudják módosítani, kivétel az adminisztrátorok, akik más felhasználók adatait és kommentjeit is tudják módosítani.
 
### Elérhetőség 
 
A felhasználók időponttól és időkorláttól (kivétel hosszabb inaktivitás) függetlenül elérhetik a saját maguk, illetve mások által feltöltött CAFF fájlokat és azok kommentjeit. A felhasználók huzamosabb ideig történő inaktivitás után ki lesznek jelentkeztetve. 
 
### Autentikáció 
 
A felhasználóknak a funkciók használata előtt kötelezően be kell jelentkeznie. Csak akkor tudja használatba venni a rendszer funkcióit, ha a megfelelő adatokat adta meg a bejelentkezéshez. Az első használat előtt szükséges egy felhasználói fiók létrehozása. 

### Autorizáció
 
A felhasználók csak azokat a funkciókat érhetik el, amelyet a saját szerepkörük megenged (felhasználó esetében lásd: Use case I). Az adminisztrátori szerepkör minden funkciót elérhetővé tesz. 

### Auditálás 

A felhasználók tevekénységét naplózza a rendszer. A naplóhoz az adminisztrátorok hozzáférnek a megfelelő felületen keresztül. 

### Rendszer és környezete

A rendszerünk két fő belső komponensből áll, az egyik az adatbázis, ahol a perzisztensen tárolandó adatok foglalnak helyet (parse-olt CAFF-ok, user adatok, kommentek). A másik a webszerver, ami a felhasználói és admin kéréseket szolgál ki, megvalósítja az üzleti logikát, és kezeli az adatbázishoz fordulást. A rendszer környezetében továbbá megtalálhatóak a felhasználók és az adminisztrátorok, akik a megbízhatósági határon kívül helyezkednek el. Természetesen a működéshez a webszervernek fogadnia és válaszolnia kell a felhasználóknak (kétirányú kommunikáció) így fel kell legyen készülve a támadásokra.   

![rendszer kornyezet](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/kornyezetidiagram.drawio.png)

## Threat assessment

A rendszerünk két külső felhasználói android applikációja a működés során kéréseket küld a Webszervernek. Az alábbi ábrán a Webszerver az implementációban a kontroller osztályoknak felel meg. Itt lesznek definiálva az egyes backend végpontok, amik a kérések kiszolgálásáért és az üzleti logika megvalósításáért felelősek. Minden hívás feldolgozása előtt, a kérésről eldöntésre kerül a _Autentikációs komponens_ által, hogy az adott hívónak van-e jogosultsága az adott funkció eléréséhez. Abban az esetben, ha igen a kiszolgálás végbe mehet. Abban az esetben ha a funkció adatbázis olvasási vagy írási műveletet von magával akkor a szerver az adott erőforrás kezelőhöz (repository) fordul. Ilyen kezelők végzik az adatbázisokkal kapcsolatos műveleteket. Az adatok elérése előtt, viszont az autentikált felhasználóról el kell dönteni hogy van-e joga az elérendő adatok használatára, ezt a _Hozzáférés védelmi komponens_ dönti el. Ha ezen az ellenőrzésen is sikeresen átesett egy felhasználó, akkor teljesülhet kérése, ennek a végbemenetelét a naplózási komponensnek továbbá regisztrálnia is kell (itt a pontos idő szükséges).         

![DataFlow](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/DataFlow.drawio.png)

## rendszer struktúra

A CAFF menedzser rendszer baloldalon látható interface-eket biztosítja a felhasználók számára. A regisztrációs és bejelentkezési endpointok a felhasználói adatkezelési komponenssel állnak kapcsolatban, amely az adatbázissal kommunikál majd. Az adatbázissal történő kommunikáció során fontos, hogy a user adatokat megfelelő biztonsággal és konzisztenciával kezeljük, hiszen itt lesznek eltárolva a jelszavak és szerepek is. A CAFF kezelés esetében az egyes endpointok a CAFF kezelőbe futnak majd be, ami természetesen kapcsolatban áll a CAFF adatbázissal, és a logolási komponenssel is. Hasonlóan a kommentek estében. Az eléréshez továbbá szükség van az elérhetőség vizsgálatára így a kezelő komponensek kapcsolatban állnak a felhasználói kezelővel az adat integritás biztosítása érdekében.   

![architectureI](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/komponensDiagUMLKiterjesztes.drawio.png)

## misUse-case

Egy általunk megvalósítandó rendszerben, amiben nincsenek védelmi procedúrák, az alábbi misUsecase által reprezentált támadási lehetőségek merülnek fel. A támadó egyik lehetősége, egy egyszerű bejelentkezés után olyan adatok módosítása, amelyeket nem lenne szabad elérnie, de van joga az adott funkció használatára egy egyszerű felhasználóként is. Így akár kommenteket, CAFF-okat, vagy akár felhasználói adatokat is módosíthat (_Hozzáférés védelmi komponens_ fogja megakadályozni). Abban az esetben, ha nincsenek szerepkörhöz rendelt elérési jogok, a támadó bejelentkezés után elérhet akár adminoknak publikált végpontokat is, így lehetősége lesz az adatmódosításokon kívül új felhasználók/adminok létrehozására, vagy akár azok törlésére is. Továbbá akár más felhasználók adatainak olvasásával könnyen ki is adhatja magát másik usernek is (_Autentikációs komponens_ akadályozza ezt majd meg).     

![misUseccase](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/misUsecase.jpg)

## szekvencia diagrammok

Az olvashatóság és repetitív diagrammok elkerülése érdekében egyes funkciókat külön diagrammon készítettük el, illetve tömörítve jelenítettünk meg a diagrammokon.  

A logolás minden esetben egy szükséges folyamat, így külön ki lett szervezve egy kisebb diagrammba. A logger meghívás után az időt biztosító komponenshez fordul, majd az idő birtokában végzi el a szükséges logolási folyamatait, majd visszatér.
   
![logger](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/Sequence%20Diagrams/logger_log.drawio.png)

A másik ilyen gyakran előforduló diagram a user adatokhoz való fordulás. Hívás esetén a user repository lekérést intéz az adatbázis felé, a paraméterben megkapott user adatokkal, majd visszaadja az adatbázis válaszát.

![GetUser](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/Sequence%20Diagrams/user_auth.drawio.png)

A felhasználás első lépése a regisztráció, ekkor a userek megadják az adataikat majd a megfelelő endpoint-ot hívva azokat átadva a webserver controller-e átadja a kapott értékeket a repositorynak hogy az elvégezze a mentési lépéseket. Sikeresség esetén a logger elkészíti ennek megfelelően a szükséges logokat is.

![SignUp](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/Sequence%20Diagrams/user_call_register.png)

Hasonlóan a regisztrációhoz a felhasználóknak, meg kell adni a bejelentkezéshez szükséges adataikat, a megfelelő endpointhoz. Ekkor a webszerver controller meghívja az adatbázist kezelő repository-t, hogy keresse meg a usert a megadott adatok alapján, abban az esetben ha megfelelő adatokat adott meg a user, akkor az autentikációs komponens generálni fog a felhasználónak egy tokent amit majd vissza is ad a webszerver, hogy azonosítsa később is saját magát.  

![Login](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/Sequence%20Diagrams/user_call_login.png)

Adminként felhasználó törlés, illetve adatok módosítása a következő képpen alakul. A hívás után a szerver először ellenőrzi a megadott token alapján az autentikációs komponenssel, hogy van e joga a hívónak az adott függvény híváshoz, ha van akkor ezt logoljuk és folytatódik a hívás futtatása. Admin esetén lehet törölni és módosítani is szabadon. Ezzel ellentétben a sima usernek először át kell esnie egy ellenőrzésen a _hozzáférési komponens_ álltal hogy csak a saját adatait tudja módosítani. Abban az esetben ha a usernek ehhez nincs jogosutsága egyszerűen visszatér a függvény bármilyen esemény végrehajtása nélkül, majd logolásra kerül az adott esemény.   

![UpdateUser](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/Sequence%20Diagrams/user_call_editOrRemoveUser.drawio.png)

A CAFF fájlok kezelésének folyamata mind módosítás (admin), hozzáadás, letöltés vagy törlés (admin) esetén. A felhasználók az eddigieknek megfelelően autentikálják magukat, és sikeres autentikáció után férnek hozzá a funkciókhoz. A funkció maga a CAFF repositoryhoz fordul az elvégezendő feladatokkal (ha hozzáfér, szükség esetén hozzárendeli az adott időt is.). Siker esetén az elvégzett folyamatok logolásra kerülnek.

![CAFFManagement](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/Sequence%20Diagrams/user_call_uploadAndDownloadv4.drawio.png)

Kommentelésnél - autentikáció után - ha létezik az adott CAFF, akkor a repository a kezelőn keresztül hozzáadja az adott kommentet az aktuális időponttal az adatbázishoz, majd logolás után visszatér. 
 
![Comment](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/Sequence%20Diagrams/user_call_commentv2.drawio.png)

![AdmingetLog](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/admin_call_getLog.drawio.png)

![AdminAddNewUser](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/Sequence%20Diagrams/user_call_addUser.drawio.png)

# Tesztelési terv

## Funkcionális tesztek

| Teszteset | Teszteset leírása | Elvárt kimenet |
| ------------- | ------------- | ------------- |
| Regisztráció létező adatokkal | Korábban regisztrált felhasználó megpróbál újra regisztrálni a korábbi adataival. | Failure |
| Regisztrálatlan felhasználó  | Regisztrálatlan felhasználó megpróbál bejelentkezni. | Failure |
| Regisztráció | Regisztrálatlan felhasználó megpróbál regisztrálni megfelelő formátumú adatokkal. | Success |
| Nem megfelelő regisztráció | Regisztrálatlan felhasználó megpróbál regisztrálni nem megfelelő formátumú adatokkal (pl. jelszó erősségigényeknek nem tesz eleget). | Success |
| Bejelentkezés jó adatokkal | Regisztrált felhasználó a saját felhasználónevével és jelszavával próbál bejelentkezni. | Success |
| Bejelentkezés rossz adatokkal | Regisztrált felhasználó rossz megadott adatokkal (pl. jelszó) próbál bejelentkezni. | Failure |
| Adatmódosítás | Bejelentkezett felhasználó megpróbálja módosítani a saját adatait. | Success |
| CAFF feltöltés | Bejelentkezett felhasználó megpróbálja feltölteni egy új CAFF fájlt. | Success |
| CAFF keresés | Bejelentkezett felhasználó megpróbál keresni a CAFF fájlok között. | Success |
| CAFF letöltés | Bejelentkezett felhasználó megpróbál letölteni egy CAFF fájlt. | Success |
| CAFF kommentelés | Bejelentkezett felhasználó megpróbál kommentelni egy CAFF fájlhoz. | Success |
| CAFF saját komment módosítás | Bejelentkezett felhasználó megpróbálja módosítani a saját kommentjét egy CAFF fájlnál. | Success |
| Admin CAFF feltöltés | Bejelentkezett adminisztrátor megpróbál feltölteni egy új CAFF fájlt. | Success |
| Admin CAFF keresés | Bejelentkezett adminisztrátor megpróbál keresni a CAFF fájlok között. | Success |
| Admin CAFF letöltés | Bejelentkezett adminisztrátor megpróbál letölteni egy CAFF fájlt. | Success |
| Admin CAFF törlés| Bejelentkezett adminisztrátor megpróbál kitörölni egy CAFF fájlt. | Success |
| Admin CAFF komment módosítás | Bejelentkezett adminisztrátor megpróbálja módosítani a saját kommentjét egy CAFF fájlnál. | Success |
| Admin CAFF kommentelés | Bejelentkezett adminisztrátor megpróbál kommentelni egy CAFF fájlhoz. | Success |
| Admin CAFF saját komment módosítás | Bejelentkezett adminisztrátor megpróbálja módosítani a saját kommentjét egy CAFF fájlnál. | Success |
| Admin CAFF komment módosítás | Bejelentkezett adminisztrátor megpróbál módosítani egy más által írt kommentet egy CAFF fájlnál. | Success |
| Admin CAFF komment törlés | Bejelentkezett adminisztrátor megpróbál törölni egy más által írt kommentet egy CAFF fájlnál. | Success |
| Admin saját adatmódosítás | Adminisztrátor megpróbálja módosítani a saját adatait. | Success |
| Admin adatmódosítás | Adminisztrátor megpróbálja módosítani egy felhasználó adatait. | Success |
| Admin adattörlés | Adminisztrátor megpróbálja törölni egy felhasználó adatait. | Success |
| Admin új felhasználó | Adminisztrátor megpróbál felvenni egy új felhasználót. | Success |
| Admin napló lekérdezése | Adminisztrátor megpróbálja lekérdezni a naplózási adatokat. | Success |