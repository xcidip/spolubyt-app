# Spolubyt – UI specifikace: případy užití a scénáře

## 9. Případy užití (Use Cases) a scénáře

### UC-01: Nastavení domácnosti, pokojů a správa členů

Přiřazeno cíli: UG1

#### Use Case – pohled uživatele

- Uživatel očekává, že bude mít na jednom místě přehled o nastavení bytu, pokojích a všech spolubydlících.
- Uživatel očekává možnost zadat velikost jednotlivých pokojů v metrech čtverečních, aby se podle nich mohly spravedlivě rozdělovat společné náklady.
- Uživatel očekává, že se podíly jednotlivých členů automaticky upraví podle velikosti jejich pokojů a počtu lidí v domácnosti.
- Uživatel očekává možnost pozvat nového spolubydlícího do domácnosti (v prototypu simulovaná pozvánka).
- Uživatel požaduje možnost nastavit údaje o bankovním účtu správce a výši pravidelných záloh, které se budou používat při vytváření plateb.

#### Scénář – pohled systému

- Systém zobrazí přehled nastavení bytu, seznam spolubydlících, jejich pokoje a základní finanční údaje.
- Systém umožní upravit název domácnosti, výši nájmu a bankovní údaje pro platby.
- Systém umožní přiřadit jednotlivé členy k pokojům a zadat jejich plochu v m².
- Pokud uživatel upraví výměru pokoje, systém ověří, že zadaná plocha není záporná, a přepočítá podíly členů.
- Pokud uživatel uloží změny, systém přepočítá podíly jednotlivých členů podle celkové plochy a uloží nové nastavení.

### UC-02: Přidání nového výdaje a rozdělení nákladů

Přiřazeno cíli: UG2

#### Use Case – pohled uživatele

- Uživatel očekává jednoduchý způsob, jak zadat nový společný výdaj, ať už se jedná o jednorázový nákup nebo pravidelnou platbu.
- Uživatel očekává možnost přiložit účtenku nebo fakturu, aby bylo možné výdaj později dohledat.
- Uživatel očekává, že se částka automaticky rozdělí mezi spolubydlící podle zvoleného způsobu výpočtu.
- Uživatel očekává možnost vybrat, kteří členové se na konkrétním výdaji budou podílet.
- Uživatel požaduje možnost zvolit způsob rozdělení nákladů, například rovným dílem nebo podle velikosti pokojů, a určit osobu, která výdaj zaplatila.

#### Scénář – pohled systému

- Systém zobrazí formulář pro zadání nového výdaje, ve kterém bude automaticky nastaveno aktuální datum a rozdělení částky rovným dílem.
- Systém umožní zadat název výdaje, částku, kategorii, plátce a přiložit účtenku ve formátu PDF, JPG nebo PNG.
- Systém nabídne možnosti rozdělení výdaje rovným dílem nebo podle plochy pokoje a umožní vybrat zúčastněné spolubydlící.
- Pokud uživatel změní způsob rozdělení nebo počet zúčastněných osob, systém automaticky přepočítá jednotlivé částky a zkontroluje, zda jejich součet odpovídá celkovému výdaji.
- Pokud uživatel výdaj uloží, systém zkontroluje vyplněné údaje, uloží záznam a aktualizuje finanční bilanci domácnosti.

### UC-03: Přehled, filtrování a řazení výdajů

Přiřazeno cíli: UG3

#### Use Case – pohled uživatele

- Uživatel očekává přehledný seznam všech výdajů a plateb domácnosti seřazených podle data.
- Uživatel očekává možnost rychle vyhledat konkrétní výdaje podle zvolených parametrů.
- Uživatel očekává, že bude vidět, které filtry jsou právě aktivní, a že je bude moct jednoduše zrušit.
- Uživatel očekává jasné označení, jestli je platba uhrazená, po splatnosti nebo čeká na potvrzení.
- Uživatel požaduje možnost filtrovat výdaje podle měsíce, kategorie, plátce a stavu platby a také je řadit podle data, částky nebo názvu.

#### Scénář – pohled systému

- Systém zobrazí tabulku výdajů obsahující datum, název, kategorii, plátce, částku a stav platby.
- Systém umožní filtrovat výdaje podle měsíce a roku, kategorie, konkrétního spolubydlícího a stavu úhrady.
- Pokud uživatel změní filtr, systém upraví zobrazené záznamy a aktualizuje celkovou částku podle aktuálního výběru.
- Pokud uživatel zvolí řazení podle data, částky nebo názvu, systém seřadí výdaje podle vybraného údaje vzestupně nebo sestupně.
- Pokud uživatel zruší všechny filtry, systém zobrazí kompletní historii výdajů v původním pořadí podle data.

### UC-04: Detail výdaje a kontrola účtenky

Přiřazeno cíli: UG4

#### Use Case – pohled uživatele

- Uživatel očekává, že po otevření výdaje uvidí všechny jeho podrobnosti včetně rozdělení částky mezi jednotlivé spolubydlící.
- Uživatel očekává možnost zobrazit přiloženou účtenku nebo fakturu v dostatečné kvalitě pro její kontrolu.
- Uživatel očekává přehledné rozdělení detailu výdaje na účtenku, seznam položek a historii změn.
- Uživatel očekává, že bude vidět, kdo výdaj vytvořil a kdy byl naposledy upraven.
- Uživatel požaduje možnost stáhnout původní doklad a v případě chyby výdaj odstranit, pokud má k této akci oprávnění.

#### Scénář – pohled systému

- Systém zobrazí detail výdaje s jeho názvem, částkou, datem, kategorií, plátcem, použitým způsobem rozdělení a jednotlivými podíly spolubydlících.
- Systém nabídne sekce pro zobrazení účtenky, nakoupených položek a historie změn výdaje.
- Pokud uživatel zvětší přiložený doklad, systém jej zobrazí přes celou obrazovku a umožní přiblížení.
- Pokud uživatel zvolí stažení dokladu, systém uloží originální soubor do zařízení uživatele.
- Pokud oprávněný uživatel požádá o odstranění výdaje, systém zobrazí potvrzovací dialog a po potvrzení výdaj odstraní a přepočítá finanční bilanci domácnosti.

### UC-05: Přehled financí a vzájemných dluhů

Přiřazeno cíli: UG5

#### Use Case – pohled uživatele

- Uživatel očekává celkový přehled o financích domácnosti, včetně výdajů, dluhů a aktuálního stavu plateb.
- Uživatel očekává, že z přehledu bude jasné, kdo komu dluží a kdo má naopak přeplatek.
- Uživatel očekává upozornění na blížící se termíny důležitých plateb, například nájmu nebo záloh na energie.
- Uživatel očekává, že jednotlivé platební stavy budou odlišené barvami, aby se v nich snadno orientoval.
- Uživatel požaduje zobrazení celkové bilance domácnosti, dluhů po splatnosti, měsíčních výdajů a počtu dní do další platby nájmu.

#### Scénář – pohled systému

- Systém zobrazí hlavní přehled financí domácnosti s celkovými měsíčními výdaji, dlužnými částkami a počtem dní do splatnosti nájmu.
- Systém zobrazí přehled vzájemných dluhů mezi spolubydlícími, ze kterého bude jasné, kdo komu dluží.
- Systém rozliší platební stavy pomocí barev, například zelenou pro vyrovnané platby, oranžovou pro blížící se splatnost a červenou pro platby po termínu.
- Systém umožní přepnout mezi celkovým přehledem domácnosti a přehledem financí přihlášeného uživatele.
- Pokud se přidá nový výdaj nebo se potvrdí platba, systém aktualizuje celkovou bilanci a přehled dluhů.

### UC-06: Vytvoření platebního předpisu a QR platby

Přiřazeno cíli: UG6

#### Use Case – pohled uživatele

- Uživatel očekává, že bude moct jednoduše vytvořit QR kód pro zaplacení svého dluhu.
- Uživatel očekává, že QR kód bude obsahovat správnou částku, číslo účtu, variabilní symbol a zprávu pro příjemce.
- Uživatel očekává, že díky QR platbě nebude muset údaje zadávat ručně a sníží se riziko chyby.
- Uživatel očekává možnost zobrazit QR kód na počítači i mobilu.
- Uživatel požaduje možnost zkopírovat číslo účtu, IBAN a variabilní symbol.

#### Scénář – pohled systému

- Systém zobrazí okno s platebními údaji a vygenerovaným QR kódem ve formátu SPAYD.
- Systém vytvoří QR kód podle bankovního účtu příjemce, dlužné částky, variabilního symbolu a zprávy pro příjemce.
- Systém zobrazí číslo účtu, IBAN, kód banky, částku v Kč, variabilní symbol a zprávu pro příjemce.
- Systém umožní zkopírovat jednotlivé platební údaje a zobrazí potvrzení o jejich zkopírování.
- Pokud uživatel zavře platební okno, systém zobrazí zpět přehled vzájemných dluhů.

### UC-07: Upomínky nezaplacených plateb

Přiřazeno cíli: UG7

#### Use Case – pohled uživatele

- Uživatel očekává, že aplikace bude pomáhat s připomínáním nezaplacených dluhů bez nutnosti řešit vše osobně.
- Uživatel očekává, že upomínka bude obsahovat dlužnou částku, termín splatnosti a odkaz na možnost zaplacení.
- Uživatel očekává přehled předchozích upomínek, aby se stejnému spolubydlícímu neposílaly zbytečně často.
- Uživatel očekává, že upomínky budou dostupné pouze u plateb, které jsou skutečně po splatnosti.
- Uživatel požaduje možnost odeslat upomínku jediným kliknutím a následně vidět potvrzení o odeslání.

#### Scénář – pohled systému

- Systém vyhledá nezaplacené závazky, jejichž datum splatnosti již uplynulo, a nabídne možnost odeslat upomínku.
- Systém odešle upomínku bez volby komunikačního kanálu a zobrazí potvrzení o odeslání.
- Pokud uživatel potvrdí odeslání, systém odešle zprávu s dlužnou částkou, termínem splatnosti a odkazem na platební QR kód.
- Systém uloží datum a čas odeslání upomínky a zobrazí tuto informaci u příslušného dluhu.
- Systém uloží čas poslední upomínky, aby bylo možné dohledat, kdy byla odeslána.

### UC-08: Potvrzení a kontrola přijatých plateb

Přiřazeno cíli: UG8

#### Use Case – pohled uživatele

- Uživatel očekává jednoduchý způsob, jak potvrdit, že platba od spolubydlícího dorazila na účet.
- Uživatel očekává, že se po potvrzení platby okamžitě aktualizuje jeho dluh i celková bilance domácnosti.
- Uživatel očekává možnost zobrazit historii již potvrzených plateb.
- Uživatel očekává, že aplikace zabrání opakovanému potvrzení stejné platby.
- Uživatel požaduje možnost zadat datum přijetí platby, doplnit poznámku a potvrdit změnu stavu na uhrazeno.

#### Scénář – pohled systému

- Systém zobrazí u nezaplacených závazků možnost potvrdit přijetí platby.
- Systém zobrazí potvrzovací okno s jménem plátce, částkou, variabilním symbolem, datem přijetí a volitelnou poznámkou.
- Systém ověří, že zadané datum přijetí platby není v budoucnosti.
- Pokud uživatel potvrdí přijetí platby, systém označí závazek jako uhrazený, aktualizuje dluh člena a přepočítá celkovou bilanci domácnosti.
- Systém odešle spolubydlícímu oznámení o potvrzení přijaté platby.

### UC-09: Zapisování a historie odečtů energií

Přiřazeno cíli: UG9

#### Use Case – pohled uživatele

- Uživatel očekává jednoduchý způsob zapisování aktuálních stavů měřidel v bytě.
- Uživatel očekává, že při zadávání nového odečtu uvidí i předchozí hodnotu, aby ji mohl snadno porovnat.
- Uživatel očekává kontrolu zadaných hodnot, která pomůže odhalit překlepy nebo špatně zadané údaje.
- Uživatel očekává uchování všech starších odečtů pro případnou kontrolu spotřeby nebo vyúčtování.
- Uživatel požaduje možnost vybrat druh měřidla, zadat jeho stav a datum odečtu.

#### Scénář – pohled systému

- Systém zobrazí přehled měřidel pro elektřinu, plyn, studenou a teplou vodu včetně posledního stavu a data odečtu.
- Systém zobrazí formulář pro nový odečet a nabídne předchozí hodnotu vybraného měřidla.
- Systém umožní zadat aktuální stav a datum odečtu.
- Pokud uživatel zadá nižší hodnotu než při předchozím odečtu, systém zobrazí upozornění a nedovolí záznam uložit.
- Pokud uživatel uloží správný odečet, systém ho zapíše do historie, vypočítá spotřebu za dané období a aktualizuje přehledy.

### UC-10: Sledování spotřeby energií a odhad nedoplatků

Přiřazeno cíli: UG10

#### Use Case – pohled uživatele

- Uživatel očekává grafický přehled spotřeby energií za jednotlivé měsíce a možnost porovnávat různé období.
- Uživatel očekává odhad ročních nákladů na energie a porovnání s pravidelnými zálohami.
- Uživatel očekává upozornění, pokud aktuální spotřeba naznačuje, že na konci roku může vzniknout nedoplatek.
- Uživatel očekává přehlednou historii odečtů, kterou si může sám zkontrolovat.
- Uživatel požaduje možnost přepínat mezi zobrazením spotřeby pro jednotlivá média (elektřina, plyn, voda).

#### Scénář – pohled systému

- Systém zobrazí grafy spotřeby jednotlivých energií za vybrané období.
- Systém zobrazí porovnání nastavených záloh se skutečnou spotřebou a odhad vývoje nákladů.
- Pokud systém vyhodnotí, že spotřeba může vést k nedoplatku, zobrazí upozornění s odhadovanou částkou.
- Pokud uživatel přepne médium, systém aktualizuje graf spotřeby pro zvolené médium.

### UC-11: Společný nákupní seznam a košík

Přiřazeno cíli: UG11

#### Use Case – pohled uživatele

- Uživatel očekává společný nákupní seznam, do kterého mohou všichni spolubydlící přidávat věci, které v bytě chybí.
- Uživatel očekává, že při změně množství se automaticky přepočítá cena položky i celková cena nákupu.
- Uživatel očekává jasné rozlišení mezi položkami, které je ještě potřeba koupit, a těmi, které už byly zakoupeny.
- Uživatel očekává možnost převést zakoupené položky rovnou do společných výdajů bez opětovného zadávání.
- Uživatel požaduje možnost upravovat množství pomocí tlačítek plus a minus a také vymazat celý košík po potvrzení.

#### Scénář – pohled systému

- Systém zobrazí seznam položek košíku s názvem, kategorií, počtem kusů, cenou za kus, celkovou cenou a jménem osoby, která položku přidala.
- Systém umožní přidávat nové položky a zkontroluje, že množství je větší než nula a cena není záporná.
- Pokud uživatel změní počet kusů, systém přepočítá cenu položky i celkovou cenu košíku.
- Pokud uživatel označí položku jako zakoupenou, systém ji vizuálně označí, zobrazí čas nákupu a umožní její převod do výdajů.
- Pokud uživatel převede zakoupené položky do výdajů, systém otevře formulář s předvyplněným názvem, kategorií, částkou a seznamem položek.
- Pokud uživatel zvolí vymazání celého košíku, systém zobrazí potvrzení a po jeho potvrzení všechny položky odstraní.

### UC-12: Úklidový rozvrh a výměna směn

Přiřazeno cíli: UG12

#### Use Case – pohled uživatele

- Uživatel očekává spravedlivě rozdělený týdenní úklidový rozvrh pro čtyři hlavní části bytu – kuchyň, koupelnu, chodbu a odpadky.
- Uživatel očekává přehled konkrétních úkolů pro jednotlivé zóny a možnost zobrazit úklid na jiné týdny.
- Uživatel očekává vizuální potvrzení po dokončení své úklidové směny, například animaci konfet.
- Uživatel očekává možnost domluvit si výměnu úklidu s jiným spolubydlícím, pokud se mu daný termín nehodí.
- Uživatel požaduje, aby běžný člen mohl potvrdit pouze vlastní úklid, zatímco správce bude mít možnost spravovat a potvrzovat všechny směny.

#### Scénář – pohled systému

- Systém zobrazí týdenní rozpis úklidu rozdělený do čtyř zón, včetně jmen členů, seznamu úkolů a stavu jejich splnění.
- Systém zobrazí informace o oprávněních přihlášeného uživatele a rozliší práva správce a běžného člena.
- Pokud uživatel potvrdí dokončení své směny, systém zaznamená datum a čas, označí směnu jako dokončenou, aktualizuje přehled a zobrazí oslavnou animaci.
- Pokud se běžný člen pokusí potvrdit úklid někoho jiného, systém akci zamítne a umožní pouze odeslat připomínku.
- Pokud uživatel požádá o výměnu směny, systém vytvoří žádost a zobrazí ji druhému spolubydlícímu s možností schválení nebo zamítnutí.
- Pokud druhý spolubydlící výměnu schválí, systém upraví rozdělení úklidových směn a uloží změnu do historie.