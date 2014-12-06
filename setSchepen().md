**setSchepen(_Array_)** is een functie die de client naar de server moet sturen wanneer alle schepen zijn neergezet.

setSchepen() verwacht een array die u precies ook bij [getSchepen()](https://github.com/zaddev/BattleShipJS/wiki/getSchepen()) heeft gekregen. We hebben het dan over de **eerste waarde** in de array van [getSchepen()](https://github.com/zaddev/BattleShipJS/wiki/getSchepen()) (de array met alle schepen).

**Hierbij controleert de server of de schepen volgorde nog wel klopt.** 

U moet dus via de client alleen de waardes _position, x en y_ aanpassen.


Hiermee geeft u de schepen door:
* Position: `(string)` "horizontaal" of "verticaal"
* X: `(string)` waarde x die het startpunt van het schip aangeeft (Niet buiten het veld)
* Y: `(string)` waarde y die het startpunt van het schip aangeeft (Niet buiten het veld)