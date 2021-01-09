**Elég egyszer letölteni, hogy legyen egy m3u8 fájlom és utána már nincs szükség a programra sem?**

Nem. Ez egy kis programocska, ami összeköti a KODI IPTV plugin-ját a digionline rendszerével, így nem csak böngészőből, vagy androidon tudsz vele tévézni hanem KODI-ban is.

**Akkor ingyen tévézhetek?**

Nem. Csak akkor használható az app ha van is digionline accountod. Tehát ha be tudsz jelentkezni a digionline.hu-n akkor fog csak működni ez is. Ehhez kell Digis internet és tévé előfizetés is utolsó információm szerint.

**Ez a program akkor legális?**

Mivel érvényes digi előfizetéssel kell rendelkezz így igen, legálisan használható.

**Telepíthető NAS-ra is az alkalmazás?**

Elvileg igen. Utána kell nézned, hogy a NAS-ra telepíthető-e node (nodejs) keretrendszer legalább 8.x változata. Ha igen akkor valószínűleg nyert ügyed van.

**Nekem sima okostévém van, azon futtatható?**

Alapvetően nem. Nem csak egy csatornalistát kell átmásolni a tévére hanem ennek az app-nak futnia kell egy számítógépen (akár raspberry pi-n). Ha tudod/hajlandó vagy járatni a számítógéped a tévézéshez akkor igen, van esély arra, hogy az okostévéd IPTV programjával megetesd az m3u8 fájlt, bár a legtöbb alkalommal nem szokott tökéletesen működni.

**A program Windows-on is futtatható?**

Alapvetően linuxra készült, hogy univerzális lehessen. Plusz ha Windows akkor már eleve tudod nézni böngészőben is. De természetesen igen a válasz, node keretrendszer Windows-ra is telepíthető, így ez a program is. Viszont lehetnek gondok a Windows Tűzfal beállításaival - elképzelhető, hogy indításkor kérni fogja az engedélyt.

**Mi a legjobb megoldás a tévézésre?**

Egy raspberry pi-t vásárolsz (legalább 2-es verziót), felteszel rá egy OSMC-t (ez a KODI raspberry pi-s változata) és a "Hogyan telepítsem Raspberry Pi OSMC rendszerre?" bekezdésben leírtaknak megfelelően telepíted az alkalmazást és beállítod a KODI IPTV pluginját. Ez a videó segítségedre lesz: https://www.youtube.com/watch?v=Fp03feTzXWg

**Beállítottam az IPTV pluginban a műsorújság url-jét is, de hibásan jelennek meg a műsorok**

Próbálkozz az óraeltolódás állításával. Ha ez sem segít lehet változott a csatornakínálat és még nem frissítettem az appot. Vegyél fel hibajegyet, vagy szólj nekünk Telegram-on!

**TVHeadend-el használnám a programot - megoldható?**

Igen. Ha a TVHeadend beolvassa az m3u8 fájlt, van egy csatornalistád, de egyiket sem tudja megnyitni először nézd meg az alulról felnyitható log-ot. Elő szokott fordulni, hogy nem a megszokott helyen van az ffmpeg binárisa. Erre hamarosan érkezni fog egy patch, de addig nyugodtad keresd meg a digionline.ts fájlban az /usr/bin/ffmpeg sorát és módosítsd arra az elérési útra ami a te gépeden van.

**OSMC frissítés után nem működik az app!**

Valszeg a frissítés elvitte a már fenn lévő szükséges csomagokat, próbálkozz először ezzel:

sudo su

cd /home/osmc/digionline

apt-get install -y nodejs git

apt-get install -y npm

npm install typescript -g

./digionline.sh

Ha úgy látod megfelelően elindult készen is vagy, ha továbbra is gondok vannak írj nekünk nyugodtan Telegramon, vagy rakd vissza a korábbi verziót.

