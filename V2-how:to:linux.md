Alapjábavéve linux rendszert vagy valamilyen debian/ubuntu közeli OS-t ajánlok és ehhez találod a guide-ot:

Lépj rendszergazda módba:

`su vagy sudo su`

`apt-get update;`

`curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -`

`apt-get install -y nodejs git ffmpeg`

`apt-get install -y npm`

`npm install typescript -g`


Ha nincs curl telepítsd: 

`apt install curl`

Aztán:


`git clone --branch testing_v2 https://github.com/szabbenjamin/digionline`

`cd digionline`

`npm install`

`cp config.sample.ts config.ts`

`touch epg.xml`

`nano config.ts`

itt add meg a bejelentkezési adataidat és a servletet futtató gép ip vagy domain címét!


`npm test`


itt lefordul és elindul a program, konzolon látod, hogy helyes-e a felhasználónév és jelszó, illetve a domain alapján el tudod-e a servletet érni.
Ha valami nem jó CTLR+C-vel ki tudsz lépni az app-ból.

Ha módosítod a felhasználónevet, jelszót vagy bármilyen más beállítást akkor a config.ts fájlt keresd! Ha bármelyik .ts fájlt módosítottad a programot újra kell fordítani - ezt kétféleképpen is megteheted:

`tsc main.ts`

vagy

`npm test`



Az első csak lefordítja a kódot, a második pedig fordít és futtat. 

Ha a háttérben folyamatosan szeretnéd futtatni olvasd el a [**V2 how:to:daemon**](https://github.com/szabbenjamin/digionline/wiki/V2-how:to:daemon) wiki cikket!

Kérdés, észrevétel itt Github-on vagy Telegram csoportunkban: _https://t.me/szabbenjamin_digionline_