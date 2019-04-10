Ha már kipróbáltad a hivatalos megjelenés előtt a v2-es verziót ebben az esetben a tárolód a `testing_v2` verzión kell álljon.

Ahhoz, hogy megkapd a további programfrissítéseket és javításokat át kell állnod a fő ágra az alábbi parancsot használva:

Készíts először biztonsági másolatot

`cp digionline digionline.testing_v2`

`cd digionline`

`git reset --hard origin/master`

`git pull origin master`

Ekkor a fájlok alaphelyzetbe álltak, a config.ts, az epg.xml, digionline.service és a digionline.sh fájlok - melyek nem a repository részei - törlődtek. A biztonsági másolatból másold vissza ezeket!

Ha kész vagy a `npm test` parancs futtatásával kiderül sikeres volt-e az átállás. Ha nem kérdezz nyugodtan a Telegram csatornánkon!