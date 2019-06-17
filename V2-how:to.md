Tudnivalók az új Digionline v2-es servletről.

Funkciókban lényeges újdonságokat nem hoz ez a verzió, csupán a digi rendszerének refaktorálása miatt szükséges itt is igazodni az új környezethez.

A - jelenleg még master ágban lévő - v1.0.12 verzió hivatalosan kifutott, már tovább nem támogatott programverzió. Az új fejlesztés jelenleg tesztelői ágban fut, az átálláshoz a program újratelepítése lesz szükséges. Mivel visszafelé nem kompatibilis, a kódbázis szinte teljes mértékben eltér így kapott a program új fő verziószámot.


**FONTOS**

A program typescript-ben íródott. Ne módosítsd a js fájlokat, ezek már lefordított fájlok, egy update egyből felülírja ezeket a módosításokat.

Ha **módosítottad a config.ts fájlt** (például felhasználónév/jelszó csere történik) az alábbi instrukciókat kövesd:

`systemctl stop digionline`

`npm test`

Ekkor a program újrafordul és a konzolon látod, hogy fut-e vagy sem. Ha nem dobott hibát lépj ki CTRL^C-vel, majd indítsd újra a gépet vagy a digionline appot!

Tisztelettel megkérlek, hogy ne email-ben, ne facebook messengeren keress meg azzal ha a program nem működik vagy nem tudod telepíteni! Ajánlom figyelmedbe Telegram csatornánkat ahol a közösség chat alapon segítséget tud nyújtani a telepítésben ha kezdő vagy, illetve ha hibás működést találtál nyugodtan vegyél fel issue-t itt github-on vagy ha tudod hogyan oldható meg a probléma küldj be nyugodtan pull request-et.

Linux rendszerre telepítés: [V2 how:to:linux](https://github.com/szabbenjamin/digionline/wiki/V2-how:to:linux)

Linux rendszeren systemctl-el szolgáltatásként beállítás: [V2 how:to:daemon](https://github.com/szabbenjamin/digionline/wiki/V2-how:to:daemon)


Ha pedig támogatni szeretnéd a projektet meghívhatsz egy söröcskére itt: https://paypal.me/dicsportal

Telegram csoportunkhoz pedig itt csatlakozhatsz: https://t.me/szabbenjamin_digionline


Minden támogatást, hozzászólást, építő jellegű kritikát örömmel fogadok!