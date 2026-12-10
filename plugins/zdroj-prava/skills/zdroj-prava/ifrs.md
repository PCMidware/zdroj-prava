# IFRS: podklady ke kategorii 12 (`ifrs`)

Podklad k postupu v `SKILL.md`, kategorie 12. Obsah vychází z metodiky IFRS správce právních rešerší (témata, terminologie, české
právo) a je doplněný podle zkušebních rešerší z 9. 12. 2026. Jde o snímek
k 9. 12. 2026 a vstupní bod, ne o hotovou odpověď: každý odstavec, předpis a rozhodnutí před použitím ověř nástroji
pro dané účetní období. Když nástroj vrátí něco jiného, řiď se nástrojem a rozdíl uveď v Rozsahu a omezeních.

## 1. Stupně agendových rozhodnutí IFRS IC

Totéž rozhodnutí bývá v databázi několikrát, po stupních. Výstup nástroje uvádí druh dokumentu; poznáš ho i podle začátku
`documentId`:

| documentId | Druh ve výstupu | Stav | Jak s ním zacházet |
|---|---|---|---|
| `ifrs:tad-…` | předběžné agendové rozhodnutí | návrh Výboru, běží lhůta připomínek | jen signál; uveď datum a že není konečné |
| `ifrs:adiasb-…` | agendové rozhodnutí ke schválení IASB | Výbor dokončil, předal IASB | není platné, dokud nevyjde v dodatku (Addendum) k IFRIC Update; IASB ho může odložit, odmítnout nebo zvolit novelu |
| `ifrs:ad-…` | agendové rozhodnutí IFRS IC | konečné | cituj; uveď měsíc a rok vydání |
| `ifrs:upd-…` | aktualizace agendového rozhodnutí | starší rozhodnutí přepsané (zatím pro IFRS 18) | cituj spolu s původním; platí od účinnosti nového standardu |
| `ifrs:dupd-…` | návrh aktualizace | Výbor dokončil, čeká na IASB | jako `adiasb-` |

Pravidla:
- Výstup k odstavci (`reserse_ifrs` se `standard` a `odstavec`, `reserse_souvisejici` s `druh: "agendove_rozhodnuti"`) stupně
  téhož rozhodnutí slučuje: nahoře poslední stupeň se stavem, pod ním řádek „stupně: předběžné … → … → konečné …“ (bez
  zdvojených konečných verzí – „Scope of the Requirement to Disclose Expenses by Nature“ má jen konečné 4/2026,
  dodatek k IFRIC Update 3/2026). **Cituj poslední stupeň se stavem**, dřívější stupně uveď nanejvýš jako historii.
  Rozhodnutí, které odstavec necituje, najdeš jen podle názvu (`reserse_ifrs` s `query`, frází z názvu v uvozovkách,
  `zdroj: "ifrs"`) nebo v seznamu ke standardu (`druh: "agendove_rozhodnuti"`).
- Aktualizace starších rozhodnutí pro IFRS 18 jsou u původních standardů (IFRS 8, IAS 7, IAS 41, IFRS 9, IAS 1), ne u IFRS 18.
- **Rozhodnutí předaná IASB (`adiasb-`) mají výsledek z IASB Update** (databáze má IASB Update leden 2025 – listopad 2026
  po položkách jednání a pracovní plán IASB k 10. 12. 2026). Pod stupni rozhodnutí je řádek „IASB <datum>: <výsledek> –
  „<věta z IASB Update>“ (documentId `ifrs:IASB-Update-…`)“: nevznesla námitku (potvrzeno, rozhodnutí se zveřejní), vznesla
  námitku, odložila, zvažuje či navrhuje novelu standardu, projednala stažení; pod tím stav z pracovního plánu („další krok
  „Agenda Decision“, očekáváno December 2026“). Totéž `reserse_dokument` s `ifrs:adiasb-…` („Co o rozhodnutí rozhodla IASB“).
  Výsledek cituj s datem jednání a odkazem na položku IASB Update; kde je jen plán (předáno 11/2026, prosincové jednání
  v databázi není) nebo výstup hlásí „bez výsledku v IASB Update“, napiš, že konečný stav databáze nezná, a „stav ověřte na
  ifrs.org (IASB Update, pracovní plán)“ – závěr na něm nestav. Klasifikace výsledku je strojová podle věty z IASB Update:
  u nejasných případů si položku přečti (`reserse_dokument`).
- Příklad: **Presentation of Taxes or Other Charges that Are Not Tax Expense or Tax Income Applying IAS 12** (IFRS 18):
  předběžné `tad-2025-11`, předáno IASB `adiasb-2026-03`; IASB Update: 19. 5. 2026 rozhodnutí odloženo a IASB zvažuje novelu
  IFRS 18 (spolu s aktualizacemi `adiasb-2026-03-updates…` – Presentation of payments on non-income taxes, Classification of
  tonnage taxes), 21. 7. 2026 navrhuje novelu IFRS 18 (daně jako přímá náhrada daně z příjmů), 23. 9. 2026 návrh novely
  připraven k hlasování; plán k 10. 12. 2026: další krok Exposure Draft (prosinec 2026). Prezentace takových daní od roku 2027
  je proto otevřená otázka, ne pravidlo.
- Pokrytí: databáze má agendová rozhodnutí z anotací edice 2026 a z vydání IFRIC Update **do listopadu 2026** (konečná,
  předběžná, předaná IASB, aktualizace a „IFRIC Update – ostatní“). V Rozsahu a omezeních uveď „IFRIC Update září <rok před
  obdobím> až listopad 2026 (databáze)“; novější vydání databáze nemá.

## 2. Projekty IASB, PIR a TRG v databázi

Nezávazné, ale ukazují záměr IASB a praxi. Seznam ke standardu: `reserse_ifrs` se `standard` a `druh: "materialy"` (s `odstavec`
jen materiály, které odstavec citují; totéž `reserse_souvisejici` s `druh: "materialy"`). Fulltext `reserse_ifrs` s `query`
a `standard`, `zdroj: "ifrs"`, např. `"post-implementation review"`, `"feedback statement"`, `"exposure draft"`,
`"Transition Resource Group"`.

| Druh | V databázi (stav 9. 12. 2026) |
|---|---|
| PIR (poimplementační přezkum) | IFRS 3 (2014–2015), IFRS 8 (2012–2013), IFRS 9 klasifikace a oceňování (zpráva 12/2022), IFRS 9 znehodnocení (žádost 2023, zpráva 2024), IFRS 12 (2020–2022), IFRS 13 (2017–2018), IFRS 15 (žádost 2023, zpráva 9/2024), IFRS 16 (žádost 2025, **zpráva 11/2026**: k době trvání leasingu IASB nic dalšího dělat nebude), IFRS 7 zajišťovací účetnictví (žádost 2026) |
| TRG | IFRS 15 (shrnutí zasedání 7/2014–11/2015, přehled podání), IFRS 17 (přehled podkladů) |
| Návrhy novel a projekty | návrhy (ED) a shrnutí projektů, např. IAS 37 Provisions—Targeted Improvements (ED 11/2024), Koncepční rámec, IFRS 18, IFRS 19 |
| IASB Update | leden 2025 – listopad 2026 po položkách jednání (162; `ifrs:IASB-Update-RRRR-MM-NN-…`, datum jednání), jen výňatky |
| Pracovní plán IASB | stav k 10. 12. 2026 (36 projektů: typ, další krok, očekávané datum, připomínky, související standardy; `ifrs:IASB-Work-plan-2026-12-10`) |
| Stránky projektů IASB | k 10. 12. 2026: Equity Method, PIR IFRS 15, PIR IFRS 16, Rate-regulated Activities (`ifrs:IASB-Project-…`) |

Seznam materiálů ke standardu (`druh: "materialy"`) začíná projekty pracovního plánu k tomu standardu („Pracovní plán IASB
(stav k 10. 12. 2026) – projekty k IFRS 16: Leases—Targeted Improvements … další krok Review Research (očekáváno Q2 2027)“);
v seznamu jsou i stránky projektů a položky IASB Update ke standardu. Stav probíhajícího projektu cituj s datem plánu
(„podle pracovního plánu IASB k 10. 12. 2026“) a s omezením, že novější stav databáze nemá (IASB Update po listopadu 2026,
plán po 10. 12. 2026). PIR uzavřený zprávou (feedback statement) cituj jako uzavřený. Zápisy TRG k IFRS 15 jsou navázané
i na odstavce uvedené v hranatých závorkách za odstavci US GAAP („606-10-25-14(b) [22(b)]“) a podle tématu (stand-ready →
odst. 26 písm. e); výstup „k odst. 26 podle tématu“).

## 3. Rozdíly českého a anglického znění

Obě jazykové verze jsou v právu EU rovnocenné, anglická je původní text IASB. Nástroj u odstavců z této tabulky přidá řádek
„⚠ České znění se liší od anglického (…)“; u jiných odstavců rozdíly nehlásí – kde na formulaci závěr stojí, porovnej obě
znění sám. U odstavců z tabulky vždy čti `jazyk: "obe"`, cituj obě znění a rozdíl uveď. Kde se nabízí přísnější nebo užší čtení, vycházej
z anglického znění a výkladu IASB, ESMA a dozorců.

| Odstavec | CS | EN | Důsledek |
|---|---|---|---|
| IFRS 16 odst. B34 | „pouze s nepodstatnou sankcí“ | „with no more than an insignificant penalty“ | EN zahrnuje i ukončení bez sankce. „Sankce“ není jen smluvní pokuta: podle agendového rozhodnutí 11/2019 jde o ekonomickou sankci (stěhování, ztracené nevratné investice) |
| IFRS 15 odst. 26 písm. e) | „nespecifikované aktualizace softwaru, které se poskytují v okamžiku, kdy jsou k dispozici“ | „unspecified updates to software that are provided on a when-and-if-available basis“ | CS vypouští nejistotu, zda aktualizace vůbec budou („and-if“), na které stojí povaha služby připravenosti (stand-ready, TRG 1/2015) |
| IFRS 16 odst. B41 písm. b), 5 písm. b) | překlepy „kde dni zahájení“, „(viz v odstavce B3–B8)“ | — | při doslovné citaci doplň [sic] |
| IAS 32 odst. 42 | „lze kompenzovat … jen tehdy“; v písm. a) chybí „okamžitě“ | „shall be offset … when, and only when“; „currently“ | EN je povinnost; „okamžitě vymahatelné“ obnovuje AG38B |
| IAS 32 odst. 45 | „vyrovnat nebo jinak na základě smlouvy eliminovat“ | „by contract or otherwise“ | EN zahrnuje i zákonné započtení (§ 1982 OZ) |
| IAS 32 odst. 49 | „obvykle nejsou splněny, a započtení tedy není možné“; písm. c) „nezaručené finanční závazky“ | „generally not satisfied and offsetting is usually inappropriate“; „non-recourse“ | CS kategoričtější; c) = závazky bez postihu |
| IAS 12 odst. 35 | „jasně vyplývá“, „další důkaz“ | „strong evidence“, „convincing other evidence“ | CS oslabuje test; ESMA a dozorci vycházejí z „convincing“ |
| IAS 12 odst. 47 | „platných ke konci účetního období“ | „enacted or substantively enacted“ | CS nemá „v podstatě uzákoněno“; výklad odst. 48; u české novely úsudek podle fáze legislativního procesu |
| IAS 12 odst. 82 | „důkaz dokládající jeho uznání“ | „the nature of the evidence supporting its recognition“ | zveřejňuje se povaha důkazu (EECS/0127-05: popis procesu nestačí) |
| IAS 8 odst. 28 (do 2026) | jedna podmínka (dopad na budoucí období) | tři alternativní případy | rozhoduje širší EN |
| IAS 8 odst. 30 (do 2026) | „vydány, ale dosud nejsou platné“ | „issued but is not yet effective“ | rozhoduje účinnost: IFRS 18 je v EU platný od 8. 3. 2026, účinný od 2027, odst. 30 se na něj za rok 2026 vztahuje |
| IAS 1 odst. 45, 85A–85B (do 2026) | „způsob zveřejnění“, „zveřejňuje mezisoučty“ | „presentation“, „presents subtotals“ | prezentace ve výkazu, ne příloha |
| IAS 1 odst. 46 (do 2026) | „bude navazovat na předchozí“ | „is likely to continue“ | EN žádá, aby nové uspořádání pravděpodobně trvalo |
| IAS 34 odst. 10 | „mezisoučty v každém ze sloupců“ | „each of the headings and subtotals“ | CS vynechává nadpisy; podstatné pro pololetí v prvním roce IFRS 18 |
| IFRS 18 odst. 24 | „zveřejňuje“ (další mezisoučty) | „present“ | prezentace ve výkazu, ne příloha |
| IFRS 18 odst. 41 (úvodní věta) | „Pokud by to vedlo k nezohlednění konkrétních požadavků …, musí“ | „Unless doing so would override specific … requirements, … shall“ | CS obrací smysl: zásady agregace platí, pokud nepřebíjejí konkrétní požadavky |
| IFRS 18 odst. 53 (úvodní věta) | „Mimo případy uvedené v odstavcích 55–58, účetní jednotka, která má specifickou hlavní podnikatelskou činnost, klasifikuje…“ | „Except as required by paragraphs 55–58 for an entity that has a specified main business activity, an entity shall classify…“ | CS obrací smysl: odst. 53 platí pro všechny, výjimky jsou pro specifickou hlavní činnost |
| IFRS 18 odst. C4 | „zveřejní … každou položku“ | „present … each heading it expects to use“ | v mezitímní závěrce prvního roku nadpisy (kategorie) a mezisoučty, ne každá položka |

Další pojmy:
- **„Komentář“** v českém znění IFRS = **příloha účetní závěrky** (notes; např. IAS 1 odst. 16, IFRS 18 odst. C1), ne komentář
  vedení ani odborný komentář. Dotaz „co uvést v komentáři“ je dvojznačný: ujasni si, zda jde o přílohu, nebo o výroční
  zprávu (zprávu vedení).
- Obecně: CS „zveřejnit“ často překládá EN „present“ (výkaz) i „disclose“ (příloha). U otázky prezentace × zveřejnění vždy
  porovnej EN.
- Termíny praxe × české znění EU × EN: odúčtování = vynětí (derecognition), konstruktivní závazek = mimosmluvní závazek
  (constructive obligation), doba nájmu = doba trvání leasingu (lease term), RoU = aktivum z práva k užívání, IBR =
  přírůstková výpůjční úroková míra nájemce, principál/agent = odpovědný subjekt/zástupce, amortizovaná hodnota = naběhlá
  hodnota, ztrátové smlouvy = nevýhodné smlouvy, dočasné rozdíly = přechodné rozdíly, CGU = penězotvorná jednotka,
  measurement period = dokončovací období, vesting = rozhodné podmínky, události po rozvahovém dni = události po skončení
  účetního období, účetní politiky = účetní pravidla, MPM = měřítka výkonnosti definovaná vedením, Pillar Two = modelová
  pravidla druhého pilíře, netting = započtení/kompenzace.

## 4. České právo k IFRS: kontrolní seznam

České právo jen tam, kde na něm závisí závěr podle IFRS, nebo se na ně uživatel ptá. Hloubka podle `SKILL.md`, kategorie 12
(předpis a vrcholná judikatura, je-li argumentem úsudku). Každé ustanovení ověř `reserse_paragraf` (i znění k rozhodnému
dni a budoucí znění) a výklad označ k ověření právníkem nebo daňovým poradcem.

| IFRS | Český předpis | Na co dát pozor |
|---|---|---|
| kdo musí nebo smí IFRS použít | zák. č. 563/1991 Sb. **§ 19a** (odst. 1 emitent; odst. 7 a 8 dobrovolně při konsolidaci podle IFRS), **§ 23a** (odst. 1 konsolidovaná závěrka emitenta, odst. 2 dobrovolně), § 1d odst. 4 (legislativní zkratka „mezinárodní účetní standardy“); nařízení (ES) č. 1606/2002 čl. 4 | jen regulovaný trh: na BCPP Prime a Standard Market, ne START a Free Market. Dceřiná společnost používá IFRS obvykle jen v podkladech pro konsolidaci; úsudky se pak posuzují za skupinu. Nový zákon o účetnictví (sněmovní tisk 63/10) – ověř Legislativní proces |
| IFRS 16 odst. B34 (vymahatelné období, ekonomická sankce) | OZ **§ 2220 odst. 1 a 2** (změna věci jen se souhlasem; vyrovnání za zhodnocení; bez souhlasu odstranit, jinak výpověď bez výpovědní doby), **§ 2225 odst. 2** (nájemce odnese, co vložil), **§ 2231** (nájem nemovité věci na dobu neurčitou, výpověď 3 měsíce) **× § 2302, 2312** (prostor sloužící podnikání: 6 měsíců, z vážného důvodu 3; přednost před § 2231), **§ 2314** (námitky proti výpovědi), **§ 2315** (náhrada za zákaznickou základnu) | vyrovnání (§ 2220) a odnětí věcí (§ 2225) **snižují sankci nájemce**; zjisti, zda je smlouva nevylučuje. Zda je sklad či celá budova „prostorem sloužícím podnikání“, posoudí právník; závěr podle B34 na tom obvykle nestojí (rozhoduje smluvní výpovědní doba a ekonomická sankce) |
| IFRS 15 odst. 10, 37 (vymahatelnost smlouvy, nárok na úhradu za dosavadní plnění) | OZ (smlouva o dílo § 2586 a násl., odstoupení § 2001 a násl., výpověď, náhrada) | nárok na úhradu při ukončení z důvodu na straně zákazníka plyne ze smlouvy a zákona; zjisti smluvní ujednání |
| IAS 32 odst. 42, 45, AG38B–AG38D (právo na započtení i v insolvenci) | OZ **§ 1982–1991** (§ 1983 podmíněné prohlášení se nepřihlíží, § 1985 účet, § 1987 způsobilé pohledávky, § 1991 ujednání), § 1961–1962 (čas plnění), § 2680, § 2674 (vklad, účet), § 2399 odst. 2 (předčasné vrácení úvěru); insolvenční zákon **§ 140 odst. 2–4**, **§ 250**; jen úpadek klienta § 122 odst. 3, § 324 odst. 3; úpadek banky § 367–368; zák. č. 374/2015 Sb. § 81b | AG38B žádá vymahatelnost při úpadku obou stran: posuď zvlášť úpadek klienta a banky; obchodní podmínky bank započtení klientem často vylučují |
| IAS 37 odst. 10, IAS 19 (právní závazek, odstupné) | OZ, zákoník práce (odstupné § 67) | — |
| IAS 32, IFRIC 2 (závazek × vlastní kapitál) | zákon o obchodních korporacích | omezení výplat a zpětného odkupu |
| IAS 12 odst. 34–36, 47–48 (ztráty, sazba) | zák. č. 586/1992 Sb. **§ 21 odst. 1** (sazba 21 %), **§ 34 odst. 1** (odpočet daňové ztráty: 5 následujících zdaňovacích období, zpětně 2 předcházející do 30 mil. Kč), **§ 38na** (omezení při podstatné změně ve složení osob) | časové okno využití ztráty po ročnících; „v podstatě uzákoněno“ = fáze legislativního procesu (Legislativní proces). Judikatura k § 34 jen tehdy, když na výkladu závěr stojí |
| IFRIC 23, IAS 12 odst. 88, IAS 37 (nejistý daňový postup, penále, úroky) | daňový řád **§ 251** (penále 20 % z doměřené daně; odst. 4 ne z dodatečného přiznání), **§ 251a** (úrok z doměřené daně), **§ 252** (úrok z prodlení), § 2 odst. 5 (příslušenství daně), § 148 (lhůta pro stanovení daně), § 259a–259c (prominutí příslušenství); ZDP § 25 odst. 1 písm. f) (penále a úroky nejsou daňovým výdajem), § 23 odst. 7 (převodní ceny); usnesení rozšířeného senátu NSS ze dne 24. 11. 2015, č. j. **4 Afs 210/2014-57**, č. 3348/2016 Sb. NSS (penále má povahu trestu, úrok z prodlení je ekonomická náhrada) | povaha penále a úroku je argument pro volbu IAS 12 × IAS 37 (agendové rozhodnutí 9/2017), ne rozhodující pravidlo; úplný průchod judikatury k § 251 a 252 se nedělá |
| IAS 34 (pololetní zpráva), výroční finanční zpráva | zák. č. 256/2004 Sb. § 119 (pololetní zpráva do 3 měsíců), § 118 (výroční do 4 měsíců) | § 119 odst. 4 odkazuje na nařízení 1126/2008, dnes 2023/1803 |

## 5. Tematická mapa

Vstupní body ve znění EU ke dni 30. 7. 2025 (období 2026). U jiného období čísla ověř: novely vkládají odstavce a IAS 1 od
2027 nahrazuje IFRS 18. V závorce termíny českého znění pro `query` se `zdroj: "eu"`.

| Téma | Standard a odstavce | Výklad, rozhodnutí, ESMA |
|---|---|---|
| Identifikace leasingu | IFRS 16 odst. 9, B9–B31 („identifikovaného aktiva“, „právo kontrolovat užívání“) | agendová rozhodnutí u B19–B24 (substituce 3/2023, podpovrchová práva 6/2019, větrná farma 11/2021, baterie 2026) |
| Doba trvání leasingu | IFRS 16 odst. 18, 19, 20–21, B34, B35, B37–B41 („doba trvání leasingu“, „vymahatelná“, „zdokonalení předmětu nájmu“); odst. 5, 7 písm. b), 8; IAS 16 odst. 56 písm. d), 57; IFRS 16 odst. 59 písm. b) bod ii), B50; IAS 1 odst. 122 | BC87–BC97, BC127–BC128, BC156–BC157, BC184–BC185; příklad 13 a 23A–23C (23A: roční výpověď jako krátkodobý leasing jen bez ekonomické sankce); agendové rozhodnutí 11/2019 (výňatky u B34 a B37 – čti celé); PIR IFRS 16 zpráva 11/2026; ECEP 2019, EECS/0121-03, EECS/0123-05. Nové určení vymahatelného období po pozdější investici standard výslovně neupravuje – uveď jako výklad z B34 a rozhodnutí 2019. U nabytého podniku IFRS 3 odst. 28A–28B |
| Uznání a ocenění u nájemce, modifikace | IFRS 16 odst. 22, 26, 44 | nevratná DPH 9/2021, IBR 9/2019, odpuštění plateb 9/2022 |
| Smlouva, závazky k plnění, licence software | IFRS 15 odst. 9–10, 22, 26 písm. e) (pozor CS/EN), 27–30 (rozhoduje 29 písm. b)), B52–B63 (B54 písm. b) hostovaný software, B58, B59A, B61) („závazek k plnění“, „odlišitelné“, „licence“) | BC116J–BC116L (odlišitelnost, Clarifications 2016), příklad 11 případy A–D, příklady 54–56 (u ERP, které umí upravit jen dodavatel, příklad 56); agendová rozhodnutí 1/2019 (assessment of promised goods), 3/2019 (přístup k softwaru v cloudu = SaaS), 3/2021 (IAS 38 konfigurace v cloudu), 5/2022 (prodejce softwaru, principál × agent); TRG 1/2015 (stand-ready, nespecifikované aktualizace); PIR IFRS 15 2024; ECEP 2025 oddíl o výnosech (B19, odst. 123–126), EECS/0120-01, EECS/0122-04 |
| Plnění v čase, nárok na úhradu | IFRS 15 odst. 35, 37, B9–B13 („průběžně“, „právně vymahatelný nárok na úhradu“) | agendová rozhodnutí 3/2018 Right to payment for performance completed to date, Revenue recognition in a real estate contract |
| Transakční cena, alokace, náklady smlouvy | IFRS 15 odst. 47, 50, 73–80, 91 | — |
| Principál × agent | IFRS 15 odst. B34–B38 („odpovědný subjekt“, „zástupce“) | 5/2022 |
| Finanční nástroje | IFRS 9 odst. 4.1.1–4.1.2A, B4.1.7 (klasifikace), 5.5.1, 5.5.3, 5.5.15, B5.5.17 (ECL), 5.4.3 (modifikace), 3.2.3, 3.3.1 (vynětí), 6.1.1 (zajištění) | PIR IFRS 9 (2022, 2024) |
| Závazek × vlastní kapitál | IAS 32 odst. 11, 15, 16A | — |
| Započtení | IAS 32 odst. 42–50, AG38A–AG38F; IFRS 7 odst. 13A–13F, B40–B41; IAS 1 odst. 32–33 (od 2027 IFRS 18 odst. 44) | BC79–BC101 (BC82–BC84 „currently“), IFRS 7 BC24G–BC24I; agendové rozhodnutí 3/2016 Offsetting and cash-pooling; ECEP 2026 (riziko likvidity), EECS/0121-08 |
| Rezervy | IAS 37 odst. 10, 14–16, 23, 36, 40, 66, 70, 86, 92 („současný závazek“, „mimosmluvní závazek“, „nejlepší odhad“) | ED Provisions—Targeted Improvements 11/2024 (jen signál) |
| Poplatky | IFRIC 21 odst. 8 | rozhodnutí i k IAS 37 |
| Odložená daň, ztráty | IAS 12 odst. 5, 15, 24, 27–31, 34–36 (pozor CS/EN odst. 35), 44 (investice do dceřiné společnosti), 47–48, 53, 74 (zápočet ODP a ODZ jen u téže zdaňované jednotky), 81 písm. e), 82 („přechodné rozdíly“, „odložená daňová pohledávka“) | agendová rozhodnutí 5/2014 (ztrátová jednotka), 6/2005 (pravděpodobnost po částech); prohlášení ESMA32-63-743 (15. 7. 2019); EECS/0126-03, 0117-11, 0213-10, 0216-14, 0127-05 (povaha důkazu, odst. 82) |
| Nejistý daňový postup, penále a úroky | IFRIC 23 odst. 9–14, A4–A5; IAS 12 odst. 4A, 46, 79–80, 88; IAS 37 odst. 14, 86; IAS 1 odst. 122, 125 („nejistý daňový postup“) | IFRIC 23 BC9, IE4–IE6; agendová rozhodnutí 9/2017 (úroky a penále: IAS 12 nebo IAS 37, ne volba), 9/2019 (prezentace jako splatná daň); u IFRS 18 Presentation of Taxes (oddíl 1, otevřené); EECS/0111-06 (změna odhadu, ne chyba) |
| Pillar Two | IAS 12 odst. 4A, 88A–88D („modelová pravidla druhého pilíře“) | — |
| Trvání podniku, klasifikace závazků (do 2026) | IAS 1 odst. 25, 69–76ZA; IAS 10 odst. 14 | od 2027 IAS 8 odst. 6A–6N a IFRS 18 |
| Prezentace od 2027 | IFRS 18 odst. 24, 41, 47, 52, 53 (pozor CS), 59, 69–74, 96, 117–125 (MPM), B113–B142 | BC328–BC390 (MPM), IE Part I Note 2 (`druh: "priklady"`, `odstavec: "Note 2"`), příklady II-1 až II-4 (`"příklad II-1"`); agendová rozhodnutí k IFRS 18 (řada předběžných a předaných IASB – oddíl 1); prohlášení ESMA 17. 2. 2026 oddíl III, ECEP 2026 oddíl 4, Pokyny ESMA k APM a Q&A 2775 a 1884 (v databázi, fulltext `zdroj: "esma"`) – Pokyny k APM platí i od 2027 vedle IFRS 18 |
| Přechod na IFRS 18 | IFRS 18 odst. C1–C8 (pro 2027 C2 a C5 ve znění 2026/2694 mimo konsolidaci – nástroj připojí text), 31 (srovnávací údaje i k MPM), 37 (třetí výkaz o finanční pozici); čl. 2 nařízení 2026/338 („nejpozději“ – předčasné použití přípustné); IAS 8 odst. 19–20, 28, 30–31; „jakmile použije IFRS 18“: IAS 7 odst. 64, IAS 8 odst. 54J, IAS 33 odst. 74F, IAS 34 odst. 61, IFRS 7 odst. 44KK; IAS 34 odst. 2, 10 (pozor CS), 28, 43; IAS 8 odst. 6A–6N (od 2027 „Základna pro sestavování účetní závěrky“) | BC414–BC423; aktualizace šesti starších rozhodnutí pro IFRS 18 (oddíl 1) |
| Výběr účetního pravidla, změny, chyby | IAS 8 odst. 10–12 (jen při absenci výslovné úpravy), 13 (konzistence), 14, 19–20, 32, 41–42 | — |
| Konsolidace, kombinace, přidružené podniky | IFRS 10 odst. 5, 7, B2, B86; IFRS 3 odst. 3, 18, 28A–28B, 32, 45, B7; IAS 28 odst. 3, 5, 16, 40 | — |
| Znehodnocení | IAS 36 odst. 9, 18, 59, 80, 104, 110 („penězotvorná jednotka“, „zpětně získatelná částka“) | — |
| Ostatní | IAS 19 odst. 8, 9, 57, 159; IAS 21 odst. 8A, 9, 21, 23, 57A; IAS 16 odst. 7, 43, 50, 56; IAS 38 odst. 21, 57, 97; IAS 2 odst. 9–10, 28; IAS 20 odst. 7, 12, 24; IFRS 13 odst. 9, 24, 72; IFRS 2 odst. 10, 19; IFRS 5 odst. 6, 15; IFRS 1 odst. 6, 7, D1; IFRS 17 odst. 22, B67 a čl. 2 nařízení (roční kohorty); IAS 24 odst. 9, 18; IAS 7 odst. 44H (financování dodavatelů) | — |

## 6. Doplňující fakta podle tématu (Krok 4)

| Téma | Na co se zeptat |
|---|---|
| leasing (IFRS 16) | doba a výpovědní práva každé strany, smluvní sankce, investice do předmětu nájmu (souhlas pronajímatele, odnímatelnost, doba použitelnosti), náklady stěhování a význam aktiva, opce, akvizice dceřiné společnosti |
| výnosy, software (IFRS 15) | licence on-premise × SaaS (může zákazník software převzít), rozsah úprav na míru a kdo jiný je umí, aktualizace a podpora, platební podmínky a nárok na úhradu při ukončení, samostatné prodejní ceny |
| odložená daň (IAS 12) | historie ztrát, ročníky a propadnutí ztrát, zdanitelné přechodné rozdíly, prognóza a její dosavadní spolehlivost, změna vlastníků (§ 38na ZDP) |
| nejistý daňový postup (IFRIC 23) | stav kontroly nebo řízení, rozdělení pravděpodobností výsledků (ne jedno číslo), penále a úroky, převodní ceny |
| IFRS 18, MPM | kotovaná skupina, předčasné použití, ukazatele ve veřejné komunikaci (výroční zpráva, prezentace pro investory), pololetní zpráva |
| započtení | kdo má vůči komu pohledávky (skupina, tatáž banka), smluvní ujednání o započtení, splatnost vkladu a úvěru |
