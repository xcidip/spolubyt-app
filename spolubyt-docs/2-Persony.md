# Spolubyt – UI specifikace: definice person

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