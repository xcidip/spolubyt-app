---
marp: true
theme: default
paginate: true
size: 16:9
backgroundColor: #020617
color: #f1f5f9
style: |
  section {
    font-family: 'Plus Jakarta Sans', 'Segoe UI', sans-serif;
    font-size: 26px;
    padding: 48px 56px;
  }
  h1 { color: #34d399; font-size: 46px; font-weight: 800; letter-spacing: -0.02em; }
  h2 { color: #34d399; font-size: 34px; font-weight: 800; letter-spacing: -0.02em; }
  h3 { color: #6ee7b7; font-size: 27px; font-weight: 700; }
  h4 { color: #94a3b8; font-size: 22px; font-weight: 700; text-transform: uppercase; letter-spacing: 0.08em; }
  p, li { color: #cbd5e1; }
  strong { color: #f1f5f9; }
  a { color: #34d399; }
  table { font-size: 19px; width: 100%; }
  th { background: #0f172a; color: #6ee7b7; font-weight: 700; }
  td { background: #0f172a; color: #cbd5e1; border-color: #1e293b; }
  tr:nth-child(even) td { background: #111c33; }
  code { font-family: 'JetBrains Mono', monospace; color: #6ee7b7; background: #0f172a; }
  pre { background: #0f172a; border: 1px solid #1e293b; border-radius: 12px; }
  blockquote { border-left: 6px solid #22c55e; background: #0f172a; color: #cbd5e1; font-style: italic; }
  section.lead { text-align: center; justify-content: center; }
  section.lead h1 { font-size: 60px; }
  section.lead p { font-size: 24px; color: #94a3b8; }
  section.dark-card { background: #0f172a; }
  section.persona { font-size: 19px; padding: 40px 52px; }
  section.persona h2 { font-size: 28px; margin-bottom: 10px; }
  section.persona p { margin: 6px 0; line-height: 1.35; }
  section.persona .lbl { color: #6ee7b7; font-weight: 700; }
  section.uc { font-size: 20px; padding: 32px 48px; }
  section.uc h2 { font-size: 27px; margin-bottom: 8px; }
  section.uc p { margin: 4px 0 2px; line-height: 1.3; }
  section.uc ul { margin: 2px 0 6px; }
  section.uc li { line-height: 1.3; margin: 1px 0; }
  section.uc .lbl { color: #6ee7b7; font-weight: 700; }
  section.goals table { font-size: 14px; margin-top: 6px; }
  section.goals th, section.goals td { padding: 3px 8px; line-height: 1.2; }
  section.dense { font-size: 18px; padding: 36px 48px; }
  section.dense h1 { font-size: 32px; margin-bottom: 8px; }
  section.dense p { font-size: 16px; margin: 4px 0 8px; }
  section.dense table { font-size: 14px; margin-top: 4px; }
  section.dense th, section.dense td { padding: 4px 8px; line-height: 1.3; }
  .cols { display: flex; gap: 22px; align-items: flex-start; margin-top: 8px; }
  .cols table { flex: 1; font-size: 18px; }
  .cols th, .cols td { padding: 5px 10px; line-height: 1.25; }
  .em { color: #34d399; }
  .muted { color: #94a3b8; }
  .small { font-size: 19px; }
---

<!-- _class: lead -->
<!-- _paginate: false -->

# Spolubyt.cz


**Předmět:** Interakční design
**Datum:** 28. 11. 2026

---

# Obsah

| # | Téma |
|---|---|
| 1 | Motivace |
| 2 | Business požadavky |
| 3 | Prohlášení o produktu |
| 4 | Limitace |
| 5 | Persony |
| 6 | Shrnutí person, user stories, heuristická evaluace |
| 7 | Analýza úkolů |
| 8 | Uživatelské cíle |
| 9 | Případy užití |
| 10 | Grafický návrh |
| 11 | Testování |

---

# 1. Motivace

- Bydlení ve městech (Praha, Brno, Ostrava) zdražuje → roste **společné bydlení**.
- V bytě žije **3–6 lidí**, sdílí nájem, internet, energie, vodu, úklid, nákupy.
- V praxi vzniká chaos: **kdo zaplatil, kdo dluží, kolik kdo přispívá**.

Nástroje dnes: Excel, Google tabulky, skupinový chat, poznámky → nepřehledné, chybové.

---

# 1. Motivace — mezera na trhu

- **Splitwise / Tricount** nejsou přizpůsobené dlouhodobému spolubydlení v ČR.
- Chybí: **české QR platby**, pravidelný nájem, evidence energií.
- Problém: smlouvu má **jeden hlavní nájemce** → hlídá platby ostatních, často doplácí ze svého.

**Cíl Spolubytu:** vše na jednom místě, méně nedorozumění a hádek kvůli penězům.

---

# 2. Business požadavky — Funkční

| # | Funkce |
|---|---|
| F1 | Evidence a **automatické rozdělení** výdajů (rovným dílem / dle m²) |
| F2 | **České SPAYD QR platby** (účet, částka, VS) |
| F3 | **Přehled plateb a dluhů** + upomínky |
| F4 | **Evidence měřidel** energií + predikce přeplatek/nedoplatek |
| F5 | **Přílohy** účtenek a faktur (PDF, JPG, PNG) |
| F6 | **Společný nákupní seznam** → převod do výdajů |
| F7 | **Rozpis úklidu** + výměna směn |

---

# 2. Business požadavky — Nefunkční

- **Rychlost:** běžné operace do **1 s**, odezva serveru do **2,5 s**.
- **Dostupnost:** ≥ **99,5 %**, základní provoz i offline.
- **Bezpečnost:** TLS 1.3, GDPR, hesla **Argon2id / bcrypt**.
- **Přihlášení:** JWT + role.
  - **Správce domácnosti:** správa členů, rozdělení, potvrzení plateb.
  - **Člen domácnosti:** vlastní výdaje, odečty, platební příkazy.

---

# 3. Prohlášení o produktu

> Spolubyt pro počítače i mobily — správa peněz, nákladů a povinností ve společném bytě. Vše přehledně na jednom místě.

- Technologie: **Tauri** (Rust jádro + web).
- **Dlouhodobý cíl:** do 3 let hlavní nástroj pro spolubydlení v **ČR a SR**.
- Budoucnost: PSD2 bankovní propojení, napojení na dodavatele energií, expanze do EU.

---

# 3. Účel a cílová skupina

**Účel:** zjednodušit každodenní fungování, omezit dohady o penězích, zpřehlednit výdaje.

**Cílová skupina:**
- **Hlavní:** vysokoškolští studenti a čerství absolventi **19–27 let** — jednoduchost, rychlý přehled, QR platby.
- **Vedlejší:** mladí pracující **25–34 let** — přesné rozdělení, energie, dokumenty.

---

# 3. Hlavní výhody a odlišnosti

- **Přizpůsobení ČR:** SPAYD QR platby, běžné zálohy za energie.
- **Různé dělení nákladů:** rovným dílem **nebo dle velikosti pokojů**.
- **Moderní technologie:** **Tauri** — nižší náročnost než Electron, offline režim.

---

# 4. Limitace (semestrální prototyp)

- **Frontend-focused:** Tauri + **Vue 3** (Composition API) + **Tailwind CSS**.
- **Testovací data, ne backend:** vše v **LocalStorage**, žádná síť.
- **Bez propojení s bankami:** QR se naskenuje v bance, správce platbu **potvrdí ručně**.
- **Ruční odečty měřidel:** bez OCR/AI, aplikace jen validuje formát a smysl.

---

# 5. Persony — přehled

| | Persona A | Persona B | Persona C |
|---|---|---|---|
| Typ | Hlavní uživatel | Doplňkový | **Negativní** |
| Kdo | Tomáš Beránek (24) | Eliška Malá (21) | Vladimír Král (57) |
| Role | Hlavní nájemce | Spolubydlící | Pronajímatel |
| Frekvence | Denně | 2–3× měsíčně | Vůbec |

---

<!-- _class: persona -->

# 5.1 Persona A — Hlavní uživatel

<span class="lbl">Jméno:</span> Bc. Tomáš Beránek · <span class="lbl">Věk:</span> 24 let · <span class="lbl">Pohlaví:</span> Muž

<span class="lbl">Koníčky:</span> organizování studentských akcí a rozpočtů, strategické deskové hry (Brass: Birmingham, Terraforming Mars), chytrá domácnost a sledování spotřeby elektřiny.

<span class="lbl">Typický den:</span> vstává v 7:30 a u kávy kontroluje bankovní účet a platby spolubydlících. Dopoledne přednášky informatiky na PEF ČZU, odpoledne práce juniorního datového analytika. Cestou domů nákup v DM za 1 240 Kč podle společného seznamu. Večer zapíše odečty měřidel, přidá účtenku, zkontroluje úklid a rozešle upomínky s QR kódy.

<span class="lbl">Krátká historie:</span> vystudoval aplikovanou informatiku na PEF ČZU, nyní navazující studium. Byt v Dejvicích pronajal před dvěma lety a smlouvy má na sebe, takže hlídá včasné platby. Je technicky zdatný, ale nemá rád nepřehledné tabulky v Excelu.

<span class="lbl">Cíl:</span> mít všechny výdaje na jednom místě, spravovat domácnost a pokoje, kontrolovat platby, sledovat energie a automaticky připomínat platby spolubydlícím.

<span class="lbl">Pain points:</span> finanční odpovědnost, když někdo nezaplatí včas; neustálé připomínání plateb; ztracené účtenky a těžko dohledatelné roční vyúčtování energií.

---

<!-- _class: persona -->

# 5.2 Persona B — Doplňkový uživatel

<span class="lbl">Jméno:</span> Eliška Malá · <span class="lbl">Věk:</span> 21 let · <span class="lbl">Pohlaví:</span> Žena

<span class="lbl">Koníčky:</span> vaření a společné nákupy surovin, cestování a víkendové výlety, digitální ilustrace a sociální sítě; má ráda hezký a jednoduchý design.

<span class="lbl">Typický den:</span> vstává v 8:00 a připravuje se do školy. Dopoledne přednášky a semináře mediálních studií na FSV UK, přes den hlavně mobil. Cestou koupí toaletní papír a kapsle za 290 Kč a označí je v seznamu. Začátkem měsíce zaplatí podíl QR kódem v Air Bank přes Face ID a potvrdí úklid koupelny a kuchyňské linky.

<span class="lbl">Krátká historie:</span> pochází z Olomouce a v Praze studuje třetím rokem. Po hádkách na kolejích kvůli nepořádku a penězům si váží současného bydlení s kamarády. K technologiím přistupuje prakticky, složité aplikace odkládá a tabulkám se vyhýbá.

<span class="lbl">Cíl:</span> hned vidět, kolik má zaplatit, zaplatit QR kódem do 15 sekund, přidat společný nákup a případně požádat o výměnu úklidové směny.

<span class="lbl">Pain points:</span> příliš složitá aplikace; nespravedlivé rozdělení nákladů při delší nepřítomnosti; ztracené účtenky, kvůli kterým se jí nemusí vrátit peníze.

---

<!-- _class: persona -->

# 5.3 Persona C — Negativní (AntiPersona)

<span class="lbl">Jméno:</span> Ing. Vladimír Král · <span class="lbl">Věk:</span> 57 let · <span class="lbl">Pohlaví:</span> Muž

<span class="lbl">Koníčky:</span> investování do nemovitostí a sledování realitního trhu, právo a nájemní smlouvy, restaurování starých mechanických předmětů; má rád pořádek a jasná pravidla.

<span class="lbl">Typický den:</span> ráno v kanceláři kontroluje firemní účty a včasné nájmy. Dopoledne schůzky s právníky, revize plynových kotlů a řešení problémů s nájemníky. Odpoledne faktury, účetnictví a kontrola výdajů. Jeho postoj: „Do desátého pošlete 28 000 Kč, jak si to rozdělíte, je vaše věc.“

<span class="lbl">Krátká historie:</span> vystudoval pozemní stavitelství na ČVUT, po roce 1989 podnikal ve stavebnictví a investoval do pražských nemovitostí. Pracuje v programu Pohoda a v Excelu, moderním mobilním aplikacím nedůvěřuje.

<span class="lbl">Cíl (co by chtěl, ale nechceme):</span> správa všech nemovitostí, podvojné účetnictví a daně, právní dokumenty a vymáhání dluhů, kontrola nájemníků přes chytré zámky.

<span class="lbl">Pain points:</span> nevěří v dlouhodobé férové dělení bez přísných pravidel; drobné společné nákupy považuje za zbytečné; potřebuje účetní podklady a právní jistotu, ne jednoduchý přehled plateb.

---

# 6. Shrnutí person

| Kritérium | A (Tomáš) | B (Eliška) | C (Vladimír) |
|---|---|---|---|
| Frekvence | Denně | 2–3× měs. | Vůbec |
| Funkce | Všechny | Platby, nákupy, úklid | Žádné |
| Zařízení | Notebook + mobil | Mobil | Stolní PC |
| Očekává | Přehled + správa | Rychlé placení | Správa nemovitostí |
| Důležitost | Bez něj není používán | Bez něj ostatní odejdou | Mimo zaměření |

**Závěr:** rovnováha mezi funkcemi a jednoduchostí ovládání.

---

<!-- _class: dense -->

# 6.1 User stories (1/2)

Formát: **Jako** [role] **chci** [co], **abych** [přínos]. Osm stories pokrývá všech 12 uživatelských cílů a persony A i B.

| ID | User story | Akceptační kritéria | Cíl |
|----|------------|---------------------|-----|
| **US1** | Jako hlavní nájemce chci zadat výměru každého pokoje v m², abych nájem a energie dělil spravedlivě podle velikosti pokojů. | Plocha musí být kladné číslo. Po uložení se podíly přepočítají a jejich součet je 100 %. | UG1 |
| **US2** | Jako hlavní nájemce chci jedním kliknutím poslat upomínku spolubydlícímu, který nezaplatil včas, abych ho nemusel upomínat osobně. | Tlačítko je jen u plateb po splatnosti. Upomínka obsahuje částku, termín a QR. Uloží se datum a čas odeslání. | UG7 |
| **US3** | Jako spolubydlící chci hned po otevření aplikace vidět, kolik a komu dlužím, abych nemusela nic počítat. | Dashboard ukazuje můj dluh a dny do splatnosti. Stav je barevně odlišen (zelená, oranžová, červená). | UG5 |
| **US4** | Jako spolubydlící chci zaplatit svůj podíl naskenováním QR kódu v bankovní aplikaci, abych nemusela přepisovat číslo účtu a VS. | SPAYD QR obsahuje účet, částku, VS a zprávu. Každý údaj jde zkopírovat zvlášť. Správce platbu potvrdí a dluh zmizí. | UG6, UG8 |

---

<!-- _class: dense -->

# 6.2 User stories (2/2)

| ID | User story | Akceptační kritéria | Cíl |
|----|------------|---------------------|-----|
| **US5** | Jako spolubydlící chci přidat položku do společného nákupního seznamu a po nákupu ji převést do výdajů, abych ji nemusel zadávat dvakrát. | Množství musí být větší než 0 a cena aspoň 0. Koupená položka má čas nákupu. Převod otevře předvyplněný formulář výdaje. | UG11 |
| **US6** | Jako spolubydlící chci požádat jiného člena o výměnu úklidové směny, abych ji nemusel domlouvat ve skupinovém chatu. | Žádost může druhý člen schválit nebo zamítnout. Schválení upraví rozpis a uloží se do historie. Potvrdit lze jen vlastní směnu. | UG12 |
| **US7** | Jako hlavní nájemce chci zapsat odečet měřidla a vidět odhad přeplatku nebo nedoplatku, abych nebyl překvapený při ročním vyúčtování. | Formulář nabídne předchozí stav. Nižší hodnotu nejde uložit. Při riziku nedoplatku se zobrazí upozornění s odhadovanou částkou. | UG9, UG10 |
| **US8** | Jako spolubydlící chci k výdaji přiložit fotku účtenky a později ji najít podle filtrů, abych mohl doklad kdykoli ukázat. | Příloha PDF, JPG nebo PNG. Výdaje jdou filtrovat podle měsíce, kategorie, plátce a stavu. Doklad jde zvětšit a stáhnout. | UG2, UG3, UG4 |

---

<!-- _class: dense -->

# 6.3 Heuristická evaluace Splitwise (1/2)

Původní aplikace: **Splitwise**, bezplatná verze (splitwise.com). Hodnoceno podle 10 Nielsenových heuristik, závažnost 0 až 4 (0 není problém, 1 kosmetický, 2 menší, 3 velký, 4 katastrofa).

| # | Heuristika | Zjištění | Závažnost |
|---|------------|----------|:---------:|
| **H1** | Viditelnost stavu systému | Zdarma jen 4 nové výdaje denně. O limitu se uživatel dozví, až když na něj narazí. Při přidání výdaje běží asi 10 s odpočet bez vysvětlení. | 3 |
| **H2** | Shoda se skutečným světem | Simplify debts přepočítá dluhy tak, že člověk dluží někomu, s kým žádný výdaj nesdílel. Pro běžného uživatele matoucí. | 2 |
| **H3** | Kontrola a svoboda uživatele | Skupina nemá správce, kdokoli upraví nebo smaže jakýkoli výdaj. Hlavní nájemce, který za platby ručí, nemá nad daty kontrolu. | 3 |
| **H4** | Konzistence a standardy | Vyrovnání přes Splitwise Pay, Venmo nebo PayPal jen v USA. V ČR jde platbu jen ručně zapsat, chybí český standard QR plateb (SPAYD). | 3 |
| **H5** | Prevence chyb | Bez rolí nic nebrání omylem smazanému nebo přepsanému výdaji jiného člena. Podíly musí uživatel spočítat sám. | 3 |

---

<!-- _class: dense -->

# 6.4 Heuristická evaluace Splitwise (2/2)

| # | Heuristika | Zjištění | Závažnost |
|---|------------|----------|:---------:|
| **H6** | Rozpoznání místo vybavování | Vyhledávání v historii výdajů je jen v placené verzi Pro. Uživatel si musí pamatovat, kdy výdaj zadal, a procházet seznam ručně. | 3 |
| **H7** | Flexibilita a efektivita | Chybí dělení podle velikosti pokoje (m²). Hromadné zadání účtenek jednou za měsíc blokuje denní limit. Nahrání a skenování účtenek je v Pro. | 3 |
| **H8** | Estetika a minimalismus | Reklamy a opakované výzvy k přechodu na Pro odvádějí pozornost od hlavního úkolu. | 2 |
| **H9** | Pomoc při nápravě chyb | Hláška o dosaženém limitu nabízí jen počkat do dalšího dne nebo zaplatit. Uživatel nemá jak problém vyřešit sám. | 2 |
| **H10** | Nápověda a dokumentace | Nápověda je na webu mimo aplikaci, chybí průvodce nastavením společné domácnosti. | 1 |

Největší problémy: denní limit výdajů, chybějící role ve skupině a placené vyhledávání. Při spolubydlení, kde se účtenky zadávají najednou, vadí nejvíc.

---

<!-- _class: dense -->

# 6.5 Nalezené problémy a řešení ve Spolubytu

| Problém ve Splitwise | Heuristika | Řešení ve Spolubytu | Funkce, cíl |
|----------------------|:----------:|---------------------|:-----------:|
| Denní limit 4 výdajů a 10 s čekání | H1, H7, H9 | Bez limitu, výdaj se uloží hned a toast potvrdí uložení | F1, UG2 |
| Skupina bez správce, kdokoli smaže cizí výdaj | H3, H5 | Role správce a člena, mazání jen s oprávněním a přes potvrzovací dialog | UG1, UG4, UG8 |
| Vyrovnání jen přes US služby, v ČR ruční zápis | H4 | SPAYD QR pro české banky, kopírování účtu, IBAN a VS, potvrzení správcem | F2, UG6, UG8 |
| Vyhledávání v historii jen v Pro | H6 | Filtry podle měsíce, kategorie, plátce a stavu, řazení zdarma | UG3 |
| Chybí dělení podle m², podíly se počítají ručně | H5, H7 | Dělení rovným dílem nebo podle plochy, automatický přepočet a kontrola součtu | F1, UG1, UG2 |
| Nahrání účtenek jen v Pro | H7 | Příloha PDF, JPG nebo PNG ke každému výdaji, náhled a stažení | F5, UG4 |
| Simplify debts mate, kdo komu dluží | H2 | Matice vzájemných závazků a barevné stavy plateb | UG5 |
| Reklamy a výzvy k placené verzi | H8 | Čisté rozhraní bez reklam, dashboard jako výchozí obrazovka | UG5 |

Navíc oproti Splitwise: odečty měřidel a predikce nedoplatku (F4), společný nákupní seznam (F6), rozpis úklidu s výměnou směn (F7).

---

# 7. Analýza úkolů — Task List (1/2)

- **UG1 Konfigurace domácnosti:** T1.1–T1.5 (nastavení, pokoje, členové, dělení).
- **UG2 Nový výdaj:** T2.1–T2.7 (formulář, plátce, doklad, rozdělení, uložení).
- **UG3 Prohlížení transakcí:** T3.1–T3.6 (období, filtry, hledání, řazení).
- **UG4 Detail výdaje:** T4.1–T4.5 (podíly, náhled dokladu, download, úprava).
- **UG5 Bilance a závazky:** T5.1–T5.4 (dashboard, matice, indikátory).
- **UG6 QR platba:** T6.1–T6.4 (SPAYD, platební údaje, kopírování).

---

# 7. Analýza úkolů — Task List (2/2)

- **UG7 Správa plateb / upomínky:** T7.1–T7.5 (dluhy po splatnosti, upomínka, historie).
- **UG8 Potvrzení plateb:** T8.1–T8.5 (dialog, datum, poznámka, potvrzení).
- **UG9 Odečty měřidel:** T9.1–T9.7 (výběr měřidla, stav, datum, validace).
- **UG10 Spotřeba energií:** T10.1–T10.5 (grafy, zálohy, predikce, upozornění).
- **UG11 Nákupní košík:** T11.1–T11.6 (položky, množství, převod, vymazání).
- **UG12 Úklid a výměna směn:** T12.1–T12.6 (rozpis, potvrzení, žádost, schválení).

---

# 7. Skupiny úkolů

**A. Vizuální zobrazení / Informace (View)** — V01–V15
Dashboard, tabulka transakcí, filtry, detail, matice závazků, SPAYD QR, měřidla, grafy, nastavení, formuláře, košík, úklid, potvrzení.

**B. Uživatelské akce (User actions)** — A01–A24
Nový výdaj, filtry/řazení, detail, QR, kopírování, upomínka, potvrzení platby, odečet, košík, potvrzení úklidu, výměna směny, přepnutí role.

---

# 7. Task Graph

```text
Dashboard ──┬─> Výdaje ──┬─> Detail (Modal) ──> Konfirmace
            │            └─> Nový výdaj (Modal)
            ├─> Vyrovnání ─┬─> SPAYD QR (Modal)
            │              └─> Potvrzení platby (Modal)
            ├─> Energie ──> Odečet (Modal)
            ├─> Košík ────> Nový výdaj (Modal) / Konfirmace
            ├─> Úklid
            └─> Nastavení ─> Konfirmace (reset)
```

**Výchozí bod:** Dashboard. Akce buď na stránce, nebo v modálním okně.
**Propojení:** košík → výdaje bez ručního zadávání.

---

<!-- _class: goals -->

# 8. Uživatelské cíle

<div class="cols">
<table>
<tr><th>Kód</th><th>Cíl</th></tr>
<tr><td>UG1</td><td>Konfigurace domácnosti, pokojů a členů</td></tr>
<tr><td>UG2</td><td>Evidence a automatické rozdělení výdajů</td></tr>
<tr><td>UG3</td><td>Prohlížení, filtrování a řazení transakcí</td></tr>
<tr><td>UG4</td><td>Detail výdaje a kontrola dokladů</td></tr>
<tr><td>UG5</td><td>Přehled bilance a vzájemných závazků</td></tr>
<tr><td>UG6</td><td>Generování SPAYD QR platby</td></tr>
</table>
<table>
<tr><th>Kód</th><th>Cíl</th></tr>
<tr><td>UG7</td><td>Správa plateb a zasílání upomínek</td></tr>
<tr><td>UG8</td><td>Potvrzení a evidence přijatých plateb</td></tr>
<tr><td>UG9</td><td>Zadávání a ukládání odečtů měřidel</td></tr>
<tr><td>UG10</td><td>Sledování spotřeby a prevence nedoplatků</td></tr>
<tr><td>UG11</td><td>Společný nákupní seznam a košík</td></tr>
<tr><td>UG12</td><td>Organizace úklidu a výměna směn</td></tr>
</table>
</div>

---

# 8. Matice provázanosti (výběr)

| Cíl | View | Actions | Výsledek |
|---|---|---|---|
| UG1 | V11 Nastavení | A17 | Uložené nastavení |
| UG2 | V12 Formulář | A01–A04 | Nový rozdělený výdaj |
| UG3 | V02, V03 | A05, A06 | Filtrované transakce |
| UG6 | V07 SPAYD | A09, A10 | QR k použití v bance |
| UG11 | V13 Košík | A18–A20 | Položky převedeny do výdajů |
| UG12 | V14 Rozvrh | A21–A23 | Směna potvrzena/vyměněna |

---

<!-- _class: uc -->

# 9. UC-01 · Nastavení domácnosti (UG1)

<span class="lbl">Uživatel</span>
- Přehled nastavení bytu, pokojů a členů na jednom místě.
- Zadat výměru pokojů v m² pro spravedlivé dělení nákladů.
- Automatický přepočet podílů dle plochy a počtu lidí.
- Pozvat nového spolubydlícího (simulovaná pozvánka).
- Nastavit bankovní účet správce a výši záloh.

<span class="lbl">Systém</span>
- Zobrazí nastavení, členy, pokoje a finanční údaje.
- Umožní upravit název bytu, nájem a bankovní údaje.
- Přiřadí členy k pokojům a zadá plochu v m².
- Ověří nezápornou plochu a přepočítá podíly členů.
- Uloží změny a přepočítá podíly dle celkové plochy.

---

<!-- _class: uc -->

# 9. UC-02 · Přidání výdaje a rozdělení (UG2)

<span class="lbl">Uživatel</span>
- Jednoduchý zápis jednorázového i pravidelného výdaje.
- Přiložit účtenku nebo fakturu pro pozdější dohledání.
- Automatické rozdělení dle zvoleného způsobu.
- Vybrat, kteří členové se na výdaji podílejí.
- Zvolit způsob dělení (rovným dílem / dle m²) a plátce.

<span class="lbl">Systém</span>
- Formulář s aktuálním datem a dělením rovným dílem.
- Zadání názvu, částky, kategorie, plátce, přílohy (PDF/JPG/PNG).
- Nabídne dělení dle plochy pokoje a výběr zúčastněných.
- Přepočítá podíly při změně a zkontroluje součet.
- Uloží záznam a aktualizuje bilanci domácnosti.

---

<!-- _class: uc -->

# 9. UC-03 · Přehled, filtrování, řazení (UG3)

<span class="lbl">Uživatel</span>
- Přehledný seznam všech výdajů seřazený dle data.
- Rychlé vyhledání konkrétních výdajů.
- Viditelné aktivní filtry a jejich snadné zrušení.
- Jasné označení stavu platby.
- Filtry dle měsíce, kategorie, plátce, stavu; řazení dle data/částky/názvu.

<span class="lbl">Systém</span>
- Tabulka: datum, název, kategorie, plátce, částka, stav.
- Filtry dle měsíce a roku, kategorie, člena a stavu úhrady.
- Změna filtru upraví záznamy a celkovou částku.
- Řazení vzestupně/sestupně dle vybraného údaje.
- Zrušení filtrů zobrazí kompletní historii dle data.

---

<!-- _class: uc -->

# 9. UC-04 · Detail výdaje a účtenka (UG4)

<span class="lbl">Uživatel</span>
- Detail s rozdělením částky mezi spolubydlící.
- Náhled dokladu v kvalitě pro kontrolu.
- Přehledné sekce: účtenka, položky, historie změn.
- Vidět, kdo výdaj vytvořil a kdy byl upraven.
- Stáhnout doklad; při oprávnění výdaj odstranit.

<span class="lbl">Systém</span>
- Detail: název, částka, datum, kategorie, plátce, dělení, podíly.
- Sekce pro doklad, nakoupené položky a historii změn.
- Zvětšení dokladu přes celou obrazovku s přiblížením.
- Stažení originálního souboru do zařízení.
- Odstranění přes potvrzovací dialog a přepočet bilance.

---

<!-- _class: uc -->

# 9. UC-05 · Přehled financí a dluhů (UG5)

<span class="lbl">Uživatel</span>
- Celkový přehled financí domácnosti.
- Jasné, kdo komu dluží a kdo má přeplatek.
- Upozornění na blížící se termíny plateb.
- Barevně odlišené platební stavy.
- Bilance, dluhy po splatnosti, měsíční výdaje, dny do nájmu.

<span class="lbl">Systém</span>
- Přehled: měsíční výdaje, dlužné částky, dny do splatnosti.
- Matice vzájemných dluhů mezi spolubydlícími.
- Barvy: zelená vyrovnané, oranžová blížící se, červená po termínu.
- Přepnutí mezi přehledem domácnosti a uživatele.
- Nový výdaj či úhrada aktualizuje bilanci a dluhy.

---

<!-- _class: uc -->

# 9. UC-06 · Platební předpis a QR (UG6)

<span class="lbl">Uživatel</span>
- Snadno vytvořit QR kód pro zaplacení dluhu.
- QR obsahuje částku, účet, variabilní symbol a zprávu.
- Bez ručního přepisování platebních údajů.
- QR dostupný na počítači i mobilu.
- Zkopírovat číslo účtu, IBAN a variabilní symbol.

<span class="lbl">Systém</span>
- Okno s platebními údaji a vygenerovaným SPAYD QR.
- QR dle účtu příjemce, dlužné částky, VS a zprávy.
- Zobrazí účet, IBAN, kód banky, částku, VS a zprávu.
- Kopírování jednotlivých údajů s potvrzením.
- Zavření okna → zpět na přehled vzájemných dluhů.

---

<!-- _class: uc -->

# 9. UC-07 · Upomínky nezaplacených plateb (UG7)

<span class="lbl">Uživatel</span>
- Pomoc s připomínáním dluhů bez osobního řešení.
- Upomínka s dlužnou částkou, termínem a odkazem na platbu.
- Přehled předchozích upomínek.
- Upomínky dostupné jen u plateb po splatnosti.
- Odeslání jedním kliknutím a potvrzení o odeslání.

<span class="lbl">Systém</span>
- Vyhledá nezaplacené závazky po datu splatnosti.
- Odešle upomínku bez volby kanálu a zobrazí potvrzení.
- Zpráva s částkou, termínem a odkazem na platební QR.
- Uloží datum a čas odeslání u příslušného dluhu.
- Uloží čas poslední upomínky pro dohledání.

---

<!-- _class: uc -->

# 9. UC-08 · Potvrzení přijatých plateb (UG8)

<span class="lbl">Uživatel</span>
- Jednoduše potvrdit, že platba dorazila na účet.
- Okamžitá aktualizace dluhu i celkové bilance.
- Zobrazit historii již potvrzených plateb.
- Aplikace zabrání opakovanému potvrzení.
- Zadat datum přijetí, poznámku a potvrdit stav uhrazeno.

<span class="lbl">Systém</span>
- Možnost potvrdit přijetí u nezaplacených závazků.
- Dialog: jméno plátce, částka, VS, datum, volitelná poznámka.
- Ověří, že datum přijetí není v budoucnosti.
- Označí závazek uhrazený, aktualizuje dluh a bilanci.
- Odešle spolubydlícímu oznámení o potvrzení platby.

---

<!-- _class: uc -->

# 9. UC-09 · Zapisování a historie odečtů (UG9)

<span class="lbl">Uživatel</span>
- Jednoduchý zápis aktuálních stavů měřidel.
- Vidět předchozí hodnotu pro porovnání.
- Kontrola hodnot odhalí překlepy.
- Uchování všech starších odečtů.
- Vybrat druh měřidla, zadat stav a datum odečtu.

<span class="lbl">Systém</span>
- Přehled měřidel: elektřina, plyn, studená a teplá voda + poslední stav.
- Formulář s nabídnutou předchozí hodnotou.
- Zadání aktuálního stavu a data odečtu.
- Nižší hodnota než minule → upozornění, nelze uložit.
- Uložení zapíše odečet, vypočítá spotřebu a aktualizuje přehledy.

---

<!-- _class: uc -->

# 9. UC-10 · Spotřeba energií a odhad nedoplatků (UG10)

<span class="lbl">Uživatel</span>
- Grafický přehled spotřeby po měsících a porovnání období.
- Odhad ročních nákladů vs. pravidelné zálohy.
- Upozornění při hrozícím nedoplatku.
- Přehledná historie odečtů ke kontrole.
- Přepínání mezi médii (elektřina, plyn, voda).

<span class="lbl">Systém</span>
- Grafy spotřeby jednotlivých energií za období.
- Porovnání záloh se skutečnou spotřebou a odhad vývoje.
- Při riziku nedoplatku zobrazí upozornění s odhadovanou částkou.
- Přepnutí média aktualizuje graf pro zvolené médium.

---

<!-- _class: uc -->

# 9. UC-11 · Společný nákupní seznam a košík (UG11)

<span class="lbl">Uživatel</span>
- Společný seznam, do kterého přidávají všichni.
- Automatický přepočet ceny při změně množství.
- Jasné rozlišení koupených a zbývajících položek.
- Převod zakoupených položek rovnou do výdajů.
- Úprava množství +/- a vymazání košíku po potvrzení.

<span class="lbl">Systém</span>
- Seznam: název, kategorie, kusy, cena/kus, celkem, autor.
- Přidání položky, kontrola množství > 0 a cena ≥ 0.
- Změna počtu kusů přepočítá cenu položky i košíku.
- Označení koupené + čas nákupu + možnost převodu.
- Převod otevře předvyplněný formulář výdaje; vymazání přes potvrzení.

---

<!-- _class: uc -->

# 9. UC-12 · Úklidový rozvrh a výměna směn (UG12)

<span class="lbl">Uživatel</span>
- Spravedlivý týdenní rozpis pro 4 zóny bytu.
- Přehled úkolů zón a zobrazení jiných týdnů.
- Vizuální potvrzení dokončení (animace konfet).
- Domluva výměny směny s jiným spolubydlícím.
- Člen potvrzuje jen vlastní směnu, správce spravuje všechny.

<span class="lbl">Systém</span>
- Týdenní rozpis 4 zón: jména, úkoly, stav splnění.
- Rozlišení oprávnění správce a běžného člena.
- Potvrzení zaznamená čas, označí směnu a zobrazí animaci.
- Pokus potvrdit cizí směnu → zamítnutí + jen připomínka.
- Žádost o výměnu → schválení/zamítnutí; schválení upraví rozpis a uloží historii.

---

# 10. Grafický návrh — Paleta

| Prvek | Barva |
|---|---|
| Pozadí | `slate-950` #020617 |
| Karty | `slate-900` #0f172a / `slate-850` |
| Ohraničení | `slate-800` #1e293b |
| Akcent | `emerald-500/600` #22c55e |
| Text | `slate-100` #f1f5f9 |
| Muted | `slate-400` #94a3b8 |
| Varování | `amber-400` |
| Chyba | `rose-400` |
| Info | `sky-400` |

---

# 10. Grafický návrh — Typografie a komponenty

- **Font:** Plus Jakarta Sans (`font-sans`), **mono:** JetBrains Mono (částky, IBAN, VS).
- **Nadpisy:** `font-extrabold`, `tracking-tight`, bez uppercase.
- **Tlačítka:** `rounded-xl`, primární emerald gradient.
- **Karty:** `rounded-2xl`, `bg-slate-900`, `border-slate-800`.
- **Formuláře:** `bg-slate-800`, focus `ring-emerald-500/40`.
- **Stavové štítky:** barevné pilulky. **Modaly:** `role="dialog"`, Esc / klik mimo.
- **Toasty:** vpravo dole, český text s entitou a částkou.

---

# 10. Grafický návrh — Dashboard

<img src="Images/dashboard.png" width="1100" />

---

# 10. Grafický návrh — Výdaje a platby

<img src="Images/vydaje-a-platby.png" width="1100" />

---

# 10. Grafický návrh — Vyrovnání

<img src="Images/vyrovnani.png" width="1100" />

---

# 10. Grafický návrh — Energie

<img src="Images/energie.png" width="1100" />

---

# 10. Grafický návrh — Nákupní košík

<img src="Images/nakupni-kosik.png" width="1100" />

---

# 10. Grafický návrh — Úklidové směny

<img src="Images/uklidove-smeny.png" width="1100" />

---

# 10. Grafický návrh — Nastavení

<img src="Images/nastaveni.png" width="1100" />

---

<!-- _class: lead -->
<!-- _paginate: false -->

# Děkujeme

### Team Spolubyt.cz

---

<!-- _class: lead -->
<!-- _paginate: false -->

# Testování use case

Cizí tým otestoval projekt při průchodu jednotlivých use case.

**Nenašel žádný problém.**
