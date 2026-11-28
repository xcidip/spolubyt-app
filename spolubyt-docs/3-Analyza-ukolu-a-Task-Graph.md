# Spolubyt – UI specifikace: analýza úkolů a uživatelské cíle

## 7. Analýza úkolů (Task Analysis)

### 7.1 Seznam úkolů (Task List)

V této části jsou jednotlivé uživatelské cíle rozděleny na konkrétní úkoly, které musí uživatel v aplikaci provést. Díky tomu lze lépe určit, jaké obrazovky, tlačítka, formuláře a další prvky bude potřeba při návrhu aplikace vytvořit.

#### UG1: Konfigurace domácnosti, pokojů a správa členů

- **T1.1:** Otevření stránky Nastavení bytu, kde se zobrazí základní informace o domácnosti a její členové.
- **T1.2:** Zadání nebo úprava informací o bytě, například názvu, výše nájmu a bankovního účtu.
- **T1.3:** Odeslání pozvánky novému spolubydlícímu (v prototypu simulované oznámení).
- **T1.4:** Přiřazení jednotlivých pokojů spolubydlícím a zadání jejich výměry v m².
- **T1.5:** Nastavení způsobu rozdělování nákladů, například rovným dílem nebo podle velikosti pokoje.

#### UG2: Evidence a automatické rozdělení nových výdajů

- **T2.1:** Otevření formuláře Nový výdaj pomocí příslušného tlačítka v aplikaci.
- **T2.2:** Vyplnění základních údajů o výdaji, jako je název, částka, datum a kategorie.
- **T2.3:** Výběr osoby, která daný nákup nebo platbu zaplatila.
- **T2.4:** Přiložení účtenky nebo faktury pomocí nahrání souboru či fotografie.
- **T2.5:** Výběr způsobu rozdělení výdaje mezi spolubydlící, například rovným dílem nebo podle m².
- **T2.6:** Výběr osob, kterých se daný výdaj týká.
- **T2.7:** Kontrola vypočítaných částek a následné uložení výdaje.

#### UG3: Prohlížení, filtrování a řazení finančních transakcí

- **T3.1:** Otevření stránky Výpis plateb a výdajů, kde se zobrazí všechny zaznamenané transakce.
- **T3.2:** Nastavení časového období, například konkrétního měsíce nebo roku.
- **T3.3:** Filtrování výdajů podle kategorií, například nájem, energie, drogerie, služby nebo opravy.
- **T3.4:** Vyhledávání transakcí podle osoby, která výdaj zaplatila, případně podle dlužníka.
- **T3.5:** Řazení jednotlivých položek podle data, částky nebo stavu platby.
- **T3.6:** Zrušení nastavených filtrů a návrat k celému přehledu transakcí.

#### UG4: Zobrazení detailu výdaje a kontrola dokladů

- **T4.1:** Otevření detailu konkrétního výdaje kliknutím na jeho řádek v seznamu.
- **T4.2:** Zobrazení rozdělení celkové částky mezi jednotlivé spolubydlící včetně použitého způsobu výpočtu.
- **T4.3:** Otevření přiložené účtenky nebo faktury ve větším náhledu.
- **T4.4:** Možnost stáhnout přiložený doklad ve formátu PDF nebo JPG.
- **T4.5:** Úprava nesprávně zadaného výdaje nebo jeho odstranění.

#### UG5: Přehled finanční bilance a vzájemných závazků

- **T5.1:** Zobrazení hlavních finančních informací na Dashboardu, například měsíčních výdajů, neuhrazených částek a blížících se termínů plateb.
- **T5.2:** Otevření stránky Vyrovnání a matice závazků.
- **T5.3:** Kontrola přehledu vzájemných dluhů, ze kterého je jasné, kdo komu a kolik peněz dluží.
- **T5.4:** Sledování barevných indikátorů, které rozlišují zaplacené, čekající a opožděné platby.

#### UG6: Generování a zobrazení platebního QR kódu (SPAYD)

- **T6.1:** Kliknutí na možnost „Zobrazit platební údaje / QR kód“ u konkrétního závazku.
- **T6.2:** Otevření okna s vygenerovaným SPAYD QR kódu.
- **T6.3:** Zobrazení a kontrola platebních údajů, jako je IBAN, částka, variabilní symbol a zpráva pro příjemce.
- **T6.4:** Zkopírování vybraných platebních údajů do schránky pomocí jednoho tlačítka.

#### UG7: Správa plateb a zasílání upomínek

- **T7.1:** Vyhledání spolubydlících, kteří ještě nezaplatili po stanoveném termínu.
- **T7.2:** Kliknutí na tlačítko „Odeslat upomínku“ u konkrétní osoby.
- **T7.3:** Spuštění upomínky jediným kliknutím (bez volby komunikačního kanálu).
- **T7.4:** Potvrzení odeslání upomínky v dialogovém okně.
- **T7.5:** Kontrola informace o tom, kdy byla upomínka odeslána a zda byla doručena.

#### UG8: Potvrzení a evidence přijatých plateb

- **T8.1:** Vyhledání příslušné neuhrazené platby po kontrole bankovního účtu.
- **T8.2:** Kliknutí na možnost „Označit jako zaplaceno“ v přehledu závazků.
- **T8.3:** Zadání data přijetí platby a případné doplnění poznámky.
- **T8.4:** Potvrzení změny v dialogovém okně.
- **T8.5:** Kontrola aktualizovaného stavu, kdy se platba označí jako uhrazená a přepočítá se celková bilance.

#### UG9: Zadávání a ukládání odečtů měřidel

- **T9.1:** Otevření modulu Energie a měřidla.
- **T9.2:** Kliknutí na tlačítko „Zadat nový odečet měřidla“.
- **T9.3:** Výběr měřidla, například elektroměr, plynoměr, teplá nebo studená voda.
- **T9.4:** Zobrazení posledního zaznamenaného stavu pro kontrolu správnosti nového odečtu.
- **T9.5:** Zadání aktuální hodnoty z měřidla a data odečtu.
- **T9.6:** Případné přiložení fotografie měřidla jako důkazu o zaznamenaném stavu.
- **T9.7:** Uložení nového odečtu do historie domácnosti.

#### UG10: Sledování spotřeby energií a prevence nedoplatků

- **T10.1:** Zobrazení grafů, které ukazují spotřebu jednotlivých energií v průběhu času.
- **T10.2:** Přepínání mezi jednotlivými médii grafu (elektřina, plyn, voda).
- **T10.3:** Porovnání skutečné spotřeby s nastavenými měsíčními zálohami.
- **T10.4:** Kontrola orientačního výpočtu, který upozorňuje na možný přeplatek nebo nedoplatek při ročním vyúčtování.
- **T10.5:** Zobrazení historie odečtů v tabulce včetně data, hodnoty, rozdílu a autora záznamu.

#### UG11: Společný nákupní seznam a košík

- **T11.1:** Otevření stránky Nákupní košík pomocí hlavní navigace nebo odkazu v bočním panelu.
- **T11.2:** Přidání nové položky do seznamu včetně názvu, odhadované ceny, počtu kusů a kategorie.
- **T11.3:** Změna množství jednotlivých položek pomocí tlačítek plus a minus s automatickým přepočítáním ceny.
- **T11.4:** Označení položky jako zakoupené a zaznamenání osoby, která nákup provedla.
- **T11.5:** Převod zakoupené položky nebo celého nákupního košíku do společných výdajů.
- **T11.6:** Odstranění jednotlivých položek nebo vymazání celého košíku po potvrzení akce.

#### UG12: Organizace úklidu a výměna směn

- **T12.1:** Otevření stránky Úklidové směny s přehledem rozdělení úklidu mezi čtyři části bytu (kuchyň, koupelna, chodba a odpadky).
- **T12.2:** Přepínání mezi jednotlivými týdny v harmonogramu.
- **T12.3:** Potvrzení dokončení vlastní úklidové směny pomocí příslušného tlačítka. Po potvrzení se zobrazí animace konfet a uloží se čas dokončení.
- **T12.4:** Správa úklidového rozvrhu v roli správce, včetně možnosti potvrdit nebo zrušit směnu ostatních členů.
- **T12.5:** Odeslání žádosti o výměnu směny s výběrem jiného spolubydlícího a možností přidat poznámku.
- **T12.6:** Přijetí nebo odmítnutí žádosti o výměnu směny druhým spolubydlícím.

### 7.2 Skupiny úkolů (Task Groups)

Pro lepší přehlednost jsou všechny výše uvedené úkoly rozděleny do dvou hlavních skupin. Toto rozdělení vychází z metodiky předmětu Interakční design a pomáhá odlišit, co aplikace uživateli pouze zobrazuje a co uživatel sám aktivně provádí.

Rozlišujeme tedy:

- **Vizuální zobrazení / Informace (View / Visual representation):** prvky a informace, které aplikace uživateli zobrazuje a pomocí kterých se může orientovat.
- **Uživatelské akce (User actions):** konkrétní činnosti, které uživatel provádí pomocí tlačítek, formulářů, filtrů nebo jiných interaktivních prvků.

Každá položka je zároveň přiřazena ke konkrétní stránce nebo komponentě aplikace.

#### Skupina A: Vizuální zobrazení / Informace (View / Visual representation)

| ID | Vizuální zobrazení / Informace (Co aplikace zobrazuje) | Podstránka / Komponenta | Vazba na cíl |
|---|---|---|---|
| V01 | Finanční dashboard: Zobrazení hlavních informací o financích domácnosti, jako jsou celkové měsíční výdaje, dluhy spolubydlících, termíny plateb a základní přehled energií. | Domovská stránka (Dashboard) | UG5 |
| V02 | Přehled plateb a výdajů: Tabulka se všemi zaznamenanými transakcemi včetně data, částky, kategorie a barevného označení stavu platby. | Výpis výdajů a plateb | UG3 |
| V03 | Filtry a řazení transakcí: Lišta, pomocí které lze filtrovat výdaje podle období, kategorie, plátce nebo stavu úhrady. Zobrazuje také aktivní filtry. | Výpis výdajů a plateb | UG3 |
| V04 | Detail výdaje a rozdělení částek: Zobrazení jednotlivých podílů spolubydlících a informace o tom, podle jakého pravidla byl výdaj rozpočítán. | Detail výdaje (Modal) | UG4 |
| V05 | Náhled účtenky nebo faktury: Zobrazení přiloženého dokladu ve větší velikosti včetně základních informací a možnosti stažení. | Detail výdaje (Modal) | UG4 |
| V06 | Matice finančních závazků: Přehled toho, kdo má zaplaceno, kdo dluží a jaké částky je potřeba mezi členy domácnosti vyrovnat. Jednotlivé stavy jsou barevně odlišené. | Vyrovnání a matice závazků | UG5 |
| V07 | Platební údaje a SPAYD QR kód: Zobrazení platebního QR kódu společně s částkou, číslem účtu, IBAN a variabilním symbolem. | Detail vyrovnání / SPAYD (Modal) | UG6 |
| V08 | Informace o odeslaných upomínkách: Zobrazení stavu upomínky, času jejího odeslání a informace o doručení. | Vyrovnání a matice závazků | UG7 |
| V09 | Přehled měřidel energií: Samostatné karty pro elektřinu, plyn, teplou a studenou vodu s posledním zaznamenaným stavem a datem odečtu. | Energie a odečty | UG9 |
| V10 | Grafy spotřeby a odhad vyúčtování: Grafické znázornění spotřeby energií v jednotlivých měsících a orientační informace o možném přeplatku nebo nedoplatku. | Energie a odečty | UG10 |
| V11 | Nastavení domácnosti: Přehled spolubydlících, přiřazených pokojů, jejich výměr, bankovního účtu a základních finančních parametrů bytu. | Nastavení bytu | UG1 |
| V12 | Formulářová okna: Modální formuláře, které slouží například pro zadání nového výdaje, odečtu měřidla nebo potvrzení přijaté platby. | Sdílené modální dialogy | UG2, UG8, UG9 |
| V13 | Společný nákupní košík: Seznam potřebných věcí s cenami, množstvím, mezisoučty a informací o tom, zda už byla položka zakoupena. | Společný nákupní košík | UG11 |
| V14 | Přehled úklidových směn: Týdenní rozpis úklidu jednotlivých částí bytu včetně odpovědných osob, stavu splnění a případných žádostí o výměnu. | Úklidové směny | UG12 |
| V15 | Potvrzovací dialog: Okno, které se zobrazí před provedením důležitých akcí, například smazáním výdaje, vymazáním košíku nebo resetováním dat. | Konfirmační dialog (Modal) | UG2, UG4, UG11 |

#### Skupina B: Uživatelské akce (User actions)

| ID | Uživatelská akce (Co uživatel provádí) | Podstránka / Komponenta | Vazba na cíl |
|---|---|---|---|
| A01 | Kliknutí na tlačítko „Nový výdaj“: Otevření formuláře pro zadání nové platby nebo společného nákupu. | Navigační lišta / Dashboard | UG2 |
| A02 | Vyplnění formuláře výdaje a nahrání dokladu: Zadání názvu, částky, kategorie, plátce a přiložení účtenky nebo faktury. | Formulář Nový výdaj (Modal) | UG2 |
| A03 | Výběr způsobu rozdělení výdaje: Zvolení možnosti rozdělení rovným dílem nebo podle výměry pokoje. Uživatel zároveň vybere osoby, kterých se výdaj týká. | Formulář Nový výdaj (Modal) | UG2 |
| A04 | Uložení nového výdaje: Kontrola vyplněných údajů a potvrzení formuláře. Po uložení se výdaj přidá do systému. | Formulář Nový výdaj (Modal) | UG2 |
| A05 | Používání filtrů transakcí: Výběr období, kategorie nebo plátce a případné zrušení nastavených filtrů. | Výpis výdajů a plateb | UG3 |
| A06 | Řazení seznamu plateb: Kliknutí na záhlaví tabulky a seřazení záznamů podle data, částky nebo dalších údajů. | Výpis výdajů a plateb | UG3 |
| A07 | Otevření detailu transakce: Kliknutí na konkrétní řádek výdaje a zobrazení jeho podrobností. | Výpis výdajů a plateb | UG4 |
| A08 | Zvětšení nebo stažení účtenky: Otevření přiloženého dokladu ve větším náhledu nebo jeho stažení do zařízení. | Detail výdaje (Modal) | UG4 |
| A09 | Zobrazení QR platby: Kliknutí na tlačítko „Zobrazit QR platbu“ u konkrétního závazku. | Vyrovnání a matice závazků | UG6 |
| A10 | Kopírování platebních údajů: Zkopírování čísla účtu, IBAN nebo variabilního symbolu pomocí ikony vedle příslušného údaje. | Detail vyrovnání / SPAYD (Modal) | UG6 |
| A11 | Odeslání upomínky: Kliknutí na tlačítko „Odeslat upomínku“ a spuštění upozornění pro spolubydlícího, který ještě nezaplatil. | Vyrovnání a matice závazků | UG7 |
| A12 | Označení platby jako zaplacené: Kliknutí na tlačítko „Označit jako zaplaceno“ u konkrétního závazku. | Vyrovnání a matice závazků | UG8 |
| A13 | Potvrzení přijetí platby: Zadání data přijetí peněz a potvrzení akce v dialogovém okně. | Konfirmace platby (Modal) | UG8 |
| A14 | Změna média v grafu energií: Výběr elektřiny, plynu nebo vody, za kterou chce uživatel zobrazit spotřebu. | Energie a odečty | UG10 |
| A15 | Otevření formuláře nového odečtu: Kliknutí na tlačítko „Zadat odečet měřidla“. | Energie a odečty | UG9 |
| A16 | Zadání a uložení stavu měřidla: Výběr typu měřidla, zadání aktuální hodnoty a potvrzení uložení odečtu. | Formulář odečtu (Modal) | UG9 |
| A17 | Úprava nastavení bytu: Změna údajů o bytě, výměry pokojů nebo informací o spolubydlících a následné uložení změn. | Nastavení bytu | UG1 |
| A18 | Změna množství položek v košíku: Použití tlačítek plus a minus pro úpravu počtu kusů a automatický přepočet ceny. | Společný nákupní košík | UG11 |
| A19 | Přidání nebo odebrání položky: Vyplnění formuláře pro novou položku nebo odstranění již existující položky z košíku. | Společný nákupní košík | UG11 |
| A20 | Převod položek do společných výdajů: Kliknutí na tlačítko pro převedení zakoupené položky nebo celého košíku do formuláře nového výdaje. | Společný nákupní košík | UG11 |
| A21 | Potvrzení dokončení úklidu: Označení vlastní směny jako splněné. Po potvrzení se zobrazí krátká animace konfet. | Úklidové směny | UG12 |
| A22 | Žádost o výměnu úklidové směny: Otevření formuláře, výběr jiného spolubydlícího a odeslání žádosti o výměnu. | Úklidové směny | UG12 |
| A23 | Vyřízení žádosti o výměnu: Přijetí nebo odmítnutí žádosti od jiného člena domácnosti. | Úklidové směny | UG12 |
| A24 | Přepínání uživatelské role: Výběr jiného uživatele v horní části aplikace, například pro kontrolu rozdílu mezi oprávněními správce a běžného člena. | Globální hlavička | UG1, UG8, UG12 |

### 7.3 Task Graph v Mermaid syntaxi

Následující diagram znázorňuje, jak jsou mezi sebou jednotlivé obrazovky a části aplikace propojené. Jeho hlavním účelem je ukázat, kudy se uživatel v aplikaci pohybuje a jaké akce může na jednotlivých stránkách provádět.

Obdélníky představují jednotlivé stránky nebo modální okna. Šipky znázorňují přechody, které vznikají po provedení konkrétní uživatelské akce.

```mermaid
graph TD
    %% Hlavní stránky aplikace
    DASH["Domovská stránka / Dashboard"]
    EXPENSES["Výpis výdajů a plateb"]
    EXP_DETAIL["Detail výdaje a účtenky (Modal)"]
    EXP_ADD["Formulář: Přidat výdaj (Modal)"]
    SETTLEMENT["Vyrovnání a matice závazků"]
    QR_MODAL["Platební předpis & SPAYD QR (Modal)"]
    CONFIRM_MODAL["Potvrzení přijetí platby (Modal)"]
    ENERGY["Modul energií a odečtů"]
    METER_ADD["Formulář: Zadat odečet (Modal)"]
    SETTINGS["Nastavení bytu a členů"]
    CART["Společný nákupní košík"]
    CLEANING["Úklidové směny a rotace"]
    CONFIRM_GENERIC["Konfirmační dialog (Modal)"]

    %% Navigace mezi hlavními stránkami
    DASH -->|"Klik na Výdaje"| EXPENSES
    DASH -->|"Klik na Vyrovnání"| SETTLEMENT
    DASH -->|"Klik na Energie"| ENERGY
    DASH -->|"Klik na Košík"| CART
    DASH -->|"Klik na Úklid"| CLEANING
    DASH -->|"Klik na Nastavení"| SETTINGS
    DASH -->|"Rychlá akce: Nový výdaj"| EXP_ADD

    %% Výpis výdajů
    EXPENSES -->|"Kliknutí na Nový výdaj"| EXP_ADD
    EXPENSES -->|"Použití filtrů a řazení"| EXPENSES
    EXPENSES -->|"Kliknutí na konkrétní výdaj"| EXP_DETAIL

    %% Formulář a detail výdaje
    EXP_ADD -->|"Vyplnění údajů, nahrání účtenky a uložení"| EXPENSES
    EXP_ADD -->|"Storno / Zavření okna"| EXPENSES
    EXP_DETAIL -->|"Zvětšení nebo stažení účtenky"| EXP_DETAIL
    EXP_DETAIL -->|"Smazání výdaje"| CONFIRM_GENERIC
    EXP_DETAIL -->|"Zavření detailu"| EXPENSES

    %% Vyrovnání a platby
    SETTLEMENT -->|"Zobrazit QR kód"| QR_MODAL
    SETTLEMENT -->|"Odeslat upomínku"| SETTLEMENT
    SETTLEMENT -->|"Označit jako zaplaceno"| CONFIRM_MODAL

    %% Platební modální okna
    QR_MODAL -->|"Kopírování údajů a zavření"| SETTLEMENT
    CONFIRM_MODAL -->|"Potvrzení přijetí platby"| SETTLEMENT
    CONFIRM_MODAL -->|"Storno"| SETTLEMENT

    %% Energie a odečty
    ENERGY -->|"Změna období grafu"| ENERGY
    ENERGY -->|"Zadat nový odečet"| METER_ADD
    METER_ADD -->|"Zadání hodnoty a uložení"| ENERGY
    METER_ADD -->|"Storno"| ENERGY

    %% Nákupní košík
    CART -->|"Přidání / změna počtu položek (+/-)"| CART
    CART -->|"Označení položky jako koupené"| CART
    CART -->|"Převod do společných výdajů"| EXP_ADD
    CART -->|"Vysypání košíku"| CONFIRM_GENERIC

    %% Úklidové směny
    CLEANING -->|"Přepnutí týdne"| CLEANING
    CLEANING -->|"Potvrzení dokončení směny"| CLEANING
    CLEANING -->|"Žádost o výměnu směny"| CLEANING

    %% Nastavení bytu
    SETTINGS -->|"Úprava pokojů, členů a parametrů"| SETTINGS
    SETTINGS -->|"Reset výchozích dat"| CONFIRM_GENERIC

    %% Obecný potvrzovací dialog
    CONFIRM_GENERIC -->|"Potvrzení operace"| DASH
    CONFIRM_GENERIC -->|"Storno / Esc"| DASH
```

Z diagramu je vidět, že hlavním výchozím bodem aplikace je Dashboard, ze kterého se uživatel dostává do jednotlivých modulů. Některé akce, například filtrování výdajů nebo potvrzení úklidu, probíhají přímo na aktuální stránce. Jiné naopak otevřou samostatné modální okno, ve kterém uživatel provede potřebné kroky.

Důležité je také propojení nákupního košíku s modulem výdajů. Díky tomu nemusí uživatel zakoupené položky znovu ručně zadávat, ale může je převést přímo do společných nákladů domácnosti.

## 8. Definice uživatelských cílů

### 8.1 Seznam uživatelských cílů (User Goals)

Uživatelské cíle aplikace Spolubyt vycházejí především z potřeb primární persony, tedy Tomáše Beránka, který v bytě zastává roli správce a odpovídá za většinu finančních i organizačních záležitostí. Cíle popisují, čeho chce uživatel pomocí aplikace dosáhnout a jaké činnosti by pro něj měly být co nejjednodušší.

Aplikace se zaměřuje hlavně na správu společných výdajů, jejich rozdělování mezi spolubydlící, kontrolu plateb, sledování spotřeby energií a organizaci běžného fungování domácnosti.

| Kód cíle | Název cíle | Popis záměru uživatele |
|---|---|---|
| UG1 | Konfigurace domácnosti, pokojů a správa členů | Uživatel chce mít možnost nastavit základní informace o bytě, například výši nájmu, zálohy na energie nebo bankovní účet. Zároveň potřebuje přidat spolubydlící, přiřadit jim jednotlivé pokoje a zadat jejich výměru v m², aby bylo možné správně rozdělovat náklady. |
| UG2 | Evidence a automatické rozdělení nových výdajů | Uživatel chce jednoduše přidat nový společný výdaj, například nákup drogerie nebo platbu za služby. K výdaji může přiložit účtenku či fakturu a následně zvolit způsob rozpočítání mezi spolubydlící. |
| UG3 | Prohlížení, filtrování a řazení finančních transakcí | Uživatel potřebuje mít přehled o všech zaznamenaných platbách a výdajích. Chce je vyhledávat podle data, kategorie, osoby nebo stavu úhrady, aby nemusel zdlouhavě procházet celý seznam. |
| UG4 | Zobrazení detailu výdaje a kontrola dokladů | Uživatel chce po otevření konkrétního výdaje vidět, jak byla částka rozdělena mezi jednotlivé členy domácnosti. Součástí je také možnost zobrazit přiloženou účtenku, stáhnout ji nebo zkontrolovat informace o daném záznamu. |
| UG5 | Přehled finanční bilance a vzájemných závazků | Uživatel chce na jednom místě vidět celkový stav financí v bytě. Potřebuje rychle zjistit, kdo už zaplatil, kdo ještě dluží a jaké částky je potřeba mezi spolubydlícími vyrovnat. |
| UG6 | Generování a zobrazení platebního QR kódu (SPAYD) | Uživatel chce mít možnost vytvořit platební QR kód pro konkrétní částku. Spolubydlící si ho jednoduše načtou v mobilním bankovnictví a nemusí ručně přepisovat číslo účtu ani další platební údaje. |
| UG7 | Správa plateb a zasílání upomínek | Uživatel chce mít možnost upozornit spolubydlící, kteří ještě neposlali peníze. Upomínky by měly být odesílány automaticky nebo jedním kliknutím, aby nemusel každého zvlášť kontaktovat. |
| UG8 | Potvrzení a evidence přijatých plateb | Uživatel chce po obdržení peněz jednoduše označit příslušný závazek jako zaplacený. Tím se aktualizuje přehled plateb a celková finanční bilance domácnosti. |
| UG9 | Zadávání a ukládání odečtů měřidel | Uživatel chce pravidelně zaznamenávat stavy elektroměru, plynoměru a vodoměrů. Všechny odečty by měly být uložené v historii, aby bylo možné sledovat vývoj spotřeby. |
| UG10 | Sledování spotřeby energií a prevence nedoplatků | Uživatel chce pomocí grafů sledovat spotřebu jednotlivých energií a porovnávat ji s předchozími měsíci nebo roky. Díky tomu může včas zjistit, jestli nastavené zálohy odpovídají skutečné spotřebě. |
| UG11 | Společný nákupní seznam a košík | Uživatel chce vytvořit společný seznam věcí, které v bytě chybí. Spolubydlící mohou přidávat položky, měnit jejich množství a označovat, co už nakoupili. Zakoupené položky lze následně převést přímo do společných výdajů. |
| UG12 | Organizace úklidu a výměna směn | Uživatel chce mít přehledný rozpis úklidu jednotlivých částí bytu. Každý spolubydlící může potvrdit splnění své směny a v případě potřeby požádat někoho jiného o výměnu. Správce má navíc možnost spravovat celý rozvrh. |

### 8.2 Matice provázanosti: Cíle, akce a zobrazení

V poslední části je vytvořena přehledová matice, která propojuje jednotlivé uživatelské cíle s konkrétními prvky rozhraní a akcemi. Díky tomu lze jednoduše zkontrolovat, jestli má každý definovaný cíl v aplikaci odpovídající obrazovku a potřebné funkce.

Matice zároveň slouží jako podklad pro další fázi návrhu aplikace, především pro tvorbu Use Cases a následný návrh jednotlivých obrazovek.

| User Goal (Cíl) | Hlavní zobrazení (View) | Důležité uživatelské akce (Actions) | Výsledný stav systému |
|---|---|---|---|
| UG1: Konfigurace domácnosti | V11 Nastavení bytu a členů | A17 Úprava parametrů, pokojů a členů domácnosti | Uložené nastavení bytu, které se používá při dalších výpočtech nákladů. |
| UG2: Zadání nového výdaje | V12 Formulář nového výdaje | A01, A02, A03, A04 Vyplnění údajů, výběr způsobu rozdělení a uložení | Nový výdaj je uložený a jeho částky jsou rozdělené mezi příslušné členy. |
| UG3: Prohlížení a filtrování výdajů | V02 Přehled transakcí, V03 Filtry | A05 Filtrování a A06 Řazení | Uživatel vidí pouze transakce, které odpovídají jeho zvoleným filtrům. |
| UG4: Detail výdaje a kontrola dokladu | V04 Rozdělení nákladů, V05 Náhled účtenky | A07 Otevření detailu a A08 Zvětšení nebo stažení dokladu | Uživatel si může ověřit správnost výdaje i přiloženého dokladu. |
| UG5: Přehled finanční bilance | V01 Dashboard, V06 Matice závazků | Prohlížení celkových financí a stavů jednotlivých plateb | Uživatel má přehled o finanční situaci domácnosti a vzájemných dluzích. |
| UG6: Vytvoření QR platby | V07 Platební předpis SPAYD | A09 Zobrazení QR kódu a A10 Kopírování platebních údajů | Platební údaje jsou připravené k použití v mobilním bankovnictví. |
| UG7: Odesílání upomínek | V08 Informace o upomínkách | A11 Odeslání upozornění dlužníkovi | Spolubydlící obdrží upozornění na neuhrazenou platbu. |
| UG8: Potvrzení přijaté platby | V06 Matice finančních závazků | A12, A13 Označení a potvrzení platby | Závazek je označen jako uhrazený a finanční přehled se aktualizuje. |
| UG9: Záznam odečtů měřidel | V09 Přehled měřidel | A15, A16 Zadání a uložení nového odečtu | Nový stav měřidla je uložený v historii domácnosti. |
| UG10: Sledování spotřeby energií | V10 Grafy spotřeby a predikce | A14 Přepnutí média v grafu | Uživatel může sledovat spotřebu a orientačně vyhodnotit budoucí vyúčtování. |
| UG11: Společný nákupní košík | V13 Přehled nákupního košíku | A18 Změna množství, A19 Přidání a odebrání položek, A20 Převod do výdajů | Nákupní seznam je aktualizovaný a zakoupené položky lze jednoduše převést do společných nákladů. |
| UG12: Organizace úklidových směn | V14 Týdenní rozvrh úklidu | A21 Potvrzení úklidu, A22 Žádost o výměnu a A23 Vyřízení žádosti | Úklidová směna je potvrzená nebo úspěšně vyměněná mezi spolubydlícími. |