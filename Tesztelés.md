# Statikus tesztelés

Statikus teszteléshez SonarCloud-ot, illetve fejlesztés közben SonarLint-et használtunk.
 
## SonarCloud

### Felépítés

A tesztelés során a sonarcloud cloud alapú statikus tesztelést használtuk a folyamatos ellenőrzéshez. A rendszer működésileg egyszerű: 
1. A kódot feltöltjük github-ra. 
2. Github Action futása közben meghívja a build.gradle-ben definiált komponenseket és ezzel magát az alkalmazást is fordítja.
3. A Gradle-ből sonarcloudra érkezik a kérés hogy ellenőrizze a kódot mely eredménye perceken belül látható is lesz. 

### Tapasztalatok:

Először csak a backend-et teszteltük, ahol egy-két biztonsgái hibát talált a kódban, továbbá több kisebb issue-t és több "code smell"-t. A backend-re vonatkozó első security hiba könnyen javításra került, a második viszont egy false alarm volt, és rövid vizsgálat után megállapítottuk ennek kilétét. A probléma a szerver SecurityConfig-jában a csrf (cross-site-request-forgery) protection kikapcsolása volt. Ez akkor lehet probléma ha a van olyan endpoint ahol lehetőség van a szerver állapotát változtatni. Ez valóban okozhat problémát, viszont a backend úgy lett elkészítve hogy minden endpoint szabadon hívható kivétel ahol megköveteljük az autentikációt (így könnyebb az adott szerepeket funkciókhoz rendelni). Ilyen autentikációt nem megkövetelő cím csak a regisztráció és a bejelentkezés, amely mivel pont a fiók management első lépései így nem okoznak problémát (később jwt tokent használtunk azonosításra).

Az issuek többrésze az Optional típusú változók nem ürességének tesztelésére vonatkozott, ezek nagyrésze mind false alarm volt, mivel működés közben ezek máshogyan lettek jelezve a rendszerben, de ettől függetlenül implementáltuk a megadott problémákra a megoldást. A többi valós probléma esetén hasonlóan vizsgálatot követően javításokat eszközöltünk.

Másodjára javítás után már az andorid applikációkat is tesztelés alá vetettük. Az android applikációban több különböző problémát is jelzett a sonarcloud.
Az első szembetűnő probléma a kód duplikáció volt, ami azért tekinthető ignorálhatónak, mivel az applikációkban, ugyan van nagyon sok nézet és lista, melyek kódja hasonló viszont, van amiben eltérnek, továbbá az egyes nézetek és listák, mivel ugyan abból származnak le, vagy azonos típusú hívásokat készítenek így maximum csak paraméterben és extra üzleti logikában térnek el térnek el. Ettől függetlenü abban az esetben ha volt lehetőségünk akkor egy külön könyvtárba szerveztük az egyes layout fájlokat illetve kódokat.

Az applikációban több false alarm is jelen volt továbbá ezek a következőek:
* Nem titkosítottak a caff fájlok feltöltés és letöltéskor: hamis hiba mivel a caff nem tartalmaz kényes adatot.
* Engedéjezzük a cleartext forgalmat: HTTPS használata esetén ezt kikapcsolnák, HTTP-hez szükséges azonban.
* Szerver IP address hard code-olva: A cím az andorid developer gépére mutató címe így ez nem gond.
* Külső tárhelyre mentés elérhetősége: A caff fájlokhoz bárki hozzáférhet letöltés után, a letöltő applikációból, hasonló okból nem probéma mint az első esetben.
* Tárhelyre mentésre felszolító engedély valóban szükséges-e a kódban: Igen hiszen a caffokat oda szeretnénk letölteni, és ehhez szükséges a felhasználó engedélye.

## SonarLint

A kódot szerkesztés közben folyamatosan sonarLint-el teszteltük a helyesség megmaradása érdekében.

# Dinamikus tesztelés:

A szerver működésést postman segítségével teszteltük elindítás után, ahol lehetőségünk volt kollaboratívan egy gyüjteményt létrehozni amiben különböző kéréseket hoztunk létre.