# Spolubyt – UI specifikace

## 1. Úvodní stránka

- **Název projektu:** Spolubyt
- **Autor:** [Jméno autora]
- **Předmět:** Interakce člověk a počítač (EIE61E)
- **Datum:** 28. 11. 2026

## 2. Motivace

V posledních letech se bydlení ve větších městech, jako jsou Praha, Brno nebo Ostrava, stává pro studenty a mladé pracující stále dražší. Právě proto čím dál více lidí volí společné bydlení, kdy si jeden byt pronajímá několik lidí najednou a společně se dělí o náklady.

V takovém bytě většinou bydlí 3 až 6 lidí, kteří musí řešit nejen placení nájmu, ale také internet, energie, vodu, úklid nebo společné nákupy. Na první pohled se může zdát, že jde o jednoduchou věc, ale v praxi často vznikají problémy s tím, kdo už zaplatil, kdo ještě dluží a kolik má vlastně každý přispět.

Většina lidí dnes tyto věci řeší například přes Excel, Google tabulky, skupinový chat nebo obyčejné poznámky. Tyto způsoby ale nejsou vždy úplně přehledné a snadno se v nich může stát chyba. Člověk navíc často nemá jasný přehled o tom, kolik peněz ostatní poslali a kolik ještě chybí.

Existují sice aplikace jako Splitwise nebo Tricount, které slouží k rozdělování společných výdajů, ale nejsou úplně přizpůsobené dlouhodobému společnému bydlení v České republice. Chybí jim například podpora českých QR plateb, pravidelného placení nájmu nebo evidence spotřeby energií.

Dalším problémem je situace, kdy má nájemní smlouvu uzavřenou pouze jeden člověk z celé domácnosti. Ten potom musí hlídat, jestli mu ostatní spolubydlící posílají peníze včas. Pokud někdo nezaplatí, může se snadno stát, že všechny náklady musí dočasně zaplatit ze svého.

Právě z těchto důvodů vznikl nápad na aplikaci Spolubyt. Jejím hlavním cílem je usnadnit společné bydlení a mít všechny důležité informace na jednom místě. Uživatelé díky ní budou mít přehled o společných výdajích, platbách, energiích i dalších povinnostech v bytě. Zároveň by měla pomoci předcházet zbytečným nedorozuměním a hádkám kvůli penězům.

## 3. Business požadavky

### 3.1 Funkční požadavky

#### Evidence a rozdělování společných výdajů

Aplikace umožní zadávat různé výdaje spojené s bydlením, například nájem, internet, elektřinu, vodu nebo společné nákupy. Tyto částky se následně automaticky rozdělí mezi jednotlivé spolubydlící. Uživatel si bude moct vybrat, jestli se náklady rozdělí rovným dílem, nebo podle velikosti pokojů.

#### Vytváření českých QR plateb

Pro každou platbu aplikace automaticky vytvoří QR kód, který bude možné jednoduše naskenovat v mobilní bankovní aplikaci. QR kód bude odpovídat českému standardu SPAYD a bude obsahovat potřebné údaje, jako je číslo účtu, částka a variabilní symbol. Díky tomu nebude nutné platební údaje pokaždé ručně opisovat.

#### Přehled plateb a dluhů

Uživatelé budou mít k dispozici přehled všech společných plateb a budou moct jednoduše zjistit, kdo už zaplatil a kdo ještě ne. U každé platby bude vidět její stav, například zaplaceno, čeká na potvrzení nebo po splatnosti. Aplikace také umožní posílat upozornění těm, kteří na svou platbu zapomněli.

#### Evidence spotřeby energií

Součástí aplikace bude také možnost zapisovat stavy vodoměrů, elektroměrů a plynoměrů. Uživatelé tak budou mít historii spotřeby a budou moct porovnávat, kolik energií se spotřebovalo v jednotlivých měsících nebo letech. Na základě těchto údajů aplikace orientačně vypočítá, jestli domácnosti hrozí nedoplatek, nebo naopak přeplatek.

#### Přílohy účtenek a faktur

K jednotlivým výdajům bude možné přiložit doklad – účtenku ze společného nákupu, fakturu za energie nebo potvrzení o nájmu. Doklad bude uložen u daného výdaje (PDF, JPG nebo PNG) a všichni členové domácnosti si ho budou moct kdykoliv otevřít a ověřit si tak jednotlivé výdaje.

#### Společný nákupní seznam

Uživatelé budou moct společně vytvářet a upravovat nákupní seznam. Bude možné přidávat jednotlivé položky, měnit jejich množství a zadávat přibližné ceny. Aplikace bude automaticky počítat celkovou cenu nákupu. Po zakoupení bude možné položky označit jako hotové a jejich cenu jednoduše přidat mezi společné výdaje domácnosti.

#### Rozpis úklidu

V aplikaci bude také přehledný rozpis úklidu, který rozdělí povinnosti mezi jednotlivé členy domácnosti. Úklid bude rozdělený do čtyř hlavních částí: kuchyň, koupelna, chodba a odpadky včetně společných prostor. Každý uživatel bude moct potvrdit, že svůj úkol splnil. Pokud se spolubydlící budou chtít v úklidu vystřídat, budou si moct jednoduše požádat o výměnu směny. Správce bytu bude mít možnost upravovat celý rozpis, zatímco běžní členové budou moct potvrzovat pouze své vlastní úkoly.

### 3.2 Nefunkční požadavky

#### Rychlost aplikace

Aplikace by měla reagovat co nejrychleji, aby její používání bylo pohodlné. Běžné operace, jako je zobrazení plateb, filtrování výdajů nebo přepočítání částek, by neměly trvat déle než 1 sekundu. Při komunikaci se serverem by odezva neměla překročit 2,5 sekundy při běžném internetovém připojení.

#### Dostupnost aplikace

Aplikace by měla být dostupná nepřetržitě, ideálně s dostupností alespoň 99,5 % času. Zároveň by měla umožňovat základní používání i bez připojení k internetu. Uživatel tak bude moct například zobrazovat uložené informace nebo zadávat nové údaje, které se synchronizují po opětovném připojení.

#### Bezpečnost a ochrana osobních údajů

Důležitou součástí aplikace bude bezpečnost uživatelských a finančních údajů. Komunikace mezi aplikaci a serverem bude šifrovaná pomocí protokolu TLS 1.3. Při ukládání osobních údajů bude potřeba dodržovat pravidla GDPR. Hesla uživatelů se nebudou ukládat v původní podobě, ale budou bezpečně zahashována pomocí algoritmu Argon2id nebo bcrypt.

#### Přihlašování a uživatelské role

Do aplikace se budou uživatelé přihlašovat pomocí zabezpečeného přihlášení využívajícího JWT tokeny. Jednotliví uživatelé budou mít také různá oprávnění podle své role v domácnosti.

- **Správce domácnosti (hlavní nájemce):** Bude moct založit domácnost, přidávat a odebírat členy, nastavovat způsob rozdělování výdajů a potvrzovat přijaté platby.
- **Člen domácnosti:** Bude moct zadávat vlastní výdaje, zapisovat stavy měřidel a zobrazovat nebo vytvářet platební příkazy.

## 4. Prohlášení o produktu (Product Statement)

Spolubyt je aplikace pro počítače i mobilní zařízení, která má lidem ve společném bydlení usnadnit správu peněz, nákladů na bydlení a dalších každodenních povinností. Aplikace bude vytvořena pomocí frameworku Tauri a jejím hlavním cílem je mít všechny důležité informace o společné domácnosti přehledně na jednom místě.

### 4.1 Dlouhodobý cíl

Dlouhodobým cílem projektu je vytvořit aplikaci, která se během následujících tří let stane jedním z hlavních nástrojů pro správu společného bydlení v České republice a na Slovensku.

Do budoucna by bylo možné aplikaci rozšířit například o propojení s bankovními účty pomocí PSD2 nebo o napojení na dodavatele energií. Díky tomu by se mohly některé procesy ještě více zautomatizovat. V případě úspěchu by bylo možné aplikaci nabídnout také v dalších evropských zemích.

### 4.2 Účel aplikace

Hlavním účelem aplikace Spolubyt je zjednodušit každodenní fungování lidí, kteří spolu sdílí jeden byt. Cílem je především omezit zbytečné dohady ohledně peněz, zpřehlednit společné výdaje a usnadit rozdělování nákladů.

Každý člen domácnosti by měl mít jasnou představu o tom, kolik má zaplatit, za co platí a do kdy musí částku uhradit. Díky tomu by mělo být společné bydlení jednodušší a přehlednější pro všechny zúčastněné.

### 4.3 Cílová skupina

Aplikace je určena především lidem, kteří žijí ve společném pronajatém bytě a chtějí mít lepší přehled o společných financích.

- **Hlavní cílová skupina:** Vysokoškolští studenti a čerství absolventi ve věku přibližně 19–27 let. Tito lidé často sdílí byt s dalšími studenty, protože samostatné bydlení je pro ně finančně náročné. Ocení hlavně jednoduché ovládání, rychlý přehled výdajů a možnost platit pomocí QR kódů.
- **Vedlejší cílová skupina:** Mladí pracující lidé ve věku přibližně 25–34 let, kteří dlouhodobě bydlí se spolubydlícími. Pro tuto skupinu je důležité především přesné rozdělování nákladů, přehled o spotřebě energií a možnost ukládání důležitých dokumentů.

### 4.4 Hlavní výhody a odlišnosti aplikace

Spolubyt by se od ostatních podobných aplikací měl odlišovat hlavně tím, že bude zaměřený přímo na potřeby lidí žijících ve společném bytě.

- **Přizpůsobení českému prostředí:** Aplikace bude podporovat české QR platby ve formátu SPAYD a bude počítat také s běžným způsobem placení záloh za elektřinu, plyn a vodu.
- **Různé možnosti rozdělování nákladů:** Výdaje nebude nutné vždy rozdělovat rovným dílem. Bude možné zohlednit například velikost jednotlivých pokojů, což se hodí u nájmu i dalších společných nákladů.
- **Moderní technologie:** Aplikace bude postavená na frameworku Tauri, který umožňuje vytvářet aplikace pro více platforem. Výhodou je především nižší náročnost na výkon počítače a spotřebu paměti oproti některým jiným řešením, například Electronu. Aplikace bude také počítat s možností používání bez internetu.

## 5. Limitace

Protože se jedná o semestrální práci v rámci studia na ČZU, je potřeba počítat s určitými technickými omezeními. Cílem není vytvořit kompletní komerční aplikaci, ale především funkční prototyp, na kterém bude možné ukázat hlavní funkce a otestovat jeho použitelnost.

### 5.1 Zaměření na uživatelské rozhraní (Frontend)

Hlavní část práce bude zaměřena na vytvoření klientské aplikace a jejího uživatelského rozhraní. Pro vývoj bude použit framework Tauri, který kombinuje aplikační jádro napsané v jazyce Rust s webovými technologiemi. Samotné rozhraní bude vytvořeno pomocí Vue 3 s využitím Composition API a Tailwind CSS.

### 5.2 Použití testovacích dat místo skutečného backendu

V rámci projektu nebude vytvářena plnohodnotná databáze ani produkční server. Aplikace pracuje bez síťové komunikace – veškerá data se ukládají lokálně v zařízení pomocí LocalStorage. Díky tomu bude možné aplikaci otestovat i bez vytváření složité serverové infrastruktury.

### 5.3 Bez přímého propojení s bankami

Aplikace bude umět vytvářet QR kódy pro české bankovní platby, ale nebude přímo propojena s bankami ani s žádnou skutečnou platební bránou. Nebude tedy možné odesílat platby přímo z aplikace. Uživatel si QR kód naskenuje ve své bankovní aplikaci a samotné zaplacení následně správce domácnosti ručně potvrdí.

### 5.4 Ruční zadávání údajů z měřidel

U evidence spotřeby energií nebude využíváno automatické rozpoznávání údajů z fotografií měřidel pomocí OCR nebo umělé inteligence. Uživatel bude muset aktuální stav elektroměru, vodoměru nebo plynoměru zadat ručně. Aplikace následně zkontroluje, jestli zadaná hodnota dává smysl a jestli odpovídá očekávanému formátu.

## 6. Definice person

Pro návrh aplikace Spolubyt jsme si vytvořili tři různé typy uživatelů, takzvané persony. Každá z nich představuje trochu jiného člověka s odlišnými potřebami, zvyklostmi a očekáváním od aplikace.

Cílem je lépe si představit, kdo bude aplikaci používat, k čemu ji bude potřebovat a jak by pro něj mělo být její ovládání co nejjednodušší.

Rozdělili jsme je do tří skupin:

- **Persona A – Hlavní uživatel:** Člověk, pro kterého je aplikace primárně určená. Spravuje společné bydlení a využívá většinu funkcí aplikace.
- **Persona B – Doplňkový uživatel:** Běžný spolubydlící, který aplikaci používá hlavně pro kontrolu svých plateb, placení a další jednoduché úkony. Nevyužívá všechny funkce.
- **Persona C – Negativní persona (AntiPersona):** Člověk, pro kterého aplikace není určená a její funkce by pro něj nedávaly příliš smysl. Pomáhá nám určit, na koho se při vývoji naopak nemusíme zaměřovat.

### 6.1 Persona A: Hlavní uživatel

> „Chci mít všechny výdaje za byt přehledně na jednom místě a hlavně nechci každý měsíc nahánět kamarády, aby mi poslali peníze na nájem.“

| Atribut | Hodnota |
|---|---|
| Typ persony | Persona A – Hlavní uživatel (hlavní nájemce) |
| Celé jméno | Bc. Tomáš Beránek |
| Věk | 24 let |
| Pohlaví | Muž |
| Bydliště | Praha 6 – Dejvice (pronajatý byt 4+1, Thákurova 12, 4 spolubydlící) |
| Technologický profil | Pokročilý uživatel (MacBook, iPhone, internetové bankovnictví a cloudové služby) |

#### Koníčky a zájmy

- **Organizování studentských akcí:** Tomáš se zapojuje do studentského spolku na ČZU, kde pomáhá s organizací různých akcí. Má na starosti také rozpočty, nákupy a kontrolu výdajů. Díky tomu je zvyklý pracovat s penězi a mít ve věcech pořádek.
- **Deskové hry:** Ve volném čase rád hraje strategické deskové hry, například Brass: Birmingham nebo Terraforming Mars. Baví ho plánování a přemýšlení nad tím, jak co nejlépe využít dostupné prostředky.
- **Chytrá domácnost:** Zajímá se o moderní technologie a rád zkouší různé chytré zásuvky a zařízení, pomocí kterých může sledovat spotřebu elektřiny. Záleží mu na tom, aby domácnost zbytečně neplýtvala energiemi.

#### Typický den

- **7:30–8:15:** Tomáš vstává ve svém bytě v Dejvicích. U ranní kávy si na notebooku kontroluje bankovní účet a ověřuje, jestli mu spolubydlící poslali peníze na nájem a energie. Celkové měsíční náklady na byt jsou přibližně 36 600 Kč, z toho 28 000 Kč tvoří nájem a 8 600 Kč zálohy na energie.
- **8:30–16:30:** Dopoledne chodí na přednášky navazujícího studia informatiky na PEF ČZU a odpoledne pracuje na částečný úvazek jako juniorní datový analytik.
- **17:30–18:30:** Cestou domů se zastaví v DM drogerii a nakoupí věci, které jsou potřeba pro celý byt. Jde například o tablety do myčky, prací prášek nebo čisticí prostředky. Celý nákup vyjde na 1 240 Kč a seznam položek měl předem připravený ve společném nákupním seznamu.
- **20:00–20:30:** Na konci měsíce zkontroluje stav vodoměrů a elektroměru a následně otevře aplikaci Spolubyt na notebooku. Zapíše nové hodnoty měřidel, přidá účtenku za nákup, zkontroluje úklidové směny a podívá se na celkové výdaje. Nakonec vytvoří přehled plateb a rozešle ostatním spolubydlícím upozornění s QR kódy pro zaplacení.

#### Krátká historie

Tomáš vystudoval bakalářský obor aplikovaná informatika na PEF ČZU a nyní pokračuje v navazujícím studiu. Byt v Dejvicích si před dvěma lety pronajal společně s kamarády. Protože majitel požadoval pouze jednoho hlavního nájemce, vzal tuto odpovědnost na sebe.

Nájemní smlouva i smlouvy s dodavateli energií jsou vedené na jeho jméno. To znamená, že musí hlídat, jestli ostatní posílají peníze včas. Tomáš je technicky zdatný a rád používá digitální nástroje, které mu šetří čas. Naopak nemá rád nepřehledné tabulky v Excelu, ve kterých se snadno udělá chyba.

#### Co chce v aplikaci dělat (Goals)

- **UG-A1 – Správa domácnosti:** Chce si jednoduše vytvořit byt, přidat ostatní spolubydlící a přiřadit jim jednotlivé pokoje. Zároveň potřebuje nastavit, jak se budou rozdělovat náklady. Například nájem podle velikosti pokojů a energie nebo drogerie rovným dílem.
- **UG-A2 – Přehled všech výdajů:** Potřebuje zadávat pravidelné platby, jako je nájem a internet, ale také jednorázové výdaje, například nákup drogerie nebo opravu vybavení. U jednotlivých výdajů chce mít možnost přidat také účtenku.
- **UG-A3 – Kontrola plateb:** Chce na jednom místě vidět, kdo už zaplatil a kdo ještě dluží. Důležitý je pro něj také celkový přehled o tom, kolik peněz domácnost utratila.
- **UG-A4 – Sledování energií:** Chce pravidelně zapisovat stavy elektroměru, plynoměru a vodoměrů. Zároveň chce sledovat, jak se spotřeba mění v průběhu roku, a včas zjistit, jestli domácnosti nehrozí vysoký nedoplatek.
- **UG-A5 – Jednodušší připomínání plateb:** Nechce ostatním neustále psát, aby mu poslali peníze. Ocenil by automatické připomínky a QR kódy, díky kterým bude moct každý jednoduše zaplatit.

#### Co mu vadí a čeho se obává (Pain points)

- **Finanční odpovědnost:** Pokud někdo ze spolubydlících nezaplatí včas, musí Tomáš často chybějící peníze zaplatit ze svého. Nechce se dostat do situace, kdy kvůli někomu jinému nebude schopný zaplatit nájem nebo energie.
- **Neustálé připomínání plateb:** Vadí mu, že musí kamarádům opakovaně připomínat, aby poslali peníze. Nechce být v bytě za člověka, který pořád řeší jen peníze.
- **Nepřehledné účtenky a výdaje:** Často se stává, že někdo koupí něco společného, ale účtenka se ztratí nebo ostatní neví, kdo nákup zaplatil. Problémy vznikají také při ročním vyúčtování energií, kdy se těžko dohledává, kolik kdo spotřeboval.

#### Proč je Persona A hlavním uživatelem?

Tomáš je člověk, který má na starosti většinu organizačních a finančních záležitostí v bytě. Proto bude aplikaci používat nejčastěji a bude potřebovat prakticky všechny její hlavní funkce.

Je důležité, aby měl rychlý přístup k výdajům, platbám, měřidlům i nastavení domácnosti. Pokud by mu aplikace nedokázala usnadnit správu bytu, pravděpodobně by ji vůbec nezačal používat a zůstal by u dosavadního způsobu organizace.

### 6.2 Persona B: Doplňkový / občasný uživatel

> „Chci hlavně vědět, kolik mám zaplatit, jednoduše naskenovat QR kód a dál to neřešit. Nechci trávit čas prohlížením tabulek a grafů.“

| Atribut | Hodnota |
|---|---|
| Typ persony | Persona B – Doplňkový uživatel (běžný spolubydlící) |
| Celé jméno | Eliška Malá |
| Věk | 21 let |
| Pohlaví | Žena |
| Bydliště | Praha 6 – Dejvice (pokoj 2 s balkónem, 20 m², 26,7 % plochy bytu) |
| Technologický profil | Běžný uživatel mobilních technologií (iPhone, Instagram, TikTok a mobilní bankovnictví Air Bank) |

#### Koníčky a zájmy

- **Vaření a společné nákupy:** Eliška ráda vaří pro své kamarády a ostatní spolubydlící. Často nakupuje suroviny na farmářských trzích nebo v supermarketu. Nemá ale ráda počítání jednotlivých položek a rozdělování účtenek mezi ostatní.
- **Cestování a výlety:** Skoro každý druhý víkend odjíždí z Prahy, například na hory nebo za rodiči na Moravu. Proto jí záleží na tom, aby se při rozdělování nákladů zohlednilo, když není delší dobu doma.
- **Digitální ilustrace a sociální sítě:** Ve volném čase se věnuje digitální tvorbě a sociálním sítím. Má ráda hezký a jednoduchý design. U aplikací preferuje přehledné obrazovky, větší tlačítka a minimum zbytečného textu.

#### Typický den

- **8:00–9:00:** Eliška vstává a připravuje se do školy. Společné prostory bytu bere hlavně jako místo, kde se potkává s ostatními. Nechce po ránu řešit účty ani jiné organizační věci.
- **9:30–16:00:** Má přednášky a semináře na Fakultě sociálních věd Univerzity Karlovy, kde studuje mediální studia. Během dne používá hlavně svůj mobilní telefon.
- **16:30–17:00:** Cestou ze školy se zastaví v obchodě a koupí například toaletní papír a kapsle na praní za 290 Kč. Tyto položky byly předem přidané do společného nákupního seznamu, takže je po nákupu jednoduše označí jako zakoupené.
- **Začátek měsíce:** Na mobil jí přijde upozornění z aplikace Spolubyt, že má zaplatit svůj podíl na nájmu a službách za daný měsíc. Otevře aplikaci, kde vidí výslednou částku a QR kód. Ten načte ve své bankovní aplikaci Air Bank, platbu potvrdí pomocí Face ID a má hotovo. Poté ještě otevře rozpis úklidu a potvrdí, že splnila svou týdenní směnu, která zahrnuje koupelnu a kuchyňskou linku.

#### Krátká historie

Eliška pochází z Olomouce a v Praze studuje třetím rokem. Před současným bydlením měla nepříjemnou zkušenost se spolubydlením na kolejích, kde často vznikaly hádky kvůli nepořádku a společným penězům. Proto si současného bydlení s kamarády v Dejvicích váží.

K technologiím přistupuje hlavně prakticky. Nezajímá ji, jak aplikace funguje po technické stránce, ale chce, aby jí co nejvíce usnadnila život. Pokud je nějaká aplikace zbytečně složitá, raději ji přestane používat. Excel prakticky nepoužívá a podobným tabulkám se raději vyhýbá.

#### Co chce v aplikaci dělat (Goals)

- **UG-B1 – Rychlý přehled plateb:** Chce hned po otevření aplikace vidět, kolik má zaplatit. Nepotřebuje procházet všechny jednotlivé výdaje a zajímá ji hlavně konečná částka.
- **UG-B2 – Jednoduché placení:** Chce zaplatit pomocí QR kódu přímo ve své bankovní aplikaci. Ideálně tak, aby nemusela ručně opisovat číslo účtu, částku ani variabilní symbol. Celý proces by měl zabrat maximálně 15 sekund.
- **UG-B3 – Zadávání společných nákupů:** Chce jednoduše přidat nákup pro celý byt, například vyfotit účtenku a zadat celkovou částku. Ocenila by, kdyby se její výdaje automaticky započítaly do celkového vyúčtování.
- **UG-B4 – Úklid a nepřítomnost:** Pokud ví, že bude o víkendu pryč, chce mít možnost jednoduše požádat někoho jiného o výměnu úklidové směny.

#### Co jí vadí a čeho se obává (Pain points)

- **Složitost aplikace:** Pokud by musela vyplňovat dlouhé formuláře, zadávat údaje z měřidel nebo procházet složité grafy, aplikaci by pravděpodobně přestala používat. Chce hlavně jednoduché a rychlé ovládání.
- **Nespravedlivé rozdělování nákladů:** Vadí jí představa, že platí stejně jako ostatní, i když je například polovinu měsíce mimo byt. Chce, aby se při výpočtu zohlednila její nepřítomnost.
- **Ztracené účtenky:** Občas koupí něco pro celý byt, ale účtenku následně ztratí. Pak je složité ostatním dokázat, kolik za nákup zaplatila, a peníze se jí nemusí vrátit.

#### Proč je Persona B doplňkovým uživatelem?

Eliška není člověk, který by měl na starosti správu celého bytu. Aplikaci bude používat spíše příležitostně, přibližně 2–3krát za měsíc, většinou kvůli kontrole plateb, nákupům nebo potvrzení úklidu.

I přesto je pro aplikaci velmi důležitá. Pokud by bylo její ovládání příliš složité, ostatní spolubydlící by nemuseli chtít aplikaci používat. Proto musí být i základní funkce, jako je zobrazení částky, zaplacení pomocí QR kódu nebo potvrzení úklidu, co nejjednodušší a rychlé.

### 6.3 Persona C: Negativní persona (AntiPersona)

> „Potřebuji systém, ve kterém budu spravovat všechny své byty, vést účetnictví, kontrolovat nájemníky a řešit případné neplatiče. Chci mít všechno pod kontrolou.“

| Atribut | Hodnota |
|---|---|
| Typ persony | Persona C – Negativní persona (pronajímatel / realitní investor) |
| Celé jméno | Ing. Vladimír Král |
| Věk | 57 let |
| Pohlaví | Muž |
| Povolání | Realitní investor a soukromý pronajímatel |
| Technologický profil | Spíše konzervativní uživatel (stolní počítač s Windows 10, MS Excel a účetní program Pohoda) |

#### Koníčky a zájmy

- **Investování do nemovitostí:** Vladimír se zajímá o realitní trh, sleduje ceny bytů a přemýšlí nad tím, jak co nejlépe zhodnotit své investice. Nemovitosti vnímá především jako způsob, jak vydělávat peníze.
- **Právo a smlouvy:** Rád si hlídá právní stránku svého podnikání. Zajímá se o nájemní smlouvy, zákony a možnosti, jak řešit problémy s nájemníky. Věří hlavně písemným dohodám a jasně stanoveným pravidlům.
- **Restaurování starožitností:** Ve volném čase rád opravuje staré mechanické předměty. Má rád pořádek, přesnost a jasně daná pravidla. Nemá příliš pochopení pro neformální dohody a společné rozhodování.

#### Typický den

- **7:00–9:00:** Ráno v kanceláři kontroluje firemní účty a ověřuje, jestli mu nájemníci poslali všechny nájmy včas.
- **10:00–14:00:** Má schůzky s právníky, řeší technický stav svých nemovitostí, revize plynových kotlů a případné problémy s nájemníky.
- **15:00–18:00:** Věnuje se fakturám, účetnictví a kontrole výdajů spojených s pronájmem svých bytů.
- **Pohled na společné bydlení:** Když komunikuje s Tomášem, který je hlavním nájemcem bytu v Dejvicích, zajímá ho především to, jestli je nájem zaplacený včas. To, jak si studenti mezi sebou rozdělují náklady, ho nezajímá. Jeho postoj je jednoduchý: „Mě nezajímá, kolik dní tam kdo bydlel nebo kdo koupil prostředek na nádobí. Smlouvu máte podepsanou vy, takže mi do desátého pošlete 28 000 Kč. Jak si to mezi sebou rozdělíte, je vaše věc.“

#### Krátká historie

Vladimír vystudoval pozemní stavitelství na ČVUT. Po roce 1989 podnikal ve stavebnictví a později začal investovat do nemovitostí v Praze, které dnes pronajímá.

Při práci používá hlavně účetní program Pohoda a vlastní tabulky v Excelu, ve kterých má přehled o svých nemovitostech a příjmech. Moderním mobilním aplikacím příliš nedůvěřuje. Má pocit, že pro správu nemovitostí je důležitější klasické účetnictví a právně platné dokumenty než jednoduché mobilní nástroje.

#### Co by od aplikace požadoval, ale co do ní nechceme přidávat

- **Správa nemovitostí:** Chtěl by mít možnost evidovat všechny své byty, kontrolovat technický stav budov, plánovat opravy a sledovat termíny různých revizí.
- **Účetnictví a daně:** Očekával by možnost vést podvojné účetnictví, počítat daňové odpisy nemovitostí, připravovat daňová přiznání podle § 9 zákona o daních z příjmů a vystavovat daňové doklady.
- **Právní dokumenty a vymáhání dluhů:** Chtěl by vytvářet nájemní smlouvy, upomínky, předžalobní výzvy a automaticky počítat smluvní pokuty za pozdní platby.
- **Kontrola nájemníků:** Ocenil by propojení s chytrými zámky nebo kamerovým systémem, pomocí kterého by mohl kontrolovat společné prostory.

#### Co mu vadí a proč by aplikaci nepoužíval

- **Jiný pohled na společné bydlení:** Vladimír nevěří tomu, že si lidé dokážou dlouhodobě rozdělovat výdaje a povinnosti bez přísných pravidel a kontroly.
- **Příliš mnoho drobných výdajů:** Nechce řešit jednotlivé nákupy, jako je toaletní papír, jar nebo prací prášek. Z jeho pohledu jde o zbytečné detaily.
- **Důraz na účetnictví a právní jistotu:** Potřebuje přesné účetní podklady a dokumenty, které může využít při podnikání. Jednoduchý přehled společných plateb mu nestačí.

#### Proč je Persona C negativní personou?

Vladimír představuje člověka, pro kterého aplikace Spolubyt není určená. Jeho požadavky jsou úplně jiné než potřeby studentů a mladých lidí, kteří spolu sdílí jeden byt.

Kdybychom se snažili přizpůsobit aplikaci také jemu, museli bychom přidat spoustu dalších funkcí, například správu nemovitostí, účetnictví, daňové výpočty nebo právní dokumenty. Aplikace by se tím zbytečně zkomplikovala a pro běžné spolubydlící by byla mnohem méně přehledná.

Právě proto je důležité si uvědomit, že Spolubyt není určený pro profesionální pronajímatele ani realitní investory. Jeho hlavním úkolem je pomáhat lidem, kteří spolu bydlí, rozdělovat si společné náklady a lépe organizovat každodenní fungování domácnosti.

### 6.4 Shrnutí všech tří person

| Kritérium | Persona A (Tomáš Beránek) | Persona B (Eliška Malá) | Persona C (Vladimír Král) |
|---|---|---|---|
| Typ uživatele | Hlavní uživatel | Doplňkový uživatel | Negativní persona |
| Jak často aplikaci používá | Denně až několikrát týdně | Přibližně 2–3× měsíčně | Vůbec |
| Využívané funkce | Prakticky všechny funkce | Hlavně platby, nákupy a úklid | Žádné |
| Hlavní zařízení | Notebook a mobil | Mobilní telefon | Stolní počítač |
| Co od aplikace očekává | Přehled o financích a jednoduchou správu bytu | Rychlé placení a jednoduché ovládání | Komplexní správu nemovitostí a účetnictví |
| Hlavní problém | Neustálé hlídání plateb a výdajů | Složité ovládání a nespravedlivé rozdělení nákladů | Aplikace neřeší jeho potřeby |
| Důležitost pro projekt | Bez něj by aplikace v domácnosti pravděpodobně nebyla používána | Bez něj by ostatní členové nemuseli aplikaci používat | Jeho požadavky nejsou součástí zaměření aplikace |

Z těchto tří person vyplývá, že aplikace Spolubyt musí být navržená především pro člověka, který má na starosti správu společného bydlení, ale zároveň musí být dostatečně jednoduchá i pro ostatní spolubydlící.

Nejdůležitější je tedy najít rovnováhu mezi množstvím dostupných funkcí a jednoduchostí ovládání. Hlavní uživatel potřebuje podrobné informace a možnosti nastavení, zatímco běžný spolubydlící chce hlavně rychle zjistit, kolik má zaplatit, a vyřešit to bez zbytečného zdržování.

### 6.5 User stories

Z potřeb person A a B vychází osm user stories ve formátu **Jako** [role] **chci** [co], **abych** [přínos]. Dohromady pokrývají všech 12 uživatelských cílů (UG1–UG12).

| ID | User story | Akceptační kritéria | Cíl |
|---|---|---|---|
| **US1** | Jako hlavní nájemce chci zadat výměru každého pokoje v m², abych nájem a energie dělil spravedlivě podle velikosti pokojů. | Plocha musí být kladné číslo. Po uložení se podíly přepočítají a jejich součet je 100 %. | UG1 |
| **US2** | Jako hlavní nájemce chci jedním kliknutím poslat upomínku spolubydlícímu, který nezaplatil včas, abych ho nemusel upomínat osobně. | Tlačítko je jen u plateb po splatnosti. Upomínka obsahuje částku, termín a QR. Uloží se datum a čas odeslání. | UG7 |
| **US3** | Jako spolubydlící chci hned po otevření aplikace vidět, kolik a komu dlužím, abych nemusela nic počítat. | Dashboard ukazuje můj dluh a dny do splatnosti. Stav je barevně odlišen (zelená, oranžová, červená). | UG5 |
| **US4** | Jako spolubydlící chci zaplatit svůj podíl naskenováním QR kódu v bankovní aplikaci, abych nemusela přepisovat číslo účtu a VS. | SPAYD QR obsahuje účet, částku, VS a zprávu. Každý údaj jde zkopírovat zvlášť. Správce platbu potvrdí a dluh zmizí. | UG6, UG8 |
| **US5** | Jako spolubydlící chci přidat položku do společného nákupního seznamu a po nákupu ji převést do výdajů, abych ji nemusel zadávat dvakrát. | Množství musí být větší než 0 a cena aspoň 0. Koupená položka má čas nákupu. Převod otevře předvyplněný formulář výdaje. | UG11 |
| **US6** | Jako spolubydlící chci požádat jiného člena o výměnu úklidové směny, abych ji nemusel domlouvat ve skupinovém chatu. | Žádost může druhý člen schválit nebo zamítnout. Schválení upraví rozpis a uloží se do historie. Potvrdit lze jen vlastní směnu. | UG12 |
| **US7** | Jako hlavní nájemce chci zapsat odečet měřidla a vidět odhad přeplatku nebo nedoplatku, abych nebyl překvapený při ročním vyúčtování. | Formulář nabídne předchozí stav. Nižší hodnotu nejde uložit. Při riziku nedoplatku se zobrazí upozornění s odhadovanou částkou. | UG9, UG10 |
| **US8** | Jako spolubydlící chci k výdaji přiložit fotku účtenky a později ji najít podle filtrů, abych mohl doklad kdykoli ukázat. | Příloha PDF, JPG nebo PNG. Výdaje jdou filtrovat podle měsíce, kategorie, plátce a stavu. Doklad jde zvětšit a stáhnout. | UG2, UG3, UG4 |

### 6.6 Heuristická evaluace aplikace Splitwise

Pro ověření, že Spolubyt řeší skutečné problémy, byla provedena heuristická evaluace konkurenční aplikace **Splitwise** (bezplatná verze, splitwise.com). Hodnocení vychází z 10 Nielsenových heuristik, závažnost je uvedena na stupnici 0 až 4 (0 není problém, 1 kosmetický, 2 menší, 3 velký, 4 katastrofa).

| # | Heuristika | Zjištění | Závažnost |
|---|---|---|---|
| **H1** | Viditelnost stavu systému | Zdarma jen 4 nové výdaje denně. O limitu se uživatel dozví, až když na něj narazí. Při přidání výdaje běží asi 10 s odpočet bez vysvětlení. | 3 |
| **H2** | Shoda se skutečným světem | Simplify debts přepočítá dluhy tak, že člověk dluží někomu, s kým žádný výdaj nesdílel. Pro běžného uživatele matoucí. | 2 |
| **H3** | Kontrola a svoboda uživatele | Skupina nemá správce, kdokoli upraví nebo smaže jakýkoli výdaj. Hlavní nájemce, který za platby ručí, nemá nad daty kontrolu. | 3 |
| **H4** | Konzistence a standardy | Vyrovnání přes Splitwise Pay, Venmo nebo PayPal jen v USA. V ČR jde platbu jen ručně zapsat, chybí český standard QR plateb (SPAYD). | 3 |
| **H5** | Prevence chyb | Bez rolí nic nebrání omylem smazanému nebo přepsanému výdaji jiného člena. Podíly musí uživatel spočítat sám. | 3 |
| **H6** | Rozpoznání místo vybavování | Vyhledávání v historii výdajů je jen v placené verzi Pro. Uživatel si musí pamatovat, kdy výdaj zadal, a procházet seznam ručně. | 3 |
| **H7** | Flexibilita a efektivita | Chybí dělení podle velikosti pokoje (m²). Hromadné zadání účtenek jednou za měsíc blokuje denní limit. Nahrání a skenování účtenek je v Pro. | 3 |
| **H8** | Estetika a minimalismus | Reklamy a opakované výzvy k přechodu na Pro odvádějí pozornost od hlavního úkolu. | 2 |
| **H9** | Pomoc při nápravě chyb | Hláška o dosaženém limitu nabízí jen počkat do dalšího dne nebo zaplatit. Uživatel nemá jak problém vyřešit sám. | 2 |
| **H10** | Nápověda a dokumentace | Nápověda je na webu mimo aplikaci, chybí průvodce nastavením společné domácnosti. | 1 |

Největší problémy představují denní limit výdajů, chybějící role ve skupině a placené vyhledávání. Při spolubydlení, kde se účtenky zadávají najednou, vadí tyto nedostatky nejvíc.

### 6.7 Nalezené problémy a řešení ve Spolubytu

Následující tabulka propojuje zjištěné problémy z heuristické evaluace s konkrétním řešením v aplikaci Spolubyt.

| Problém ve Splitwise | Heuristika | Řešení ve Spolubytu | Funkce, cíl |
|---|:---:|---|---|
| Denní limit 4 výdajů a 10 s čekání | H1, H7, H9 | Bez limitu, výdaj se uloží hned a toast potvrdí uložení | F1, UG2 |
| Skupina bez správce, kdokoli smaže cizí výdaj | H3, H5 | Role správce a člena, mazání jen s oprávněním a přes potvrzovací dialog | UG1, UG4, UG8 |
| Vyrovnání jen přes US služby, v ČR ruční zápis | H4 | SPAYD QR pro české banky, kopírování účtu, IBAN a VS, potvrzení správcem | F2, UG6, UG8 |
| Vyhledávání v historii jen v Pro | H6 | Filtry podle měsíce, kategorie, plátce a stavu, řazení zdarma | UG3 |
| Chybí dělení podle m², podíly se počítají ručně | H5, H7 | Dělení rovným dílem nebo podle plochy, automatický přepočet a kontrola součtu | F1, UG1, UG2 |
| Nahrání účtenek jen v Pro | H7 | Příloha PDF, JPG nebo PNG ke každému výdaji, náhled a stažení | F5, UG4 |
| Simplify debts mate, kdo komu dluží | H2 | Matice vzájemných závazků a barevné stavy plateb | UG5 |
| Reklamy a výzvy k placené verzi | H8 | Čisté rozhraní bez reklam, dashboard jako výchozí obrazovka | UG5 |

Navíc oproti Splitwise nabízí Spolubyt odečty měřidel a predikci nedoplatku (F4), společný nákupní seznam (F6) a rozpis úklidu s výměnou směn (F7).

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

*[obrazek: wireframe dashboardu]*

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

### 10.5 Vyrovnání a matice závazků (SETTLEMENT)

Obrazovka slouží ke kontrole vzájemných dluhů mezi spolubydlícími a k potvrzování přijatých plateb. Obsah se mírně liší podle role přihlášeného uživatele: správce vidí pohledávky za bytem, člen vidí vlastní dluh.

#### Rozložení jednotlivých částí

- **Horní lišta:** Role badge (správce/člen), název stránky, zúčtovací období, číslo bankovního účtu a tlačítko „Tisk / uložit PDF“.
- **Souhrnné karty:** Tři karty – celkové pohledávky za bytem (správce) nebo vlastní dluh (člen), vlastní závazky/pohledávky a stav platební morálky.
- **Úhrady nákupů členy:** Seznam výdajů zaplacených členy, které se hradí přímo plátci nákupu.
- **Matice závazků:** Tabulka spolubydlících s dlužnou částkou, stavem platby, termínem splatnosti a akcemi.
- **Akce u závazku:** Zobrazení QR platby, odeslání upomínky, potvrzení přijetí platby.
- **Stavové barvy:** Zelená pro vyrovnané, oranžová pro blížící se splatnost, červená pro platby po termínu.

#### Návrh rozložení

Nahoře jsou tři souhrnné karty v jedné řadě, pod nimi případný seznam úhrad nákupů a nakonec hlavní matice závazků. Každý řádek matice obsahuje jméno, částku, stav a tlačítka akcí. Na mobilu se karty skládají pod sebe a matice se posouvá vodorovně.

#### Informační hierarchie

- **Nejdůležitější:** Celková dlužná částka a stav platební morálky.
- **Důležité:** Matice závazků a akce QR platby, upomínky a potvrzení platby.
- **Doplňující informace:** Zúčtovací období, číslo účtu, tisk PDF a historie upomínek.

### 10.6 Energie a odečty měřidel (ENERGY)

Obrazovka poskytuje přehled o spotřebě energií, historii odečtů a orientační odhad ročního vyúčtování.

#### Rozložení jednotlivých částí

- **Horní lišta:** Název stránky, zúčtovací rok, poslední odečet a tlačítko „Zadat nový odečet“.
- **Karty měřidel:** Čtyři karty pro elektřinu, plyn, studenou a teplou vodu s poslední hodnotou, jednotkou a rozdílem od minulého odečtu.
- **Graf spotřeby:** Sloupcový graf měsíční spotřeby s vyznačenou zálohovou hranicí a přepínačem média (elektřina, plyn, voda).
- **Predikce vyúčtování:** Karta s odhadem ročních nákladů, výší záloh a rizikem nedoplatku.
- **Historie odečtů:** Tabulka s datem, hodnotou, rozdílem, autorem a možností smazat poslední odečet.

#### Návrh rozložení

Pod horní lištou jsou čtyři karty měřidel v jedné řadě. Pod nimi je graf spotřeby zabírající většinu šířky a vedle něj karta predikce. Historie odečtů je pod grafem v plné šířce.

#### Informační hierarchie

- **Nejdůležitější:** Aktuální stav měřidel a odhad nedoplatku.
- **Důležité:** Graf spotřeby, přepínač média a historie odečtů.
- **Doplňující informace:** Zúčtovací rok, poslední odečet a možnost smazat poslední záznam.

### 10.7 Společný nákupní košík (CART)

Obrazovka slouží ke správě společného nákupního seznamu a k převodu zakoupených položek do výdajů.

#### Rozložení jednotlivých částí

- **Horní lišta:** Název stránky, badge s počtem zbývajících kusů, tlačítko „Vysypat košík“ a tlačítko „Převést zbývající na výdaj“.
- **Tabulka položek:** Sloupce položka, kategorie, počet kusů, cena za kus, mezisoučet a akce.
- **Označení zakoupení:** Checkbox u každé položky, jméno osoby, která položku přidala, a čas nákupu.
- **Změna množství:** Tlačítka plus a minus s okamžitým přepočtem ceny.
- **Pravý panel:** Formulář pro přidání nové položky a souhrn celkové ceny košíku.
- **Potvrzení:** Vymazání košíku i převod do výdajů vyžadují potvrzení.

#### Návrh rozložení

Vlevo je široká tabulka položek, vpravo užší panel s formulářem a souhrnem. Na mobilu se panel přesune pod tabulku a tabulka se zobrazí jako karta pro každou položku.

#### Informační hierarchie

- **Nejdůležitější:** Celková cena košíku a tlačítko pro převod na výdaj.
- **Důležité:** Seznam položek, označení zakoupeného a změna množství.
- **Doplňující informace:** Kategorie, autor položky, čas nákupu a vysypání košíku.

### 10.8 Úklidové směny (CLEANING)

Obrazovka zobrazuje týdenní rozpis úklidu, stav splnění a žádosti o výměnu směn.

#### Rozložení jednotlivých částí

- **Horní lišta:** Název stránky, role uživatele a informace o oprávněních.
- **Upozornění na žádosti:** Banner s příchozími žádostmi o výměnu směny pro přihlášeného uživatele.
- **Navigace týdnů:** Přepínání mezi týdny a přehled procenta splněných směn.
- **Karty směn:** Čtyři karty pro kuchyň, koupelnu, chodbu a odpadky s odpovědnou osobou, termínem, stavem a seznamem úkolů.
- **Akce karty:** Potvrdit splnění, vrátit splnění, požádat o výměnu, schválit nebo zamítnout žádost.
- **Harmonogram:** Čtyřtýdenní rotační matice rozdělení směn.
- **Domácí pravidla:** Sekce s pravidly domácnosti a úklidu.

#### Návrh rozložení

Pod horní lištou a bannery je navigace týdnů s ukazatelem průběhu. Pod ní následuje mřížka čtyř karet směn, potom rotační matice a nakonec domácí pravidla. Karty se na mobilu skládají do jednoho sloupce.

#### Informační hierarchie

- **Nejdůležitější:** Vlastní směna a možnost ji potvrdit.
- **Důležité:** Stav ostatních směn, žádosti o výměnu a navigace týdnů.
- **Doplňující informace:** Rotační matice, domácí pravidla a audit dokončení.

### 10.9 Nastavení bytu a členů (SETTINGS)

Obrazovka slouží ke správě kmenových údajů domácnosti, bankovního spojení, výměr pokojů a členů. Přístup má správce, členové vidí údaje pouze pro čtení.

#### Rozložení jednotlivých částí

- **Horní lišta:** Název stránky a tlačítko „Uložit veškeré změny“ (jen správce).
- **Banner pro členy:** Upozornění, že údaje jsou pouze pro čtení a spravuje je správce.
- **Sekce 1 – Kmenové údaje:** Název bytu, adresa, číslo účtu, IBAN, nájem a zálohy na energie.
- **Sekce 2 – Kalkulační klíče:** Způsob rozdělení nájmu, energií a společných nákupů.
- **Sekce 3 – Pokoje a výměry:** Seznam pokojů, přiřazení členů a plocha v m² s automatickým přepočtem podílů.
- **Sekce 4 – Členové a nebezpečná zóna:** Správa členů, pozvánky a reset výchozích dat s potvrzením.

#### Návrh rozložení

Sekce jsou pod sebou v jedné kartě, každá má číslo a vlastní nadpis. Formuláře jsou dvouřádkové na desktopu a jednořádkové na mobilu. Tlačítko uložení je v horní liště, reset dat na konci stránky.

#### Informační hierarchie

- **Nejdůležitější:** Kmenové údaje bytu a bankovní spojení.
- **Důležité:** Kalkulační klíče, pokoje a výměry, správa členů.
- **Doplňující informace:** Read-only banner, reset dat a potvrzovací dialogy.

## 11. Grafický návrh

Grafický návrh vychází z wireframů a doplňuje je o konkrétní barvy, typografii a vizuální styl. Aplikace je navržena jako tmavé rozhraní s důrazem na čitelnost finančních údajů a rychlou orientaci.

### 11.1 Barevná paleta

| Prvek | Barva | Použití |
|---|---|---|
| Pozadí stránky | `slate-950` (#020617) | Základní pozadí celé aplikace |
| Karty a plochy | `slate-900` (#0f172a), `slate-850` | Panely, tabulky, formuláře |
| Ohraničení | `slate-800` (#1e293b) | Dělení sekcí a řádků |
| Vyvýšené plochy | `slate-800`, `slate-750` | Hover stavy a aktivní prvky |
| Primární akcent | `emerald-500/600` (#22c55e) | Tlačítka, aktivní navigace, úspěch |
| Text | `slate-100` (#f1f5f9) | Hlavní text |
| Potlačený text | `slate-400` (#94a3b8) | Popisky a doplňující informace |
| Varování | `amber-400` | Blížící se splatnost |
| Chyba / prodlení | `rose-400` | Platby po splatnosti |
| Informace | `sky-400` | Read-only režim a neutrální upozornění |

### 11.2 Typografie

- **Základní písmo:** Plus Jakarta Sans (`font-sans`).
- **Monospace písmo:** JetBrains Mono (`font-mono`) pro částky, čísla účtů, IBAN a variabilní symboly.
- **Nadpisy:** Výrazné, kompaktní (`font-extrabold`, `tracking-tight`), bez uppercase a bez rozestupů.
- **Text:** `text-slate-100`, muted `text-slate-400`, s antialiasingem.

### 11.3 Komponenty

- **Tlačítka:** Zaoblená `rounded-xl`, primární s emerald gradientem, sekundární s `bg-slate-800` a `border-slate-700`.
- **Karty:** `rounded-2xl`, `bg-slate-900`, `border-slate-800`, jemný stín.
- **Formuláře:** Tmavé vstupy `bg-slate-800`, focus ring `focus:ring-2 focus:ring-emerald-500/40`.
- **Stavové štítky:** Barevné pilulky podle stavu platby nebo úkolu.
- **Modální okna:** Tmavý panel, `role="dialog"`, zavření přes Escape nebo kliknutí mimo panel.
- **Toasty:** Krátká potvrzení vpravo dole, český text s názvem entity a částkou.

### 11.4 Grafický návrh podstránky Dashboard

*[obrazek: grafický návrh dashboardu]*

Dashboard používá tmavé pozadí, tři souhrnné karty v horní části a pod nimi seznam dluhů a posledních výdajů. Primární tlačítko „Nový výdaj“ je emeraldové, částky jsou v monospace písmu a stavové štítky jsou barevně odlišené. Rozložení odpovídá wireframu z části 10.1, doplněné o finální barvy, typografii a ikony.