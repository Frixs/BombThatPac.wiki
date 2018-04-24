# Způsob testování aplikace

Testování aplikace je, v našem případě, možné provést stejně jako u každé jiné aplikace, bez ohledu na to, zda je to hra. Vývoj hry je za pomoci herního enginu Unity3D, kde je již spoustu mechanik předem hotových, a zjednodušeně řečeno, my je používáme jako knihovnu v našem projektu.

Projekt je nastavený na dobu 3 měsíců a s ohledem na to, že se jedná o počítačovou hru, tak rozsahem není nijak monstrózní. Hra je rozsahově veliká přibližně jako známé hře Bomberman, od které taktéž přebíráme část nápadu. Jedná se i o první projekt, který jsme v tomto prostředí vyvíjeli. Kód je navíc řádně dokumentován. Z důsledků těchto faktorů zde nemáme žádné jednotkové testy. Ovšem při větším projektu by tyto testy byly určitě nezbytnou součástí.

Pro naší aplikaci jsme se tedy rozhodli zaměřit testování pouze na play-test, tzn. testování a reakce na hráčích dané hry. Plán je takový, že několika dvojicím předložíme hru a budeme sledovat jejich reakce při prvním spuštění, potíže, pokud nějaké nastanou a všechny další možné faktory, které pak zahrneme do sledování. Na závěr, po dostačující množině testerů, uděláme souhrn statistik a podle nich se pokusíme hru upravit, a pokud budou změny zásadní, tak je potřeba celý proces testování opakovat.

## Hlavní prvky pozorování:
* První spuštění hry (orientace v menu).
* Rychlost pochopení/nalezení ovládání.
* Rychlost pochopení/nalezení cíle hry.
* Reakce na objekty ve hře, jejich pochopení.

## Scénáře:
### 1. Ovládání/pochopení hry.
Hráči bude předložena předinstalovaná hra, kterou může spustit. Jakýkoli další jeho pohyb napříč UI a samotnou hrou je věc, která je potřeba pozorovat a vyvést z ní důsledný závěr (například, trvalo mu 5min než našel tlačítko start nebo nevěděl co je cílem hry do samého konce, atd.).

### 2. Balancování hry.
Test je potřeba provést několikrát, aby nebylo možné udělat ukvapený závěr, který není třeba. Ve hře se vyskytuje několik předmětů, které hráči dávaji různé schopnosti, včetně jeho bomby. Je potřeba zjistit zda si tyto předměty jsou rovny a třeba není jeden z nich o tolik silnější než ostatní, že dokáže hráči instantně vyhrát hru. Budou se sledovat všechny mechaniky od rychlosti hráče, dosahu bomby až právě po zmíněné předměty.