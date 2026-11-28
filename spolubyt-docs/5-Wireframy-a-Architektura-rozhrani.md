# Spolubyt – UI specifikace: wireframy a architektura rozhraní

## 10. Wireframe

V této části je navržen základní vzhled aplikace Spolubyt pomocí low-fidelity wireframů. Jedná se o jednoduché návrhy obrazovek, které ukazují, jak budou jednotlivé části aplikace rozmístěné a jaké funkce budou obsahovat.

Wireframy jsou vytvořené bez finálních barev, obrázků a grafických efektů. Hlavním cílem je navrhnout přehledné rozložení prvků, aby uživatel snadno našel potřebné informace a mohl s aplikací pohodlně pracovat.

Aplikace je navržena primárně pro desktop, ale její rozložení by mělo být přizpůsobitelné i menším obrazovkám. Návrh počítá s využitím prostředí Tauri pro desktopovou aplikaci a webové rozhraní.

### Základní rozložení aplikace

Většina obrazovek bude využívat stejné základní rozložení, aby se uživatel nemusel pokaždé orientovat v jiném prostředí.

- **Boční navigace:** Obsahuje odkazy na hlavní části aplikace, jako je přehled, výdaje, vyrovnání, energie, košík, úklid a nastavení. V dolní části je zobrazena verze prototypu.
- **Horní lišta:** Zobrazuje název aplikace, aktuální byt, název otevřeného modulu a stav synchronizace. Je zde také možnost přepínat testovací uživatele a rychle přidat nový výdaj.
- **Hlavní obsah:** Zabírá největší část obrazovky a mění se podle otevřeného modulu. Může obsahovat tabulky, formuláře, grafy, přehledové karty nebo seznamy.
- **Stav synchronizace:** V horní liště je zobrazen stav ukládání dat (LocalStorage), verze prototypu je uvedena v boční navigaci.
- **Modální okna:** Používají se například při přidávání výdajů, potvrzování plateb nebo úpravě údajů. Díky nim nemusí uživatel opouštět aktuální obrazovku.

### 10.1 Domovská stránka / Přehled (DASH)

Domovská stránka slouží jako hlavní přehled o dění v bytě. Uživatel zde po přihlášení uvidí důležité informace o financích, aktuálních dluzích, posledních výdajích a stavu energií.

#### Rozložení jednotlivých částí

- **Horní lišta:** Název aplikace, výběr bytu, informace o synchronizaci, přepnutí uživatele a tlačítko pro přidání nového výdaje.
- **Boční menu:** Obsahuje navigaci mezi všemi hlavními moduly aplikace.
- **Souhrnné karty:** Zobrazují celkové výdaje za aktuální měsíc, částku, kterou ostatní spolubydlící dluží, a počet dní do splatnosti nájmu.
- **Přehled dluhů:** Seznam spolubydlících a jejich aktuálních závazků. U každého bude možné zobrazit detail, vytvořit QR platbu nebo odeslat upomínku.
- **Poslední výdaje:** Tabulka několika posledních transakcí s datem, názvem, plátcem a částkou.
- **Informace o energiích:** Zobrazení posledních odečtů, termínu dalšího odečtu a aktuálního čerpání záloh.
- **Oznámení:** Informace o důležitých událostech, například blížících se platbách nebo potvrzeném úklidu.

#### Návrh rozložení

[obrazek: wireframe dashboardu]

#### Informační hierarchie

- **Nejdůležitější:** Celkové výdaje, dluhy spolubydlících, termín nájmu a tlačítko pro zadání nového výdaje.
- **Důležité:** Seznam dluhů a posledních transakcí.
- **Doplňující informace:** Odečty energií, oznámení a stav synchronizace.

Dashboard by měl být navržen tak, aby uživatel hned po otevření aplikace viděl, jestli je vše zaplacené, kdo ještě dluží a co je potřeba v nejbližší době řešit.

### 10.2 Výpis výdajů a plateb (EXPENSES)

Tato obrazovka slouží k prohlížení všech zaznamenaných výdajů v domácnosti. Uživatel zde může kontrolovat starší transakce, vyhledávat konkrétní položky a filtrovat výdaje podle různých kritérií.

#### Rozložení jednotlivých částí

- **Horní část:** Název stránky, informace o počtu zobrazených výdajů, tlačítko pro přidání nového výdaje a export dat do CSV.
- **Filtry:** Výběr měsíce, kategorie, plátce a stavu platby.
- **Vyhledávání:** Textové pole pro hledání konkrétního výdaje podle názvu.
- **Tabulka výdajů:** Obsahuje datum, název, kategorii, plátce, celkovou částku, vlastní podíl, doklad, stav platby a možnost otevřít detail.
- **Seznam:** Všechny vyfiltrované výdaje jsou zobrazeny najednou, bez stránkování.

#### Návrh rozložení

Tabulka bude umístěna v hlavní části obrazovky pod filtry. Jednotlivé sloupce budou zarovnány tak, aby se v nich dobře četly názvy i finanční částky. U každého výdaje bude dostupná možnost otevřít jeho detail.

#### Informační hierarchie

- **Nejdůležitější:** Název výdaje, celková částka, vlastní podíl a stav platby.
- **Důležité:** Filtry, vyhledávání a možnost přidat nový výdaj.
- **Doplňující informace:** Doklad, řazení, export a stránkování.

Obrazovka by měla umožnit rychlé vyhledání konkrétní platby bez nutnosti procházet celou historii.

### 10.3 Detail výdaje a účtenky (EXP_DETAIL)

Detail výdaje se otevře po výběru konkrétní transakce. Zobrazí všechny důležité údaje o nákupu, rozdělení částky mezi spolubydlící a případný přiložený doklad.

#### Rozložení jednotlivých částí

- **Hlavička okna:** Název výdaje, datum a tlačítko pro zavření.
- **Levý panel:** Základní informace o výdaji, jako je plátce, kategorie, celková částka a způsob rozdělení nákladů.
- **Tabulka podílů:** Seznam spolubydlících, jejich podíly, stav zaplacení a datum úhrady.
- **Auditní informace:** Kdo výdaj vytvořil a kdy byl záznam naposledy upraven.
- **Pravý panel:** Náhled účtenky nebo jiného přiloženého dokladu.
- **Akce s dokladem:** Možnost zvětšit doklad a stáhnout jeho originální soubor.
- **Spodní část:** Tlačítka pro úpravu, odstranění a zavření detailu.

#### Návrh rozložení

Detail bude řešen jako větší modální okno rozdělené na dvě části. Na levé straně budou informace o výdaji a jeho rozdělení, na pravé straně bude náhled účtenky. Při zvětšení dokladu se otevře samostatný náhled přes celou obrazovku.

#### Informační hierarchie

- **Nejdůležitější:** Celková částka a informace o tom, kdo zaplatil a kdo ještě dluží.
- **Důležité:** Náhled dokladu, možnost úpravy výdaje a jeho zavření.
- **Doplňující informace:** Auditní záznamy a možnost odstranění transakce.

U odstranění výdaje bude vždy nutné zobrazit potvrzení, aby nedošlo k jeho smazání omylem.

### 10.4 Formulář pro přidání výdaje (EXP_ADD)

Tento formulář slouží k zadání nového společného výdaje. Je navržen tak, aby bylo možné vyplnit potřebné údaje rychle a bez zbytečně složitého postupu.

#### Rozložení jednotlivých částí

- **Hlavička:** Název formuláře „Zaevidovat nový výdaj domácnosti“ a tlačítko pro zavření.
- **Základní údaje:** Pole pro název výdaje, částku, datum, kategorii a výběr plátce.
- **Přiložení dokladu:** Oblast pro nahrání účtenky nebo faktury. Podporované formáty budou PDF, JPG a PNG. Po nahrání bude soubor zobrazen v seznamu s možností odebrání.
- **Rozdělení nákladů:** Výběr způsobu rozpočítání mezi spolubydlící, rovným dílem nebo podle velikosti pokoje.
- **Výběr členů:** Seznam spolubydlících, kteří se budou na výdaji podílet.
- **Kontrola částek:** Přehled jednotlivých podílů a kontrola, zda jejich součet odpovídá zadanému výdaji.
- **Spodní část formuláře:** Tlačítko pro zrušení a hlavní tlačítko pro uložení výdaje.

#### Návrh rozložení

Formulář bude umístěn do modálního okna a rozdělen do několika přehledných sekcí. Uživatel bude nejprve zadávat základní údaje o výdaji, následně vybere plátce a způsob rozdělení nákladů. V dolní části bude zobrazen souhrn částek, aby bylo možné před uložením zkontrolovat správnost rozpočítání.

#### Informační hierarchie

- **Nejdůležitější:** Název výdaje, částka, plátce, rozdělení nákladů a tlačítko uložení.
- **Důležité:** Kategorie, datum, výběr zúčastněných osob a přiložení dokladu.
- **Doplňující informace:** Kontrolní součet a možnost zrušení formuláře.