







Zápočtová úloha z předmětu KIV/ZSWI


DOKUMENT SPECIFIKACE POŽADAVKŮ





20.3. 2018




Tým:  Tea12

Členové:
Tomáš KVĚTOŇ			kvetont@students.zcu.cz





Vývoj počítačové hry
DOKUMENT SPECIFIKACE POŽADAVKŮ
Spolupráce se studenty FUD


 

Verze <1.0>





Historie dokumentu

Datum	Verze	Popis	Autor
13.3. 2018	1.00.000	Initialization	Tomáš KVĚTOŇ
21.3. 2018	1.00.000	Upřesnění jednotlivých sekcí.	Tomáš KVĚTOŇ
 
Obsah
1.	Úvod	1
1.1	Předmět specifikace	1
1.2	Typografické konvence,	1
1.3	Cílové publikum, návod ke čtení	1
1.4	Rozsah projektu	1
1.5	Odkazy	1
2.	Obecný popis	2
2.1	Kontext systému	2
2.2	Funkce produktu	2
2.3	Třídy uživatelů	2
2.4	Provozní prostředí	2
2.5	Omezení návrhu a implementace	2
2.6	Uživatelská dokumentace	2
2.7	Předpoklady a závislosti	2
3.	Funkce systému	3
3.1	Funkce systému 1	3
3.2	Funkce systému 2	3
3.3	Funkce systému 3	3
3.4	Funkce systému 4	4
4.	Požadavky na vnější rozhraní	4
4.1	Uživatelská rozhraní	4
4.2	Hardwarová rozhraní	4
4.3	Softwarová rozhraní	4
4.4	Komunikační rozhraní	5
5.	Další parametrické (mimofunkční) požadavky	5
5.1	Výkonnostní požadavky	5
5.2	Bezpečnostní požadavky	5
5.3	Kvalitativní parametry	5
6.	Ostatní požadavky	5


 
1.	Úvod
1.1	Předmět specifikace
Jedná se o jednoduchou počítačovou hru zpracovávanou v herním enginu Unity3D. Jde o 2D PvP hru pro 2 hráče. Hra mixuje prvky ze známé hry Pac-Man a Bomberman.
1.2	Typografické konvence, 
Priority jsou na základní mechaniku, tzn. Hráči se pohybují a hrají proti sobě, útočí na sebe a sbírají fragmenty. S ostatními prvky priorita klesá – například speciální předměty.
Gaučový hráč má podobný význam jako casual hráč. Jde především o oddychové hráče, kteří rádi hrají s přáteli.
1.3	Cílové publikum, návod ke čtení
Hra je společenská, tj. je směřovaná na hráče, kteří nehrají dlouhodobě, ale spíš odreagování pro společenské akce.
1.4	Rozsah projektu
Jedná se o 2D hru pro 2 hráče, která spojuje 2 herní legendy – Pac-Man a Bomberman. Účelem by mělo být zaujmout takové hráče, kteří rádi soupeří proti sobě a zároveň nechtějí nic jednoduchého jako jsou základní hry, ze kterých tento mix pochází, a chtěl by zkusit obě tyto mechaniky spojit dohromady se vším všudy. Hra se může rozhodně dále rozvíjet. Základním modelem je mód pro 2 hráče na lokálním počítači a s balíkem základních předmětů, které se ve hře budou nacházat. Do budoucna může přibýt například online multiplayer s více předměty.
1.5	Odkazy
GitHub: 
https://github.com/Frixs/BombThatPac

DesignDokument:
https://docs.google.com/document/d/1LE7ceogICU-gLJ2m1h3NxQTIIRmbZGeaMwu7qCDOrF0/edit?usp=sharing
 

2.	Obecný popis

2.1	Kontext systému
Hlavní myšlenkou zadavatele bylo vytvoření jednoduché hry, kde nás spojí se studenty FUD, kteří pro naší hru budou vytvářet grafiku. Samotný nápad hry je zcela nový a nijak nepřevzatý.
2.2	Funkce produktu
Vytvořit hru, která bude dostatečně zábavná, aby pojmula co nejširší publikum.

2.3	Třídy uživatelů
Hra je navržená pro tzv. „gaučové hráče“, kteří si hru mohou zapnout kdykoli s přáteli, třeba na návštěvě nebo jiných akcích.
Casual hráči, kteří zrovna nevědí co dělat a mají volnou chvilku.
2.4	Provozní prostředí
Celá hra je vyvíjená v herním enginu Unity3D a programovaná pomocí jazyku C#. Hra je primárně zaměřovaná na stolní počítače s operačním systémem Windows. Jelikož základní plán návrhu je pouze offline, tak není potřeba dalších potřebných specifikací, ovšem do budoucna je možné hru rozšířit o multiplayer a přidání na mobilní zařízení.
2.5	Omezení návrhu a implementace
Ve vývoji her jsme otevřeni své fantasii, ale naším hlavním omezením je momentálně čas a zkušenosti, kterých moc s vývojem nemáme.
2.6	Uživatelská dokumentace 
Nejedná se o projekt obřích rozměrů a vývoj se drží základní struktury, které Unity3D nabízí a proto se vygeneruje pouze kódová dokumentace. Ovšem součástí bude také Design dokument, který uvádí mechaniky hry.
2.7	Předpoklady a závislosti
Vývoj hry určitě mohou znepříjemnit, zpomalit či úplně zastavit následující možnosti:
Ukončení studia jednoho z členů týmu, nedodání požadované grafiky či správných mechanik dané hry, nemoc/nehoda nebo časové vytížení z ostatních předmětů.
3.	Funkce systému

3.1	Funkce systému 1
Základní mechaniky pohybu postaviček, pokládání bomb.
3.1.1	Popis a priorita
	Vysoká.
3.1.2	Události a odpovědi
	Postavička interaguje na uživatelské nastavení a pohybuje se dle něho a ovšem reaguje i na herní prostředí, dokáže pokládat bomby a tím škodit druhém hráči či ovlivnit prostředí.
3.1.3	Funkční požadavky
POŽADAVEK-1:	Vytvořené herní prostředí, kde se mohou hráči pohybovat.
3.2	Funkce systému 2
Generátor mapy.
3.1.1	Popis a priorita
	Nízká.
3.1.2	Události a odpovědi
	Díky tomuto generátoru by jsme byli schopni vygenerovat náhodnou herní plochu, kde je možné hrát. Ovšem postačí základní myšlenka, která je úzce spojena s příběhem.
3.1.3	Funkční požadavky
POŽADAVEK-1:	Vhodný algoritmus řešící problém.
POŽADAVEK-2:	Ošetření spousty podmínek pro možnou hratelnost na dané vygenerované ploše.
3.3	Funkce systému 3
Možnost volného obarvování postaviček.
3.1.1	Popis a priorita
	Střední.
3.1.2	Události a odpovědi
	Hráč může před započetím hry obarvit svoji postavičku dle jeho libosti nebo předvolených barev.
3.1.3	Funkční požadavky
POŽADAVEK-1:	Vhodně navržené textury postaviček.
POŽADAVEK-2:	O mnoho více animační práce.
3.4	Funkce systému 4
Funkčnost zásobníku a sbírání předmětů.
3.1.1	Popis a priorita
	Vysoká.
3.1.2	Události a odpovědi
	Hráč může sbírat po mapě speciální předměty, které se řadí do jeho zásobníku a následně je může používat.
3.1.3	Funkční požadavky
POŽADAVEK-1:	Funkce systému 1.
POŽADAVEK-2:	Navrhnutí předmětů a následná implementace.
POŽADAVEK-3:	Animace předmětů.
	

4.	Požadavky na vnější rozhraní
4.1	Uživatelská rozhraní
Jedná se o jednoduchou hru a to s sebou nepřináší ani nijak složité GUI, ale i tak je potřeba zpracovat dobře, tak aby bylo snadno použitelné a intuitivní. Při načtení hry je potřeba main screen, kde bude hlavní nabídka s možností hry, ukončení hry a nastavením.
Nastavení bude podporovat základy jako je například rozlišení či nastavení fullscreenu.
Při možnosti hry bude možnost si nadefinovat barvy své postavičky, tzn. bude potřeba udělat nějakou jednoduchou paletu a možnost obarvení části animované postavičky (není jisté zda bude implementováno).
V samotné hře bude potřeba udělat možnost rychlé nabídky při použití klávesy ESC a samotná hra bude pozastavena, kde bude možnost vypnutí rozehrané hry.
Hráči jinak budou moci nahlédnout do přiloženého náhledu zkratek, které jsou defaultně nastaveny pro ovládání (implementace změny zkratek není potvrzena).
Hráči budou mít základní ovládání hry pomocí 6-ti kláves – WASD pohyb F akce a R speciální akce.
4.2	Hardwarová rozhraní
Hra je zaměřená na stolní počítače s podporou systému Windows. Není zatím v plánu hru rozšiřovat na další platformy, ovšem hra by se dala snadno rozšířit na mobilní zařízení, protože samo Unity3D má dobrou podporu na této úrovni.
4.3	Softwarová rozhraní
Pro vývoj je použit herní engine Unity3D s verzí 2017.3. Jelikož se jedná o 2D hru, kde potřebujeme pracovat s terénem podobně jako v nějaké RPG záležitosti, tak pro lepší práci využívám volně dostupné skripty, které obohatí možností editace map, tzv. Tile Rules. Samotné unity je závislé na programovacím jazyce, ve kterém se píší mechaniky hry. Unity podporuje hned 3 jazyky, které můžeme použít a jedním z nich je C#, kterým jsem zvolil z důvodu největší použivatelnosti.
4.4	Komunikační rozhraní
Hra je navržená jako offline a není potřeba jakékoli vnější komunikace. Jedná se pouze o lokální instalaci.
5.	Další parametrické (mimofunkční) požadavky
5.1	Výkonnostní požadavky
Nejsou stanoveny žádné výkonnostní požadavky.
5.2	Bezpečnostní požadavky
Nejsou uvedeny žádné bezpečnostní požadavky.
5.3	Kvalitativní parametry
Celý projekt je udržován ve verzovacím systému a v cloudu Unity.
Kód by měl být řádně dokumentován a měl by dodržovat konvence programovacího jazyka C#.
Kód by měl být napsán co možno nejvíce obecně pro snadnou škálovatelnost a údržbu.
Cíl hry by měl být zabavit uživatele déle jak na pár minut a díky možnosti více hráčů by měl uživatele si hru zahrát znovu. 
6.	Ostatní požadavky
Hra by neměla porušovat smlouvu třetí strany, tj. žádné zvukové stopy, které nemají licenci ani jiné média.
Dodatek A: Slovníček
RPG = Hra na hrdiny.
PvP = Hráč versus Hráč.
Herní engine = Herní engine je nejzákladnější jádro hry, které navenek nabízí API pro komunikaci s ním.
Fullscreen = Možnost spuštění hry na celou obrazovku.
Main screen = Hlavní obrazovka, kde se ocitne hráč při spuštění hry.
Dodatek B: Analytické modely
-
Dodatek C: Seznam úkolů
Vytvoření základní grafiky.
Vytvoření sbíratelných fragmentů.
Vytvoření GameManagera.
Vytvoření GUI.
…
