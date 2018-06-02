_A leírásért köszönet Sentinel800-nek!_

1., nodejs v7 vagy annál nagyobb futtatókörnyezetet a saját windows rendszeredre:

https://nodejs.org/en/download/package-manager/

A linken keressük meg a megfelelő verziót és rakjuk fel.

2., A node consolt indítsunk el és álljunk arra a meghajtóra ahova telepíteni akarjuk a servlet et.

3, A servlet fájlait másoljuk le, szedjük le. Figyeljünk a mappákra is. (engine)

4.,notepad al szerkesszük a config.sample.js-t és mentsük le config.js ként.
URL ként a gép ip-je kell amiről fut a servlet és egy tetszőleges port megadása a : után. (Figyeljünk rá, hogy nehogy törüljük a ' karaktereket)

5., node console-ban lépjünk a digionline mappába, majd az engine-be

npm install

ha lefutott:

npm start

Ha nincs hibaüzenet elkezdi a munkát a servlet és kész vagyunk. A consolon üzeneteket fog írni és megjelenik egy m3u valamint egy xml. A servlet már akkor működik, miközben szedi a műsorújságot.

6.,Az IPTV kliensnek osszuk meg a mappát amibe a servlet a m3u-t és a xml -t generálta, majd
tallózzuk be m3u-t a csatornalistához, az xml-t az EPG-hez.