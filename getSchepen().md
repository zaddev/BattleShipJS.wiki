**getSchepen()** is een functie die aangeroepen wordt wanneer u in een game geplaatst bent en er is een player 2 ook verbonden.

***

U ontvangt een Array van 2 waardes. 

* De eerste waarde is een grote array met objecten die schepen moeten voorstellen.
* De tweede waarde is 1 object met een width en een height

Hieronder een klein voorbeeld hoe de array opgebouwd kan zijn:



```
[
    [
        {
            afmeting: 5,
            naam: "vliegdekschip",
            position: 0,
            x: 0,
            y: 0
        },
        {
            afmeting: 4,
            naam: "slagschip",
            position: 0,
            x: 0,
            y: 0
        }
    ],
    {
        width: 10,
        height: 10
    }
]
```

* Hierin is afmeting de grootte van het schip
* de naam de naam van het schip
* de position is 0 / leeg
* X en Y zijn 0 / leeg