## Felépítés

A tesztelés során a sonarcloud cloud alapú statikus tesztelést használtuk a folyamatos ellenőrzéshez. A rendszer működésileg egyszerű: 
1. A kódot feltöltjük github-ra 
2. Github Action futása közben meghívja a build.gradle-ben definiált komponenseket és ezzel magát az alkalmazást is megépíti
3. A Gradlle-ből sonarcloudra érkezik a kérés hogy ellenőrizze a kódot mely eredménye perceken belül látható is lesz. 

## Tapasztalatok 
