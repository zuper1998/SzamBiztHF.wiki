# Követelmények

## Funkcionális követelmények

A project célja a félévsorán, egy olyan elosztott rendszer elkészítése, amelyben a felhasználók egy android applikáción keresztül tudnak feltölteni CAFF fájlokat, illetve megnézni, és kommentelni más felhasználóé alatt. A felhasználóknak továbbá lehetősége (és kötelező) van saját fiókot létrehozni, így meg tudja tekinteni korábbi fájljait és kommentjeit is. 

## Use-case

Az különböző felhasználó típusokhoz tartozó elérhető funkciókat az alábbi use-case diagrammok szemléltetik:

### Felhasználó:

![user usecase](https://media.discordapp.net/attachments/894619109004816386/895038690324250654/unknown.png)

### Admin:

![admin usecase](https://media.discordapp.net/attachments/894619109004816386/895038692157173801/unknown.png)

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

![rendszer kornyezet](https://media.discordapp.net/attachments/894619109004816386/895038693138632724/unknown.png)

## Threat assessment

![teljes kornyezet](https://cdn.discordapp.com/attachments/894619109004816386/895040146087489636/DataFlow.drawio.png)

## rendszer struktúra

## misUse-case

## szekvencia diagrammok