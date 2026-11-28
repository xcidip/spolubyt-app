# 1. Motivace projektu

V posledních letech se bydlení ve větších městech, jako jsou Praha, Brno nebo Ostrava, stává pro studenty a mladé pracující stále dražší. Právě proto čím dál více lidí volí společné bydlení, kdy si jeden byt pronajímá několik lidí najednou a společně se dělí o náklady.

V takovém bytě většinou bydlí 3 až 6 lidí, kteří musí řešit nejen placení nájmu, ale také internet, energie, vodu, úklid nebo společné nákupy. Na první pohled se může zdát, že jde o jednoduchou věc, ale v praxi často vznikají problémy s tím, kdo už zaplatil, kdo ještě dluží a kolik má vlastně každý přispět.

Většina lidí dnes tyto věci řeší například přes Excel, Google tabulky, skupinový chat nebo obyčejné poznámky. Tyto způsoby ale nejsou vždy úplně přehledné a snadno se v nich může stát chyba. Člověk navíc často nemá jasný přehled o tom, kolik peněz ostatní poslali a kolik ještě chybí.

Existují sice aplikace jako Splitwise nebo Tricount, které slouží k rozdělování společných výdajů, ale nejsou úplně přizpůsobené dlouhodobému společnému bydlení v České republice. Chybí jim například podpora českých QR plateb, pravidelného placení nájmu nebo evidence spotřeby energií.

Dalším problémem je situace, kdy má nájemní smlouvu uzavřenou pouze jeden člověk z celé domácnosti. Ten potom musí hlídat, jestli mu ostatní spolubydlící posílají peníze včas. Pokud někdo nezaplatí, může se snadno stát, že všechny náklady musí dočasně zaplatit ze svého.

Právě z těchto důvodů vznikl nápad na aplikaci Spolubyt. Jejím hlavním cílem je usnadnit společné bydlení a mít všechny důležité informace na jednom místě. Uživatelé díky ní budou mít přehled o společných výdajích, platbách, energiích i dalších povinnostech v bytě. Zároveň by měla pomoci předcházet zbytečným nedorozuměním a hádkám kvůli penězům.

2. Business požadavky

2.1 Funkční požadavky

Evidence a rozdělování společných výdajů

Aplikace umožní zadávat různé výdaje spojené s bydlením, například nájem, internet, elektřinu, vodu nebo společné nákupy. Tyto částky se následně automaticky rozdělí mezi jednotlivé spolubydlící. Uživatel si bude moct vybrat, jestli se náklady rozdělí rovným dílem, podle velikosti pokojů, nebo podle počtu dní, které jednotliví členové v bytě skutečně strávili.

Vytváření českých QR plateb

Pro každou platbu aplikace automaticky vytvoří QR kód, který bude možné jednoduše naskenovat v mobilní bankovní aplikaci. QR kód bude odpovídat českému standardu SPAYD a bude obsahovat potřebné údaje, jako je číslo účtu, částka a variabilní symbol. Díky tomu nebude nutné platební údaje pokaždé ručně opisovat.

Přehled plateb a dluhů

Uživatelé budou mít k dispozici přehled všech společných plateb a budou moct jednoduše zjistit, kdo už zaplatil a kdo ještě ne. U každé platby bude vidět její stav, například zaplaceno, čeká na potvrzení nebo po splatnosti. Aplikace také umožní posílat upozornění těm, kteří na svou platbu zapomněli.

Evidence spotřeby energií

Součástí aplikace bude také možnost zapisovat stavy vodoměrů, elektroměrů a plynoměrů. Uživatelé tak budou mít historii spotřeby a budou moct porovnávat, kolik energií se spotřebovalo v jednotlivých měsících nebo letech. Na základě těchto údajů aplikace orientačně vypočítá, jestli domácnosti hrozí nedoplatek, nebo naopak přeplatek.

Ukládání dokumentů a účtenek

Aplikace umožní ukládat důležité dokumenty na jednom místě. Půjde například o účtenky ze společných nákupů, faktury za energie nebo nájemní smlouvy. Díky tomu budou mít všichni členové domácnosti možnost kdykoliv nahlédnout do potřebných dokumentů a ověřit si jednotlivé výdaje.

Společný nákupní seznam

Uživatelé budou moct společně vytvářet a upravovat nákupní seznam. Bude možné přidávat jednotlivé položky, měnit jejich množství a zadávat přibližné ceny. Aplikace bude automaticky počítat celkovou cenu nákupu. Po zakoupení bude možné položky označit jako hotové a jejich cenu jednoduše přidat mezi společné výdaje domácnosti.

Rozpis úklidu

V aplikaci bude také přehledný rozpis úklidu, který rozdělí povinnosti mezi jednotlivé členy domácnosti. Úklid bude rozdělený do čtyř hlavních částí: kuchyň, koupelna, chodba a odpadky včetně společných prostor. Každý uživatel bude moct potvrdit, že svůj úkol splnil. Pokud se spolubydlící budou chtít v úklidu vystřídat, budou si moct jednoduše požádat o výměnu směny. Správce bytu bude mít možnost upravovat celý rozpis, zatímco běžní členové budou moct potvrzovat pouze své vlastní úkoly.

2.2 Nefunkční požadavky

Rychlost aplikace

Aplikace by měla reagovat co nejrychleji, aby její používání bylo pohodlné. Běžné operace, jako je zobrazení plateb, filtrování výdajů nebo přepočítání částek, by neměly trvat déle než 1 sekundu. Při komunikaci se serverem by odezva neměla překročit 2,5 sekundy při běžném internetovém připojení.

Dostupnost aplikace

Aplikace by měla být dostupná nepřetržitě, ideálně s dostupností alespoň 99,5 % času. Zároveň by měla umožňovat základní používání i bez připojení k internetu. Uživatel tak bude moct například zobrazovat uložené informace nebo zadávat nové údaje, které se synchronizují po opětovném připojení.

Bezpečnost a ochrana osobních údajů

Důležitou součástí aplikace bude bezpečnost uživatelských a finančních údajů. Komunikace mezi aplikací a serverem bude šifrovaná pomocí protokolu TLS 1.3. Při ukládání osobních údajů bude potřeba dodržovat pravidla GDPR. Hesla uživatelů se nebudou ukládat v původní podobě, ale budou bezpečně zahashována pomocí algoritmu Argon2id nebo bcrypt.

Přihlašování a uživatelské role

Do aplikace se budou uživatelé přihlašovat pomocí zabezpečeného přihlášení využívajícího JWT tokeny. Jednotliví uživatelé budou mít také různá oprávnění podle své role v domácnosti.

Správce domácnosti (hlavní nájemce): Bude moct založit domácnost, přidávat a odebírat členy, nastavovat způsob rozdělování výdajů a potvrzovat přijaté platby.
Člen domácnosti: Bude moct zadávat vlastní výdaje, zapisovat stavy měřidel a zobrazovat nebo vytvářet platební příkazy.
3. Prohlášení o produktu (Product Statement)

Spolubyt je aplikace pro počítače i mobilní zařízení, která má lidem ve společném bydlení usnadnit správu peněz, nákladů na bydlení a dalších každodenních povinností. Aplikace bude vytvořena pomocí frameworku Tauri a jejím hlavním cílem je mít všechny důležité informace o společné domácnosti přehledně na jednom místě.

3.1 Dlouhodobý cíl

Dlouhodobým cílem projektu je vytvořit aplikaci, která se během následujících tří let stane jedním z hlavních nástrojů pro správu společného bydlení v České republice a na Slovensku.

Do budoucna by bylo možné aplikaci rozšířit například o propojení s bankovními účty pomocí PSD2 nebo o napojení na dodavatele energií. Díky tomu by se mohly některé procesy ještě více zautomatizovat. V případě úspěchu by bylo možné aplikaci nabídnout také v dalších evropských zemích.

3.2 Účel aplikace

Hlavním účelem aplikace Spolubyt je zjednodušit každodenní fungování lidí, kteří spolu sdílí jeden byt. Cílem je především omezit zbytečné dohady ohledně peněz, zpřehlednit společné výdaje a usnadnit rozdělování nákladů.

Každý člen domácnosti by měl mít jasnou představu o tom, kolik má zaplatit, za co platí a do kdy musí částku uhradit. Díky tomu by mělo být společné bydlení jednodušší a přehlednější pro všechny zúčastněné.

3.3 Cílová skupina

Aplikace je určena především lidem, kteří žijí ve společném pronajatém bytě a chtějí mít lepší přehled o společných financích.

Hlavní cílová skupina: Vysokoškolští studenti a čerství absolventi ve věku přibližně 19–27 let. Tito lidé často sdílí byt s dalšími studenty, protože samostatné bydlení je pro ně finančně náročné. Ocení hlavně jednoduché ovládání, rychlý přehled výdajů a možnost platit pomocí QR kódů.
Vedlejší cílová skupina: Mladí pracující lidé ve věku přibližně 25–34 let, kteří dlouhodobě bydlí se spolubydlícími. Pro tuto skupinu je důležité především přesné rozdělování nákladů, přehled o spotřebě energií a možnost ukládání důležitých dokumentů.
3.4 Hlavní výhody a odlišnosti aplikace

Spolubyt by se od ostatních podobných aplikací měl odlišovat hlavně tím, že bude zaměřený přímo na potřeby lidí žijících ve společném bytě.

Přizpůsobení českému prostředí: Aplikace bude podporovat české QR platby ve formátu SPAYD a bude počítat také s běžným způsobem placení záloh za elektřinu, plyn a vodu.
Různé možnosti rozdělování nákladů: Výdaje nebude nutné vždy rozdělovat rovným dílem. Bude možné zohlednit například velikost jednotlivých pokojů nebo dobu, po kterou byl konkrétní člověk v bytě. To se hodí například v případě studentů, kteří tráví část prázdnin mimo byt.
Moderní technologie: Aplikace bude postavená na frameworku Tauri, který umožňuje vytvářet aplikace pro více platforem. Výhodou je především nižší náročnost na výkon počítače a spotřebu paměti oproti některým jiným řešením, například Electronu. Aplikace bude také počítat s možností používání bez internetu.

4. Technické limitace

Protože se jedná o semestrální práci v rámci studia na ČZU, je potřeba počítat s určitými technickými omezeními. Cílem není vytvořit kompletní komerční aplikaci, ale především funkční prototyp, na kterém bude možné ukázat hlavní funkce a otestovat jeho použitelnost.

Zaměření na uživatelské rozhraní (Frontend)

Hlavní část práce bude zaměřena na vytvoření klientské aplikace a jejího uživatelského rozhraní. Pro vývoj bude použit framework Tauri, který kombinuje aplikační jádro napsané v jazyce Rust s webovými technologiemi. Samotné rozhraní bude vytvořeno pomocí Vue 3 s využitím Composition API a Tailwind CSS.

Použití testovacích dat místo skutečného backendu

V rámci projektu nebude vytvářena plnohodnotná databáze ani produkční server. Místo toho bude aplikace pracovat s testovacím REST API, které bude simulovat běžnou komunikaci se serverem. K tomu bude možné využít například Mock Service Worker. Data se budou ukládat lokálně v zařízení pomocí LocalStorage nebo IndexedDB. Díky tomu bude možné aplikaci otestovat i bez vytváření složité serverové infrastruktury.

Bez přímého propojení s bankami

Aplikace bude umět vytvářet QR kódy pro české bankovní platby, ale nebude přímo propojena s bankami ani s žádnou skutečnou platební bránou. Nebude tedy možné odesílat platby přímo z aplikace. Uživatel si QR kód naskenuje ve své bankovní aplikaci a samotné zaplacení následně správce domácnosti ručně potvrdí.

Ruční zadávání údajů z měřidel

U evidence spotřeby energií nebude využíváno automatické rozpoznávání údajů z fotografií měřidel pomocí OCR nebo umělé inteligence. Uživatel bude muset aktuální stav elektroměru, vodoměru nebo plynoměru zadat ručně. Aplikace následně zkontroluje, jestli zadaná hodnota dává smysl a jestli odpovídá očekávanému formátu.