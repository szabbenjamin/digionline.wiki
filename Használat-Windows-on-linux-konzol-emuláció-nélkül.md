_A leírásért nagy köszönet Késő Róbertnek!_

**Engine mappába 3 fájl kell:**
### npmstart.bat
(megpróbálja kinyírni, dob egy üzenetet, hogy tudjam vette a lapot, majd elindítja)

`taskkill /f /im node.exe`

`mshta "javascript:var sh=new ActiveXObject( 'WScript.Shell' ); sh.Popup( 'npm start', 1, 'DIGI Online', 64 );close()"`

`npm start`

### rejt.vbs 
(rejt)

`CreateObject("Wscript.Shell").Run """" & WScript.Arguments(0) & """", 0, False`

### npmhide.bat​ 
(parancsikonként indítópultba helyezve szépen teszi a dolgát, ahol billentyű kombinációt állítva rá távirányítóval is meghívható, esetleges összeomlás esetén)​

`wscript.exe "rejt.vbs" "npmstart.bat"`