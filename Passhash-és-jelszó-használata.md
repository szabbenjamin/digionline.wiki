_Ez a fícsör a v1.0.12+ verzión érhető el._

Természetesen nem szükséges a digionline rendszerhez használt jelszavadat plaintext, azaz nyers, titkosítatlan formában megadni.

A digi rendszere md5-öt használ, így a config fájlba md5-tel való titkosított jelszó mentésére is lehetőséged van. A megadás formátumát a config.sample.js-ben találod.

**FYI**
* Csak jelszót vagy csak hash-t adj meg. Ha mindkettőt megadod az ellentmondásos és értelmetlen, a program indításkor erre figyelmeztetni is fog és hibát jelezve kilép.
* Ha jelszót tárolsz a config fájlban számolj azzal, hogy email címmel együtt nagyszerű zsákmány ez hackerek számára.
* Az eljárás, amit a digi használ (md5) már egyáltalán nem biztonságos. Olyan jelszót használj a digionline servlethez ami "nem fáj" ha mégis korrumpálódik, kiszivárog.
* Ha nem tudod hogy kell a jelszavad md5-tel titkosítani keress rá google-n. Ha nem megy itthagyok egy linket: https://www.md5hashgenerator.com/
* Ha kérdésed van vagy hibát találtál végy fel issue-t és megbeszéljük!

Köszi az ötletet _bela333_-nak!