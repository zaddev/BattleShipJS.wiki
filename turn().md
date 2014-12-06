**turn()** is een functie die de client ontvangt wanneer het uw beurt is.

Hierbij ontvangt u ook het schot `(Array [x,y])` terug van de vorige beurt. Als de turn de eerste beurt is dan is de waarde `undefined`.

Om het spelletje door te laten gaan moet in deze functie [setShoot()](https://github.com/zaddev/BattleShipJS/wiki/setShoot()) komen.