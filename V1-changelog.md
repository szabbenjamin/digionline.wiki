A már kifutott 1-es főverziójú alkalmazás frissítései

v1.0.12

- Passhash bevezetése.

Köszi a közreműködést bela333-nak! https://github.com/bela333

v1.0.11

- Bizonyos esetekben való bejelentkezési problémák javítása
- Naplózási rendszer finomhangolása

v1.0.10
- EPG javítások
- epg-fix: "ez is érdekelheti" HTML section kiszűrése a műsorújság generálásakor
- az időzóna korrekció refaktorálása

Köszönöm a közreműködést Siroki Istvánnak! :) https://github.com/istvans

v1.0.9
- History channel versus Viasat History epg javítás

v1.0.8
- MTV Europe műsorújság javítása

v1.0.7
- Tartalmazza az elektronikus programújság (EPG) azon javítását amikor egy-egy csatornán más csatorna műsorai jelentek meg tévesen
- Raspberry pi és egyéb vékonyklienseken az EPG betöltése közben fellépő lassulás kiküszöbölésre került
- EPG műsorok eltolódási javítása (további infók lent)
- update.sh bevezetése, melynek futtatásával nullázódik az epg cache és a legújabb digionline programverzió kerül letöltésre (további infók lent)

v1.0.6

- A közszolgálati csatornák indítási problémáinak javítása

v1.0.5

- DIGIFILM -> FILMNOW átállás EPG-ben való átvezetése

v1.0.4

 - Teljes telepítő melléklet OSMC rendszerre

v1.0.3

- 12 percenként megállásra hibajavítás
- TVHeadend támogatás 
- Program indításának gyorsítása az által, hogy az EPG újratöltése 2 naponta történik és nem minden indításkor
- Minőség beállítására új struktúrájú config.js fájl
- Program stabilitás javítása

v0.9.3

- Lejátszáshoz működő url betöltése
- Képminőség beállítása
- Automata képminőség beállítás
- EPG, csatornalista http kiszolgálás