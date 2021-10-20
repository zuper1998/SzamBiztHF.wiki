# Követelmények

## Funkcionális követelmények

A project célja a félév során, egy olyan elosztott rendszer elkészítése, amelyben a felhasználók egy android applikáción keresztül tudnak feltölteni, illetve megnézni CAFF fájlokat, és kommentelni más felhasználó által feltöltött fájlok alatt. A felhasználóknak továbbá lehetősége van (és kötelező) saját fiókot létrehoznia, így meg tudja tekinteni korábbi fájljait és kommentjeit is.

## Use-case

Jelenleg kétféle szerepkörű felhasználó létezik: alapjogokkal rendelkező felhasználó és adminisztrátor. Az különböző felhasználó típusokhoz tartozó elérhető funkciókat az alábbi use-case diagrammok szemléltetik:

### Felhasználó:

A felhasználónak bejelentkezés után lehetősége van CAFF fájlok feltöltésére, letöltésére, keresésére és hozzájuk kommentelésre. Ahhoz, hogy sikeresen be tudjon jelentkezni szüksége van egy felhasználói fiókra, ezt a regisztrációval tudja elérni. Továbbá bejelentkezés után lehetősége van saját adatainak módosítására is.
 
![user_user_case](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/UseCaseUser.drawio.png)

### Admin:

Az admin felhasználó bejelentkezés után rendelkezik minden olyan jogkörrel, mint a felhasználó. Ezeken felül képes a regisztrált felhasználók adatainak módosítására és azoknak a törlésére, vagy akár új felhasználók felvételére is. Az adminisztrátor tudja módosítani és törölni a mások által feltöltött CAFF fájlokat, illetve mások kommentjeit. Továbbá lehetősége van a naplózási fájlok megtekintésére.

![admin_use_case](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/UseCaseAdmin.drawio.png)

## Biztonsági követelmények és célok

A tervezés során a CIA és az AAA biztonsági követelményeket követtük.

### Bizalmasság 

A felhasználók csak saját adataikat tudják megtekinteni (CAFF fájlok megosztottak), illetve az adminisztrátoroknak van más felhasználók adatainak megtekintésére lehetőségük. 

### Integritás 

A felhasználók csak saját adataikat tudják módosítani, kivétel az adminisztrátorok, akik más felhasználók adatait és kommentjeit is tudják módosítani.
 
### Elérhetőség 
 
A felhasználók időponttól és időkorláttól (kivétel hosszabb inaktivitás) függetlenül elérhetik a saját maguk, illetve mások által feltöltött CAFF fájlokat és azok kommentjeit. A felhasználók huzamosabb ideig történő inaktivitás után ki lesznek jelentkeztetve. 
 
### Autentikáció 
 
A felhasználóknak a funkciók használata előtt kötelezően be kell jelentkezniük. Csak akkor tudják használatba venni a rendszer funkcióit, ha sikeresen bejelentkeztek. Az első használat előtt szükséges egy felhasználói fiók létrehozása.

### Autorizáció
 
A felhasználók csak azokat a funkciókat érhetik el, amelyet a saját szerepkörük megenged (felhasználó esetében lásd: felhasználó use-case). Az adminisztrátori szerepkör (lásd: admin use-case) minden funkciót elérhetővé tesz. 

### Auditálás 

A felhasználók tevekénységét naplózza a rendszer. A naplóhoz az adminisztrátorok hozzáférnek a megfelelő felületen keresztül. 

### Rendszer és környezete

Az egyes védelmi komponensek tervezésekor, illetve a teljes rendszer megalkotásakor a STRIDE keretrendszer elemit és a korábbi megállapításainkat felhasználva a következő képpen készítettük fel a rendszert:

* Spoofing: Autentikációs komponens csak akkor engedélyezi a továbblépést ha megfelelő információkat szolgáltatnak a felhasználók magukról (amit csak ők tudnak).
* Tampering: Hozzáférési komponens megakadályozza az olyan adathozzáféréseket (pl. módosítás) amelyekhez nincs joga a felhasználónak.
* Repudiation: Naplózási komponens feladata minden felhasználói tevékenységet elmenteni így biztosan visszakövethető egy-egy esemény.
* Information disclosure: Csak olyan információkat adunk ki a felhasználóknak amik csak rájuk vonatkoznak.
* Denial of service: Autentikációs komponens gondoskodik róla hogy a felhasználók csak a saját jogkörükben érhessenek el funkciókat.
* Elevation of privilage: Autentikációs komponens gondoskodik róla hogy csak a megfelelő autentikációs adatokkal legyenek elérhetők a szolgáltatások.

A rendszerünk két fő belső komponensből áll, az egyik az adatbázis, ahol a perzisztensen tárolandó adatok foglalnak helyet (parse-olt CAFF-ok, user adatok, kommentek, napló). A másik a webszerver, ami a felhasználói és admin kéréseket szolgál ki, megvalósítja az üzleti logikát, és kezeli az adatbázishoz fordulást. A rendszer környezetében továbbá megtalálhatóak - a kliensen keresztül - a felhasználók és az adminisztrátorok, akik a megbízhatósági határon kívül helyezkednek el. Természetesen a működéshez a webszervernek fogadnia kell a kéréseket és válaszolnia kell a felhasználóknak, (kétirányú kommunikáció) így felkészült kell legyen a támadásokkal szemben.   

![rendszer kornyezet](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/kornyezetidiagram.drawio.png)

## Threat assessment

A rendszerünk két külső felhasználói android applikációja a működés során kéréseket küld a Webszervernek. Az alábbi ábrán a Webszerver az implementációban a kontroller osztályoknak felel meg. Itt lesznek definiálva az egyes backend végpontok, amik a kérések kiszolgálásáért és az üzleti logika megvalósításáért felelősek. Minden hívás feldolgozása előtt, a kérésről eldöntésre kerül a _Autentikációs komponens_ által, hogy az adott hívónak van-e jogosultsága az adott funkció eléréséhez. Abban az esetben, ha igen a kiszolgálás megtörténhet. Abban az esetben ha a funkció adatbázis olvasási vagy írási műveletet von magával akkor a szerver az adott erőforráskezelőhöz (repository) fordul. Ilyen kezelők végzik az adatbázisokkal kapcsolatos műveleteket. Az adatok elérése előtt, viszont az autentikált felhasználóról el kell dönteni hogy van-e joga az elérendő adatok használatára, ezt a _Hozzáférés védelmi komponens_ dönti el. Ha ezen az ellenőrzésen is sikeresen átesett egy felhasználó, akkor teljesülhet kérése, ennek a végbemenetelét a naplózási komponensnek továbbá regisztrálnia is kell (itt a pontos idő szükséges).         

![DataFlow](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/DataFlow.drawio.png)

## rendszer struktúra

A CAFF menedzser rendszer baloldalon látható interface-eket biztosítja a felhasználók számára. A regisztrációs és bejelentkezési endpointok a felhasználói adatkezelési komponenssel állnak kapcsolatban, amely az adatbázissal kommunikál majd. Az adatbázissal történő kommunikáció során fontos, hogy a user adatokat megfelelő biztonsággal és konzisztenciával kezeljük, hiszen itt lesznek eltárolva a jelszavak és szerepek is. A CAFF kezelés esetében az egyes endpointok a CAFF kezelőbe futnak majd be, ami természetesen kapcsolatban áll a CAFF adatbázissal, és a logolási komponenssel is. Hasonlóan a kommentek estében. Az eléréshez továbbá szükség van az elérhetőség vizsgálatára így a kezelő komponensek kapcsolatban állnak a felhasználói kezelővel az adat integritás biztosítása érdekében. Ezen felül minden endpoint ahol autentikáció szükséges kapcsolatban van az autentikációs komponenssel és a felhasználói adatok módosításával foglalkozó endpoint továbbá kapcsolatban van a hozzáférési komponensel is (a komponensek nem állnak egymással közvetlen kapcsolatban (autentikáció és repository) csak a controllerel)    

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

Adminként továbbá lehetőség van a naplózási fájlok lekérésére (bejelentkezés után), ekkor az admin a controlleren keresztül egy egyszerű lekéréssel megkapja a kívánt listát 

![AdmingetLog](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/admin_call_getLog.drawio.png)

Adminisztrátornak lehetősége van még új felhasználót is a rendszerhez adni, ehhez bejelentkezés után egyszerűen meghívva a repository hozzáadással kapcsolatos függvényét van lehetősége.

![AdminAddNewUser](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/Sequence%20Diagrams/user_call_addUser.drawio.png)

A CAFF fájlok kezelésének folyamata mind módosítás (admin), hozzáadás, letöltés vagy törlés (admin) esetén. A felhasználók az eddigieknek megfelelően autentikálják magukat, és sikeres autentikáció után férnek hozzá a funkciókhoz. A funkció maga a CAFF repositoryhoz fordul az elvégezendő feladatokkal (ha hozzáfér, szükség esetén hozzárendeli az adott időt is.). Siker esetén az elvégzett folyamatok logolásra kerülnek.

![CAFFManagement](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/Sequence%20Diagrams/user_call_uploadAndDownloadv4.drawio.png)

Kommentelésnél - autentikáció után - ha létezik az adott CAFF, akkor a repository a kezelőn keresztül hozzáadja az adott kommentet az aktuális időponttal az adatbázishoz, majd logolás után visszatér. 
 
![Comment](https://github.com/zuper1998/SzamBiztHF/blob/main/plans/Sequence%20Diagrams/user_call_commentv2.drawio.png)

# Tesztelési terv

## Funkcionális tesztek

A leírásokban a "felhasználó" a nem adminisztrátor jogkörű felhasználókat jelenti.

| Teszteset | Teszteset leírása | Elvárt kimenet |
| ------------- | ------------- | ------------- |
| Regisztráció létező adatokkal | Korábban regisztrált felhasználó megpróbál újra regisztrálni a korábbi adataival. | Failure |
| Regisztrálatlan felhasználó bejelentkezés | Regisztrálatlan felhasználó megpróbál bejelentkezni. | Failure |
| Regisztráció | Regisztrálatlan felhasználó megpróbál regisztrálni megfelelő formátumú adatokkal. | Success |
| Nem megfelelő regisztráció | Regisztrálatlan felhasználó megpróbál regisztrálni nem megfelelő formátumú adatokkal (pl. jelszó erősségigényeknek nem tesz eleget). | Failure |
| Bejelentkezés jó adatokkal | Regisztrált felhasználó a saját felhasználónevével és jelszavával próbál bejelentkezni. | Success |
| Admin bejelentkezés jó adatokkal | Adminisztrátor a saját felhasználónevével és jelszavával próbál bejelentkezni. | Success |
| Bejelentkezés rossz adatokkal | Regisztrált felhasználó rossz megadott adatokkal (pl. jelszó) próbál bejelentkezni. | Failure |
| Admin bejelentkezés rossz adatokkal | Adminisztrátor rossz megadott adatokkal (pl. jelszó) próbál bejelentkezni. | Failure |
| Adatmódosítás | Bejelentkezett felhasználó megpróbálja módosítani a saját adatait. | Success |
| Nem bejelentkezett adatmódosítás | Nem bejelentkezett felhasználó megpróbálja módosítani a saját adatait. | Failure |
| CAFF feltöltés | Bejelentkezett felhasználó megpróbálja feltölteni egy új CAFF fájlt. | Success |
| Nem bejelentkezett CAFF feltöltés | Nem bejelentkezett felhasználó megpróbálja feltölteni egy új CAFF fájlt. | Failure |
| CAFF keresés | Bejelentkezett felhasználó megpróbál keresni a CAFF fájlok között. | Success |
| Nem bejelentkezett CAFF keresés | Nem bejelentkezett felhasználó megpróbál keresni a CAFF fájlok között. | Failure |
| CAFF letöltés | Bejelentkezett felhasználó megpróbál letölteni egy létező CAFF fájlt. | Success |
| Nem bejelentkezett CAFF letöltés | Nem bejelentkezett felhasználó megpróbál letölteni egy létező CAFF fájlt. | Failure |
| Nem létező CAFF letöltés | Bejelentkezett felhasználó megpróbál letölteni egy nem létező CAFF fájlt. | Failure |
| CAFF kommentelés | Bejelentkezett felhasználó megpróbál kommentelni egy létező CAFF fájlhoz. | Success |
| Nem bejelentkezett CAFF kommentelés | Nem bejelentkezett felhasználó megpróbál kommentelni egy létező CAFF fájlhoz. | Failure |
| Nem létező CAFF kommentelés | Bejelentkezett felhasználó megpróbál kommentelni egy nem létező CAFF fájlhoz. | Failure |
| CAFF saját komment módosítás | Bejelentkezett felhasználó megpróbálja módosítani a saját kommentjét egy CAFF fájlnál. | Success |
| Nem bejelentkezett CAFF saját komment módosítás | Nem bejelentkezett felhasználó megpróbálja módosítani a saját kommentjét egy CAFF fájlnál. | Failure |
| Admin CAFF feltöltés | Bejelentkezett adminisztrátor megpróbál feltölteni egy új CAFF fájlt. | Success |
| Nem bejelentkezett admin CAFF feltöltés | Nem bejelentkezett adminisztrátor megpróbál feltölteni egy új CAFF fájlt. | Failure |
| Admin CAFF keresés | Bejelentkezett adminisztrátor megpróbál keresni a CAFF fájlok között. | Success |
| Nem bejelentkezett admin CAFF keresés | Nem bejelentkezett adminisztrátor megpróbál keresni a CAFF fájlok között. | Failure |
| Admin CAFF letöltés | Bejelentkezett adminisztrátor megpróbál letölteni egy létező CAFF fájlt. | Success |
| Nem bejelentkezett admin CAFF letöltés | Nem bejelentkezett adminisztrátor megpróbál letölteni egy létező CAFF fájlt. | Failure |
| Admin nem létező CAFF letöltés | Bejelentkezett adminisztrátor megpróbál letölteni egy nem létező CAFF fájlt. | Failure |
| Admin CAFF törlés| Bejelentkezett adminisztrátor megpróbál kitörölni egy létező CAFF fájlt. | Success |
| Felhasználó CAFF törlés | Bejelentkezett felhasználó megpróbál kitörölni egy létező CAFF fájlt. | Failure |
| Nem bejelentkezett admin CAFF törlés | Nem bejelentkezett adminisztrátor megpróbál kitörölni egy létező CAFF fájlt. | Failure |
| Admin nem létező CAFF törlés | Bejelentkezett adminisztrátor megpróbál kitörölni egy nem létező CAFF fájlt. | Failure |
| Admin CAFF kommentelés | Bejelentkezett adminisztrátor megpróbál kommentelni egy létező CAFF fájlhoz. | Success |
| Nem bejelentkezett admin CAFF kommentelés | Nem bejelentkezett adminisztrátor megpróbál kommentelni egy létező CAFF fájlhoz. | Failure |
| Admin nem létező CAFF kommentelés | Bejelentkezett adminisztrátor megpróbál kommentelni egy nem létező CAFF fájlhoz. | Failure |
| Admin CAFF saját komment módosítás | Bejelentkezett adminisztrátor megpróbálja módosítani a saját kommentjét egy CAFF fájlnál. | Success |
| Nem bejelentkezett admin CAFF saját komment módosítás | Nem bejelentkezett adminisztrátor megpróbálja módosítani a saját kommentjét egy CAFF fájlnál. | Failure |
| Admin CAFF komment módosítás | Bejelentkezett adminisztrátor megpróbál módosítani egy más által írt létező kommentet egy CAFF fájlnál. | Success |
| Felhasználó CAFF komment módosítás | Bejelentkezett felhasználó megpróbál módosítani egy más által írt létező kommentet egy CAFF fájlnál. | Failure |
| Nem bejelentkezett admin CAFF komment módosítás | Nem bejelentkezett adminisztrátor megpróbál módosítani egy más által írt létező kommentet egy CAFF fájlnál. | Failure |
| Admin CAFF nem létező komment módosítás | Bejelentkezett adminisztrátor megpróbál módosítani egy nem létező kommentet egy CAFF fájlnál. | Failure |
| Admin nem létező CAFF komment módosítás | Bejelentkezett adminisztrátor megpróbál módosítani egy kommentet egy nem létező CAFF fájlnál. | Failure |
| Admin CAFF komment törlés | Bejelentkezett adminisztrátor megpróbál törölni egy más által írt kommentet egy CAFF fájlnál. | Success |
| Felhasználó CAFF komment törlés | Bejelentkezett felhasználó megpróbál törölni egy más által írt kommentet egy CAFF fájlnál. | Failure |
| Nem bejelentkezett admin CAFF komment törlés | Nem bejelentkezett adminisztrátor megpróbál törölni egy más által írt kommentet egy CAFF fájlnál. | Failure |
| Admin CAFF nem létező komment törlés | Bejelentkezett adminisztrátor megpróbál törölni egy más által írt nem létező kommentet egy CAFF fájlnál. | Failure |
| Admin nem létező CAFF komment törlés | Bejelentkezett adminisztrátor megpróbál törölni egy más által írt kommentet egy nem létező CAFF fájlnál. | Failure |
| Admin saját adatmódosítás | Bejelentkezett adminisztrátor megpróbálja módosítani a saját adatait. | Success |
| Nem bejelentkezett admin saját adatmódosítás | Nem bejelentkezett adminisztrátor megpróbálja módosítani a saját adatait. | Failure |
| Admin adatmódosítás | Bejelentkezett adminisztrátor megpróbálja módosítani egy felhasználó adatait. | Success |
| Felhasználó adatmódosítás | Bejelentkezett felhasználó megpróbálja módosítani egy másik felhasználó adatait. | Failure |
| Nem bejelentkezett admin adatmódosítás | Nem bejelentkezett adminisztrátor megpróbálja módosítani egy felhasználó adatait. | Failure |
| Admin nem létező adatmódosítás | Bejelentkezett adminisztrátor megpróbálja módosítani egy nem létező felhasználó adatait. | Failure |
| Admin adattörlés | Bejelentkezett adminisztrátor megpróbálja törölni egy felhasználó adatait. | Success |
| Felhasználó adattörlés | Bejelentkezett felhasználó megpróbálja törölni egy másik felhasználó adatait. | Failure |
| Nem bejelentkezett admin adattörlés | Nem bejelentkezett adminisztrátor megpróbálja törölni egy felhasználó adatait. | Failure |
| Admin nem létező adattörlés | Bejelentkezett adminisztrátor megpróbálja törölni egy nem létező felhasználó adatait. | Failure |
| Admin új felhasználó | Bejelentkezett adminisztrátor megpróbál felvenni egy új felhasználót. | Success |
| Felhasználó új felhasználó | Bejelentkezett felhasználó megpróbál felvenni egy új felhasználót. | Failure |
| Nem bejelentkezett admin új felhasználó | Nem bejelentkezett adminisztrátor megpróbál felvenni egy új felhasználót. | Failure |
| Admin napló lekérdezése | Bejelentkezett adminisztrátor megpróbálja lekérdezni a naplózási adatokat. | Success |
| Felhasználó napló lekérdezése | Bejelentkezett felhasználó megpróbálja lekérdezni a naplózási adatokat. | Failure |
| Nem bejelentkezett admin napló lekérdezése | Nem bejelentkezett adminisztrátor megpróbálja lekérdezni a naplózási adatokat. | Failure |
| Admin nem létező naplóbejegyzés lekérdezése | Bejelentkezett adminisztrátor megpróbál lekérdezni egy nem létező naplóbejegyzést. | Failure |