# Znalostní mapa zdroje: vlastní právní databáze

Platí, když `reserse_stav` hlásí „Zdroj: vlastní právní databáze“ (konektor Zdroj práva). Stav k 9. 12. 2026. Přesný rozsah dat vždy uvádí `reserse_stav`.

## Co databáze obsahuje

| Oblast | Zdroj | Rozsah | Nástroje |
|---|---|---|---|
| Předpisy ČR | e-Sbírka (otevřená data) | všechna konsolidovaná znění (minulá, aktuální, budoucí); předpisy bez konsolidovaného znění (sdělení, oznámení, usnesení, rozhodnutí, nálezy ÚS, mezinárodní smlouvy aj.) ve vyhlášeném znění, ve výsledcích hledání označené „[vyhlášené znění]“ | `reserse_paragraf` (s `datum` znění k danému dni), `reserse_hledat`, `reserse_dokument`, `reserse_sbirka` |
| Novely paragrafu, chystané změny | e-Sbírka, Poslanecká sněmovna | novely po paragrafech; návrhy v projednávání (10. období) podle měněného předpisu | `reserse_souvisejici` (`novely`, `legislativni_proces`) |
| Důvodové zprávy | sněmovní tisky od 3. období (1998) | oddíly k paragrafům (u nových zákonů spárované s čísly ve Sbírce, u novel podle bodů návrhu) | `reserse_souvisejici` (`duvodove_zpravy`), `reserse_dokument` (`dz:…`) |
| Právo EU | EUR-Lex / CELLAR | primární právo (SEU, SFEU, Listina základních práv EU, protokoly a prohlášení; `reserse_eu` se zkratkami `SEU`, `SFEU`, `Listina EU`), předpisy v platnosti s českým textem (některé chybí, např. nařízení č. 1182/71 o lhůtách), konsolidovaná znění, recitály, judikatura SDEU a od 9. 12. 2026 i česká stanoviska a názory generálních advokátů (ve výstupu „[stanovisko generálního advokáta – není rozhodnutí soudu]“, řazena za rozhodnutími; cituj jako stanovisko GA, ne jako judikaturu) | `reserse_eu` (článek i „recitál 63“), `reserse_dokument` (`eu:…`), `reserse_souvisejici` („GDPR čl. 15“: judikatura a metodika) |
| Judikatura | ÚS (NALUS), NS (databáze rozhodnutí NS od roku 1993 a Sbírka soudních rozhodnutí a stanovisek), NSS a krajské soudy ve správním soudnictví (vyhledávač NSS) | ÚS všechna rozhodnutí (nálezy, stanoviska pléna, usnesení, asi 105 tis.); NS asi 169 tis. (rozhodnutí a stanoviska, u rozhodnutí ze Sbírky číslo Sbírky a právní věta); NSS asi 85 tis.; další soudy asi 85 tis. (krajské soudy ve správním soudnictví z vyhledávače NSS – **starší než 2012-10 zatím neúplné** – a rozhodnutí jiných soudů ze Sbírky NS); **rozhodnutí okresních, krajských (v civilních a trestních věcech) a vrchních soudů z rozhodnuti.justice.cz zatím nejsou** (stahují se) – aktuální počty v `reserse_stav` | `reserse_souvisejici` (`judikatura`), `reserse_hledat` (`judikatura: true`), `reserse_dokument` (`jud:…`) |
| Metodika správních orgánů | GFŘ (pokyny řady D, informace a metodiky, příspěvky KV KDP, pokyny MF), ÚOOÚ (rozhodnutí, kontroly, metodiky, stanoviska, výklady, EDPB česky), ERÚ (výkladová stanoviska a důležitá sdělení 2012–2025, metodiky a zásady cenové regulace II.–VI. regulačního období, časté dotazy) | GFŘ 2 217, ÚOOÚ 1 487, ERÚ 185 dokumentů (stanoviska a sdělení 36, metodiky a zásady 13, časté dotazy 136) | `reserse_metodika` (`zdroj: "eru"`), `reserse_souvisejici` (`metodika`), `reserse_dokument` (`met:…`) |
| Správní praxe dalších úřadů (regulátoři) | ÚOHS (sbírky rozhodnutí), ČNB (stanoviska a odpovědi na dotazy, dohledová sdělení a benchmarky, pravomocná rozhodnutí, Věstník ČNB), finanční arbitr (nálezy 2012–2026), FAÚ (metodické pokyny, stanoviska, rozhodnutí o přestupcích), Celní správa (metodické informace), MF (Finanční zpravodaj, Cenový věstník 2003–2026, stanoviska k cenám), ČTÚ (Telekomunikační a Poštovní věstník), MZd (věstník, opatření a rozhodnutí, metodiky), MV (Věstník vlády pro orgány krajů a obcí), MSp (Sbírka instrukcí a sdělení), ČÚZK (pokyny, stanoviska ke katastrální vyhlášce), NÚKIB, MPSV, MMR (portál o veřejných zakázkách), věstníky MŽP, MD, MŠMT a MZe a ÚPV (databáze správních a soudních rozhodnutí: asi 14 tis. rozhodnutí 1999–2026 – I. stupeň, předseda ÚPV o rozkladu, soudy ČR, Soudní dvůr EU; ochranné známky, patenty, užitné a průmyslové vzory, SPC) | počty po úřadech a kategoriích v `reserse_regulator` bez parametrů a v `reserse_stav`; ÚOHS, rozhodnutí ČNB a Věstník ČNB se doplňují | `reserse_regulator`, `reserse_souvisejici` (`regulatori`), `reserse_dokument` (`reg:…`) |
| Místní předpisy | Sbírka právních předpisů územních samosprávných celků a některých správních úřadů (sbirkapp.gov.cz) | 76 676 záznamů: obecně závazné vyhlášky (asi 68 tis.) a nařízení (asi 8 tis.) obcí a krajů a nařízení SVS, ÚKZÚZ a AOPK ČR; 138 zveřejňovaných aktů (pozastavení účinnosti MV, nálezy ÚS, smlouvy o ochraně území …); účinné, zrušené i dosud neúčinné | `reserse_usc`, `reserse_souvisejici` (`usc`), `reserse_dokument` (`usc:…`) |
| Energetická regulace | ERÚ (eru.gov.cz): Energetický regulační věstník 2001–2026 a pravomocná rozhodnutí 2011–2026 | věstník 332 aktů (cenová rozhodnutí 244 do 2024, cenové výměry 27 od 2025, rozhodnutí podle nařízení 2017/460 7, zprávy 50, ostatní 4); pravomocná rozhodnutí asi 5 900 (hlavně sankční, I. i II. instance, opatření k nápravě, certifikace) – počet a podíl rozhodnutí s celým textem v `reserse_stav` | `reserse_eru`, `reserse_souvisejici` (`eru`), `reserse_dokument` (`eru:…`) |
| IFRS (mezinárodní účetní standardy) | EUR-Lex (IFRS přijaté EU), IFRS Foundation (ifrs.org), ESMA, EFRAG | texty EU česky i anglicky: nařízení (ES) č. 1126/2008 (původní a 24 konsolidovaných znění 2008–2023; znění k 1. 1. 2022 je ve zdroji neúplné a nástroj ho nevybírá), nařízení (EU) 2023/1803 (původní, 6 konsolidovaných znění 2023–2026, 10 pozměňujících nařízení – 2026/2694 o IFRS 19 zatím mimo konsolidaci –, opravy) a 1606/2002, po odstavcích (`5.5.17`, `B34`); IFRS Foundation edice 2026 Required a Issued: standardy IASB, Basis for Conclusions, příklady a pokyny s anotacemi [Refer], agendová rozhodnutí IFRS IC z anotací a z vydání IFRIC Update **do listopadu 2026** (292 konečných, 21 předběžných, 20 předaných IASB ke schválení, 6 aktualizací pro IFRS 18 a 2 návrhy aktualizací; s vazbami na odstavce), PIR (IFRS 3, 8, 9, 12, 13, 15, 16 – zpráva 11/2026, IFRS 7 zajištění), TRG (IFRS 15 2014–2015, IFRS 17 přehled podkladů), návrhy novel a shrnutí projektů – **jen výňatky do 3 000 znaků na volání**; ESMA (výtahy EECS rozdělené na 326 rozhodnutí, ECEP 2012–2026, prohlášení, zprávy, dopisy, **Pokyny ESMA k alternativním ukazatelům výkonnosti (APM)** česky i anglicky a **Q&A ESMA k APM** – mj. 2775 k IFRS 18 a MPM, 1884 ke změnám APM); EFRAG stav přijetí v EU (zpráva 9. 12. 2026, jen fakta). **Nejsou:** IASB Update, pracovní plán IASB a stránky probíhajících projektů (osud rozhodnutí předaných IASB a stav projektů databáze nezná – „stav ověřte na ifrs.org“), EY International GAAP a publikace Big 4 | `reserse_ifrs`, `reserse_souvisejici` (`"IFRS 16 odst. 18"`), `reserse_dokument` (`ifrs:…`) |

**Nejsou** v ní komentáře, odborné články, knihy ani vzory: `reserse_souvisejici` s `druh: "komentare"`,
`"clanky"`, `"dalsi_knihy"` nebo `"vzory"` vrací chybu „zatím nejsou … uveďte jako omezení“.
Vše, co v databázi je, je čitelné celé.

## Důsledky pro úrovně rešerše

- **Úroveň 2** (předpis a výklad): komentáře nejsou. Uveď v Rozsahu rešerše „Komentáře ve zdroji nejsou“.
  U daňových dotazů projdi místo nich metodiku GFŘ (`reserse_metodika`), u ochrany osobních údajů metodiky
  a stanoviska ÚOOÚ a EDPB; výslovně je označ jako metodiku správního orgánu, ne jako komentář.
  Rozhodnutí úřadů (ÚOHS, ERÚ, ČNB, nálezy finančního arbitra): vazby k paragrafu jsou strojové a nemusí být úplné, proto vždy
  i fulltext; předvýběr a počet celých textů (na úrovni 2 celá 3–5 nejrelevantnějších) podle SKILL.md (Úroveň rešerše –
  Rozhodnutí úřadů). Soudní rozhodnutí citovaná v nich uveď jako „podle rozhodnutí …, v databázi neověřeno“.
- **Úroveň 3**: judikatura ÚS, NS a NSS je úplná (NS celá databáze rozhodnutí, ne jen Sbírka) a celý text
  jejich rozhodnutí se prohledává fulltextem. U ostatních soudů (krajské soudy ve správním soudnictví z vyhledávače
  NSS) se celý text prohledává jen u rozhodnutí s právní větou nebo ve Sbírce, jinak jen záhlaví (označení, téma,
  hesla); úplnost proto potvrzuj i přes `reserse_souvisejici` (`druh: "judikatura"`). Vazby k paragrafu jsou dvojí: **podle soudu** (pole „dotčené
  předpisy“) a **podle textu** (citace paragrafu s označením předpisu v textu rozhodnutí, strojově); výpis je řadí v tomto
  pořadí a na konci uvádí vazby soudu označené „⚠ nejistá“ (paragraf v textu rozhodnutí vůbec není – u ÚS asi čtvrtina,
  NALUS uvádí předpisy z věci). Citace bez určení předpisu se nepřiřazují, proto i fulltext. `"§ 2051 o. z."`,
  `"§ 128 o. s. ř."`, `"§ 72 zákona č. 235/2004 Sb."`, `"čl. 36 Listiny"` v `reserse_hledat` s `judikatura: true` najde rozhodnutí
  s vazbou na paragraf (podle soudu nebo textu), lze kombinovat se slovy (`"§ 2051 o. z." moderace`), ne přes `OR`;
  holé `"§ 2959"` najde paragraf kteréhokoli předpisu. Rozsudky SDEU: `soud: "SDEU"` (jen Soudní dvůr a Tribunál),
  bez filtru soudu je na první stránce oddíl s nejlepšími rozhodnutími SDEU; k článku předpisu EU `reserse_souvisejici`
  s `druh: "sdeu"` (rozhodnutí, která článek vykládají – klíčová slova nebo výrok – nebo jen citují; strojově z textu,
  i přes srovnávací tabulky nahrazených předpisů). Kdy je průchod stovek
  výsledků vyčerpávající, říká SKILL.md (pravidlo „Kdy je průchod vyčerpávající“). Jako omezení uveď, že
  rozhodnutí okresních, krajských (civilních a trestních) a vrchních soudů v databázi zatím nejsou a krajské soudy
  ve správním soudnictví jsou před říjnem 2012 neúplné; u velkého počtu výsledků použij filtry `soud`, `od`, `do`
  a `jen_publikovana` k cílení, ne místo úplného průchodu. Důvodová zpráva je k dispozici po oddílech: čti ji
  přímo (`dz:…`), ne jen jako odkaz.
- **Znění k rozhodnému dni**: `reserse_paragraf` s `datum` (RRRR-MM-DD) vrátí konsolidované znění e-Sbírky
  účinné k tomu dni – minulé i budoucí (schválená novela s pozdější účinností). Minulá a budoucí znění
  se načítají o chvíli pomaleji než aktuální. Výstup uvádí „znění účinné od … do …“ a odkaz na toto
  znění v e-Sbírce; rozhodný den musí do rozmezí patřit. „K … předpis ještě není účinný; uvádím první známé
  znění“ nebo „K … žádné účinné znění není; uvádím poslední znění“ = znění k tomu dni v databázi není (citaci
  k rozhodnému dni označ jako neověřenou). Upozornění „Pozor: ve znění účinném od … se … mění (zjistíte
  s datum=…)“ porovnává s nejbližším dalším zněním. Které novely ustanovení měnily a kdy, vypíše
  `reserse_souvisejici` s `druh: "novely"` (s `documentId` novely pro přechodná ustanovení přes
  `reserse_dokument`). Citaci ověřenou ve znění k rozhodnému dni neoznačuj jako neověřenou. Postup ve SKILL.md
  (oddíl Rozhodný den a znění k datu).
- **Typ `ifrs`**: úrovně mají vlastní obsah (SKILL.md, kategorie 12, Úrovně u `ifrs`); úroveň 3 = všechna agendová rozhodnutí,
  rozhodnutí ESMA, ECEP letošní i loňský, TRG a PIR ke standardu, ne vyčerpávající judikatura. Česká podotázka jen předpis
  a vrcholná judikatura, je-li argumentem úsudku. Podklady v `ifrs.md`.

## documentId a parametry

| documentId | Co to je |
|---|---|
| `cast:123` | část aktuálního znění předpisu z `reserse_hledat` |
| `predpis:89/2012 Sb.`, `/eli/cz/sb/2012/89/2014-01-01` | celé znění předpisu |
| `eu:32016R0679`, `eu:62018CJ0311` | předpis EU (celý text včetně recitálů), rozhodnutí SDEU |
| `dz:362/6`, `dz:362/6:697` | celá důvodová zpráva sněmovního tisku, oddíl |
| `jud:ECLI:CZ:NS:2026:29.CDO.334.2023.1` (nebo `jud:<číslo>`, `jud:<spisová značka>`, např. `jud:31 Cdo 2273/2022`, `jud:Pl. ÚS 27/23`) | rozhodnutí soudu; spisová značka, č. j. i ECLI fungují i bez předpony `jud:`; má-li značka více rozhodnutí (předkládací a procesní usnesení, nález), výstup je vypíše s documentId |
| `ifrs:eu/02023R1803-20250730/cs/IFRS-16` | standard IFRS v jednom znění EU a jazyce (celý text, čte se po částech s `offset`); `ifrs:eu/32026R2694/cs/NARIZENI` články pozměňujícího nařízení |
| `ifrs:ifrs16-2026-required-basis-for-conclusions`, `…#BC156`, `…#BC152–BC159`, `ifrs:ad-2019-11-lease-term-and-useful-life-of-leasehold-improvements` | dokument IFRS Foundation (BC, příklady, pokyny, standard IASB, agendové rozhodnutí): **jen výňatek do 3 000 znaků**, bez `offset`; další pasáže `hledat` (`"fráze"`, `OR`) nebo `#<odstavec>`; příklady `#Example-13`, u IFRS 18 `#Example-II-1` a vzorové body přílohy `#Note-2` |
| `ifrs:eecs/EECS-0121-03`, `ifrs:esma/ecep/2025-ESMA32-2064178921-9254` (ECEP 2025), `ifrs:esma/ecep/2026-ESMA32-2064178921-9738` (ECEP 2026) | rozhodnutí dozorce (EECS), dokument ESMA (celý text) |
| `ifrs:tad-…`, `ifrs:adiasb-…`, `ifrs:ad-…`, `ifrs:upd-…`, `ifrs:dupd-…` | stupně agendového rozhodnutí: předběžné, ke schválení IASB, konečné, aktualizace, návrh aktualizace (`ifrs.md`, oddíl 1); cituj poslední stupeň se stavem |
| `met:gfr/pokyny/GFR-D-59`, `met:uoou/otazky-a-odpovedi/cookies`, `met:eru/stanoviska/…`, `met:eru/faq/…` | dokument metodiky |
| `eru:vestnik/2026/cenovy-vymer-12-2026`, `eru:rozhodnuti/2026/<název>` | akt Energetického regulačního věstníku, pravomocné rozhodnutí ERÚ |
| `reg:cnb-stanoviska/2021/rs2021-01-…`, `reg:finarbitr/2019/…`, `reg:mf-fz/2019/financni-zpravodaj-cislo-5-2019` | dokument regulátora (`<řada>/<rok>/<soubor>`; jen z výstupu nástroje, nesestavuj ho) |
| `usc:SPP4A2MTN4KDB4MS` | předpis nebo akt Sbírky právních předpisů ÚSC (id záznamu Sbírky) |

- `document_class` v `reserse_hledat`: `"predpisy"` (výchozí) nebo `"judikatura"` (totéž co `judikatura: true`).
  Ve výsledcích v předpisech jsou novely označené „[novela]“ a řadí se níž; u článku novely je uvedeno zařazení.
- `reserse_dokument` s `hledat` (do 200 znaků, pro všechny druhy `document_id`): místo textu nejvýš 20 výskytů výrazu,
  každý s `offset=` (začátek odstavce), nadpisem, pod kterým leží („Čl. LXXIII“, „§ 1b“), a ukázkou. Slova ve všech
  tvarech (všechna v okně 40 slov), `"fráze"` doslova, `slovo*` podle začátku, `OR` mezi alternativami. `offset` určuje,
  odkud hledat; další výskyty výstup nabídne („Další výskyty: stejné hledat s offset=…“). Text u výskytu: stejný
  `document_id` s nalezeným `offset`, **bez** `hledat`. Hodí se u dlouhých dokumentů: novely (článek, přechodná
  ustanovení), cenové výměry (bod, zrušovací ustanovení), rozhodnutí úřadů (výrok, pasáž odůvodnění), důvodové zprávy
  bez zvláštní části (`hledat: "§ 24"`), částky věstníků (konkrétní předpis).
- `reserse_eu`: předpis zkratkou, číslem nebo CELEX. Zkratky mj. GDPR, DSA, DMA, NIS2, AI Act, eIDAS, Data Act, DORA, MiCA,
  PSD2 (= směrnice 2015/2366, CELEX 32015L2366), MiFID II, MiFIR, CRR, CRD, EMIR, MAR, SEPA, Solventnost II, IDD, UCITS,
  AIFMD, AMLD4, AMLD5, CCD, CCD2, UCPD, ePrivacy, směrnice o oznamovatelích, CSRD, CSDDD, SFDR, taxonomie, Řím I a II,
  Brusel I bis, insolvenční nařízení, směrnice o DPH, celní kodex.
- Syntaxe hledání (`reserse_hledat`, `reserse_metodika`): slova ve všech tvarech a podle začátku, přesná fráze
  v uvozovkách, `slovo*` a `"fráze"*` podle začátku posledního slova, `OR` i mezi frázemi (dotaz s `OR` a frází
  se hledá bez skloňování, jen podle začátků slov). Hvězdička uprostřed fráze se ignoruje. Slovo s diakritikou v kořeni
  hledá jen tvary se stejnou diakritikou (`dárek` nenajde „Darek“ ani „Darkov“, `výpověď` nenajde „vypovědět“; délka
  samohlásky se počítá, takže `kráva` nenajde 2. pád množného čísla „krav“), slovo bez diakritiky hledá volněji (jako
  dřív); dotaz s `OR` se nezpřesňuje. Platí pro všechny fulltexty, zvýraznění v ukázkách i `hledat` v `reserse_dokument`.
- Filtry judikatury v `reserse_hledat` (jen s `judikatura: true`, bez ní vrací chybu): `soud` (`"ÚS"`, `"NS"`,
  `"NSS"`, `"KS"` – krajské včetně Městského soudu v Praze, `"VS"` – vrchní, `"OS"` – okresní; i více oddělených
  čárkou), `od` a `do` (datum rozhodnutí RRRR-MM-DD), `jen_publikovana` (jen rozhodnutí ve Sbírce nebo s právní
  větou). Rozhodnutí krajských, vrchních a okresních soudů jsou v databázi zatím jen ta ze Sbírky NS a z vyhledávače NSS (krajské soudy ve správním soudnictví); `"KS"` je proto dnes hlavně správní soudnictví.
- `reserse_metodika`: `query` (fulltext), `predpis` (`"235/2004 §72"`, `"586/1992"`, `"GDPR čl. 6"`),
  `zdroj` (`"gfr"`, `"uoou"`), `typ`, `jen_platne`, `page`, `limit`. Typy: GFŘ `pokyn`, `pokyn-mf`, `informace`,
  `metodika`, `kv-kdp`, `kv-kdp-zapis`; ÚOOÚ `rozhodnuti`, `kontrola`, `kontrolni_plan`, `metodika`, `faq` (otázky
  a odpovědi, i `otazky-a-odpovedi`), `stanovisko`, `vyklad`, `vyjadreni`, `edpb` (EDPB a WP29), `judikatura`
  (přehledy judikatury). Výpis k předpisu (bez `query`) řadí metodiky, stanoviska a EDPB před pokyny a informace,
  otázky a odpovědi, rozhodnutí a kontroly, v každé skupině od nejnovějšího. `jen_platne` vyřadí pokyny GFŘ
  označené jako zrušené či neaktuální a informace a metodiku GFŘ zrušenou podle zrušovacího ustanovení (platnost
  odvozená strojově, zdroj platnosti uvádí výstup) – nezrušená informace ale mohla být nahrazena bez výslovného zrušení
  (ověř, zda ji nenahradil novější dokument, např. „Aktualizovaná informace…“); u dokumentů ÚOOÚ se platnost neeviduje. ERÚ: typy `stanovisko` (výkladové stanovisko),
  `sdeleni` (důležité sdělení), `metodika` (metodika regulace), `zasady` (zásady cenové regulace), `faq` (časté dotazy);
  `jen_platne` vyřadí stanoviska, která web ERÚ označuje jako neplatná (u metodik a FAQ se platnost neeviduje).
  Ve výstupu je u ERÚ místo daně odvětví (elektřina, plyn, teplo, POZE, ostatní).
- `reserse_eru`: `query` (fulltext, syntaxe jako výše), `druh` (`cenovy_vymer`, `cenove_rozhodnuti` – i úplné znění,
  `rozhodnuti_tar` – rozhodnutí podle nařízení (EU) 2017/460, `zprava`, `metodika` – metodika cenové regulace ve věstníku,
  `ostatni` – opravy a oznámení, `rozhodnuti` – pravomocná rozhodnutí ERÚ; u rozhodnutí i druh řízení `prestupky`,
  `spravni_delikty`, `opatreni_k_naprave`, `certifikace`, `pci`, `zasadni_vyznam`; zkratky `CV`, `CR`; více oddělených
  čárkou), `odvetvi` (`elektřina`, `plyn`, `teplo`, `POZE`, `ostatní`; akt může patřit do více), `rok` (rok čísla aktu,
  jinak rok vydání či právní moci), `cislo` (`"cenový výměr 12/2026"`, `"CR 4/2014"`, `"4/2014"`, sp. zn.
  `"09434/2025-ERU"`, č. j. `"09434-16/2025-ERU"`), `platne_k` (RRRR-MM-DD), `page`, `limit`. Bez `query` a filtrů
  přehled počtů po druzích a odvětvích. `platne_k` vrací jen akty věstníku s účinností (cenová rozhodnutí a výměry,
  rozhodnutí TAR), ne zprávy ani rozhodnutí ERÚ. Cenová rozhodnutí vydaná před 2025 končí nejpozději 31. 12. 2025
  (zák. č. 265/2024 Sb.); u starých aktů, které web ERÚ vede jako neplatné, je to jen horní mez (poznámka u data, ⚠ na konci
  výpisu). ⚠ nese i starší akt, je-li k témuž dni účinný pozdější akt se stejným předmětem (např. POZE) – ověř, zda starší
  akt k tomu dni ještě platil.
- `reserse_souvisejici` s `druh: "eru"`: akty věstníku (nejdřív) a pravomocná rozhodnutí ERÚ, které ustanovení uvádějí
  mezi dotčenými předpisy. Vazby jsou určené strojově z textu (u věstníku hlavně z úvodní věty – zmocnění, u rozhodnutí
  z textu) a jen u předpisů ČR jdou na paragraf; předpisy EU (např. REMIT) jsou vázané jen jako celek, u článku EU
  je proto počet obvykle 0 – rozhodnutí podle REMIT hledej fulltextem (`reserse_eru`, `query: "REMIT"`).
- `reserse_souvisejici` u článku EU (`"GDPR čl. 15"`, `"2016/679 čl. 15"`): `judikatura`, `metodika`, `eru` a `regulatori`;
  novely, legislativní proces ani důvodové zprávy u předpisů EU nejsou.
- **Vyhlášená znění** (předpisy bez konsolidovaného znění: sdělení, oznámení, usnesení, rozhodnutí, nálezy ÚS, mezinárodní
  smlouvy aj.): citace i se sbírkou a písmenem čísla („1/2019 Sb. m. s.“, „n3/2022 Sb.“, „Ú. l. I“), římský článek se převede
  („čl. IV“ = `cl_4`). Často nemají paragrafy ani články – `reserse_paragraf` pak odkáže na celý text přes
  `reserse_dokument` s `predpis:…` (např. `predpis:1/2019 Sb. m. s.`). Výstup je označuje „vyhlášené znění (bez konsolidace)“.
- `reserse_regulator`: `query` (fulltext, syntaxe jako výše), `zdroj` (kódy `uohs`, `cnb`, `finarbitr`, `fau`, `celni`, `mf`,
  `ctu`, `mzd`, `mv`, `msp`, `cuzk`, `nukib`, `mpsv`, `mmr`, `mzp`, `md`, `msmt`, `mze`, `upv`, `sukl` (zatím jen řízení o ceně
  a úhradě bez textu rozhodnutí); `mpo` je známý, ale zatím bez dokumentů; i zkratkou nebo názvem, více čárkou;
  `gfr`, `uoou` a `eru` vrátí chybu s odkazem na `reserse_metodika` a `reserse_eru`), `kategorie` (`rozhodnuti`; `metodika` =
  stanoviska, pokyny, metodiky, metodické informace, výklady, FAQ, otázky a odpovědi, benchmarky, dohledová sdělení;
  `vestnik` = částky a předpisy věstníků a sbírek, instrukce, úřední sdělení, opatření obecné povahy), `druh` (podle zdroje,
  neznámý vrátí seznam), `predpis` (`"143/2001 §3"`, `"134/2016"`, `"2015/849 čl. 13"` – číslo EU bez slova nařízení či
  směrnice hledá obojí, článek směrnice např. `"2015/2366 čl. 74"` nebo `"PSD2 čl. 74"`; `"GDPR čl. 6"`), `cislo` (č. j., sp. zn., ev. č. nebo částka; s názvem věstníku zúží řadu:
  `"Věstník ČNB 12/2020"`, `"Finanční zpravodaj 5/2019"`, `"Cenový věstník 7/2021"`, `"TV 5/2007"`, `"Věstník vlády 1/2026"`),
  `od`, `do` (datum dokumentu, u ÚOHS datum vydání; dokumenty bez data podle roku), `oblast` (jen ÚOHS: `vz` veřejné
  zakázky, `hs` hospodářská soutěž – dohody, zneužití dominance, spojování, `vp` veřejná podpora, `vts` významná tržní síla,
  `doprava` přístup k dopravní infrastruktuře; více čárkou), `vysledek` (`vyhoveno`, `castecne_vyhoveno`, `zamitnuto`,
  `zastaveno`, `odmitnuto`, `pokuta`, `napravne_opatreni`, `povoleno`, `potvrzeno`, `zruseno`, `zmeneno`, `smir`; více čárkou
  = nebo; u finančního arbitra podle výroku dokumentu, u ÚOHS podle výroku na webu), `instance` (ÚOHS: `"1"` I. stupeň,
  `"2"` II. stupeň – rozhodnutí předsedy o rozkladu), `page`, `limit` (nejvýš 25, vyšší hodnota se ořízne s upozorněním).
  Bez `query`, `predpis`, `cislo` a filtrů přehled počtů po úřadech, kategoriích a druzích; jen s filtry seznam od
  nejnovějšího; s `predpis` bez `query` nejdřív metodiky, pak věstníky, nakonec rozhodnutí. Neznámý předpis v `predpis`
  vrátí chybu s nápovědou (ne tichou nulu); článek směrnice (`"2015/2366 čl. 74"`, `"směrnice 2015/2366 čl. 74"`,
  `"32015L2366 čl. 74"`, `"PSD2 čl. 74"`) se bere jako předpis EU. Dokument, který se týká hlavně jiného předpisu a ten
  z dotazu jen zmiňuje, nese poznámku „převážně k … (předpis z dotazu jen cituje)“ (u ZZVZ typicky „převážně k 137/2006 Sb.“).
  Vazby na paragrafy jsou úplnější než dřív (např. § 18 ZZVZ asi 218 dokumentů), ale strojové – fulltext dál přidávej.
  Hlavička `URL:` je jen u výsledků jednoho úřadu; upozornění o SÚKL a MPO jen v přehledu nebo u dotazu na tyto zdroje.
- **PSD2 – směrnice (EU) 2015/2366** (CELEX 32015L2366): zkratka „PSD2“ funguje ve všech nástrojích – `reserse_eu` s
  `act: "PSD2"`, `reserse_souvisejici` s `"PSD2 čl. 72"` nebo `"2015/2366 čl. 74"`, `reserse_regulator` s `predpis: "PSD2 čl. 74"`.
  Vazby dokumentů na články jsou strojové: nálezy finančního arbitra k článku hledej i fulltextem (`query`, např. „hrubá
  nedbalost“, „silné ověření“).
- `reserse_souvisejici` s `druh: "regulatori"`: dokumenty, které ustanovení citují (z pole převodu a strojově z textu: formální
  citace, zkratky jako „§ 15 ZISIF“, „§ 3 zákona o bankách“, u předpisů EU i „čl. 6 GDPR“, „MiFID II“). Orientačně.
- `reserse_usc`: `query`, `vydavatel` (název obce, města, kraje nebo úřadu bez ohledu na velikost písmen a diakritiku; shoda
  celých slov, jinak části názvu – výstup to uvede; „Krajská veterinární správa pro … kraj“ = Státní veterinární správa
  v kraji, také ÚKZÚZ a AOPK), `ico` (jednoznačné u obcí se stejným názvem), `kraj`, `druh` (`"obecně závazná vyhláška"`,
  `"ozv"`, `"nařízení"`, `"akt"` nebo část názvu druhu aktu), `predpis` (zákon nebo paragraf zmocnění: `"128/2000 §10"`,
  `"565/1990 §14"`, `"128/2000"`), `platne_k`, `od`, `do` (datum vyhlášení), `page`, `limit`. Bez parametrů přehled po
  druzích, vydavatelích a krajích; jen s filtry seznam (s `predpis` nejdřív předpisy s ustanovením v zákonném zmocnění,
  pak nejdřív účinné, od nejnovějšího), `limit` (nejvýš 25, vyšší se ořízne). Ve fulltextu mají přílohy (formuláře,
  tabulky) nižší váhu. Výstup: vydavatel s IČO, druh a číslo, název, vyhlášení, účinnost, platnost podle Sbírky, všechny
  oblasti a zmocnění, vazby mění, ruší (bez data), změněn (všechny změnové předpisy) a zrušen – opačný směr vazby doplňuje
  databáze, odvozené vazby jsou označené hvězdičkou; s `predpis` u položky „zákonné zmocnění: …“, nebo „jen citace v úvodní
  větě (ne zmocnění)“. `platne_k` k datu po stavu dat upozorní, že pozdější předpisy v datech nejsou. Tabulky příloh (DOCX,
  ODT, PDF s textem) jsou řádky „a | b“, skeny bez úprav. Úplná znění obce a kraje do Sbírky nevkládají; **znění ke dni**
  vrátí `reserse_dokument` s `usc:…` a `datum` (RRRR-MM-DD): hlavička s řetězcem změn účinných do toho dne (číslo,
  účinnost, documentId; odvozené s hvězdičkou), změny účinné později a bez data zvlášť, upozornění, když předpis k tomu
  dni ještě nebyl účinný nebo byl zrušen; text = základní předpis a za ním texty změn v pořadí účinnosti (nejvýš
  posledních 150; změny nejsou zapracované, pozdější má přednost). Jde kombinovat s `hledat` a `offset`.
- `reserse_souvisejici` s `druh: "usc"`: předpisy ÚSC k ustanovení. Sbírka uvádí ustanovení v poli Zákonné zmocnění
  („zákonné zmocnění“), nebo ho strojově najde úvodní věta předpisu („jen citace v úvodní větě“, u skenů z OCR) – obecné
  „§ 10 písm. d) a § 84 odst. 2 písm. h) zákona o obcích“ uvádí skoro každá vyhláška (§ 10: zmocnění asi 5 800, celkem
  asi 59 000). Přehled uvádí oba počty, seznam řadí zmocnění první. Zúžení: `vydavatel`, `ico`, `kraj` a `platne_k` (jen
  s `druh: "usc"`, jinak chyba; výstup je pak jako `reserse_usc` s `predpis`), např. `query: "565/1990 §14"`, `druh: "usc"`,
  `vydavatel: "Brno"`, `platne_k: "2027-01-01"`.

## Nadpisy paragrafů

Předpisy jsou v úředním znění ze Sbírky: nadpis je jen tam, kde ho má zákon (např. § 504 OZ „Obchodní tajemství“,
§ 85 daňového řádu „Daňová kontrola“). Nadpis nad skupinou paragrafů uvádí výstup zvlášť jako „Nadpis skupiny
paragrafů: …“ (např. „Smluvní pokuta“ u § 2048–2052 OZ, „Návrh na uzavření smlouvy“ u § 1731 a násl. OZ, společný
nadpis § 24 a 25 ZDP) – není to nadpis citovaného paragrafu. **Redakční nadpisy komerčních databází
ve zdroji nejsou** – např. § 1728–1730 OZ nadpis nemají („Záznamy“ u § 1730 byl redakční). Poznámky ve strategiích
skillu o nadpisech proto ber jako upozornění, že **obsah ověřuješ podle znění odstavců**, ne podle nadpisu.

## Jak zdroj označuje části, které nejsou textem pramene

- **Judikatura:** oddíl „Právní věta“, hesla a téma připojuje soud nebo redakce Sbírky – necituj je jako text
  rozhodnutí. Text rozhodnutí začíná oddíly „Záhlaví“, „Výrok“, „Odůvodnění“.
- **Metodika:** u příspěvků KV KDP je postojem Finanční správy jen oddíl „Stanovisko GFŘ“, ne návrh daňových
  poradců. Pokyny GFŘ mají uvedenou platnost (`⚠ zrušen …`, `neaktuální`) – zrušený pokyn necituj jako platný.
  ÚOOÚ zveřejňuje jen výběr rozhodnutí. Dotčené předpisy u GFŘ jsou určené strojově (orientačně). Text
  s poznámkou „text z OCR skenu“ může mít chyby v číslech paragrafů – ověř podle znění předpisu.
- **Metodika není závazná** (váže správní orgán při jeho postupu, ne soud ani daňový subjekt). Výkladová stanoviska
  ERÚ vyjadřují názor úřadu; u stanovisek web eviduje platnost (`⚠ neplatné`).
- **ERÚ – věstník:** texty jsou převedené z PDF (skeny ve věstníku nejsou). Tabulky jsou řádky „a | b“, **víceřádková
  záhlaví složitých tabulek bývají rozsypaná**. PDF agent sám neotevírá: ceny a čísla z tabulek uváděj s odkazem na PDF
  z výstupu a s výhradou, že pocházejí z převodu a před použitím je třeba je porovnat s PDF; číslo, u kterého převod zjevně
  nesedí (posunuté sloupce), neuváděj. **Účinnost do je jen
  odvozená**: ze zrušení pozdějším aktem (den před jeho účinností; zrušovací ustanovení doplněná i z textu výčtů
  „Zrušuje se: a) … b) …“, u zrušení od data den před tím datem), z nástupnického aktu, podle jehož odůvodnění akt
  nahrazuje, ze zrušení všech měněných aktů u změnového aktu, nebo nejpozději 31. 12. 2025 podle přechodného ustanovení
  zák. č. 265/2024 Sb. (cenová rozhodnutí vydaná před 2025); důvod je ve výstupu u data („odvozeno: …“). Kde konec chybí a web ERÚ akt
  uvádí jako neplatný, `platne_k` v minulosti ho vrátí s ⚠ (ověř, zda k datu platil); k datu po stažení dat se takové
  akty vynechávají. U starých neplatných cenových rozhodnutí je 31. 12. 2025 jen horní mez (poznámka u data). ⚠ nese
  i starší akt, když je k témuž dni účinný pozdější akt se stejným předmětem. Změnový akt platí spolu se změněným – čti je dohromady. Část změnových aktů 2025 obsahuje celý
  text měněného cenového rozhodnutí. **Chybějící cenová rozhodnutí** (na webu ERÚ nejsou): 2003 č. 10 a 23,
  2008 č. 4–7, 2009 č. 1–3, 2011 č. 1 a 6; částka 1/2018 je uložená celá; pomocné tabulky xls jen jako odkaz.
  Cenová rozhodnutí do roku 2024 a cenové výměry od roku 2025 mají společnou číselnou řadu po letech.
- **ERÚ – rozhodnutí:** ERÚ zveřejňuje pravomocná rozhodnutí (hlavně sankční) od roku 2011; samostatně se rozhodnutí sporů
  zveřejňují jen výjimečně (v datech jsou např. spotřebitelské spory se zásadním významem, `druh: "zasadni_vyznam"`). U části rozhodnutí je jen shrnutí z webu ERÚ (výstup to uvádí); texty se skeny jsou z OCR („text
  z OCR skenu“). Jména fyzických osob web většinou nahrazuje označením (např. „Podnikající fyzická osoba“).
  Rozhodnutí jsou ilustrace správní praxe, ne precedenty. Dotčené předpisy u ERÚ jsou určené strojově (orientačně).

- **Regulátoři:** metodiky, stanoviska a odpovědi na dotazy **nejsou závazné**, vyjadřují názor úřadu ke dni vydání (ověř,
  zda je nenahradil novější dokument – u ČNB to stanovisko uvádí v textu, „nahrazeno stanoviskem …“). Rozhodnutí jsou
  ilustrace správní praxe, ne precedenty; **ÚOHS a ČNB zveřejňují jen pravomocná rozhodnutí**, ČNB do roku 2008 u většiny
  záznamů jen údaje bez textu (výstup: „⚠ text chybí nebo je jen krátký“). **ÚOHS:** datum ve výpisu („vydáno …“) je datum vydání z textu rozhodnutí, právní moc je zvlášť; výpis uvádí
  i účastníky, instanci, výrok, oblast a související rozhodnutí (u I. stupně rozhodnutí předsedy o rozkladu). Před citací
  datum a výrok přesto ověř v textu. `cislo` najde č. j. i sp. zn. (i bez úvodní nuly, např. `"S0635/2021/VZ"`, `"R0199/2021"`).
  `kategorie: "rozhodnuti"` míchá veřejné zakázky a hospodářskou soutěž – zužuj `oblast` (`"vz"`, `"hs"` …). Rozhodnutí
  podle dřívějšího zák. č. 137/2006 Sb. s předpisem z dotazu jen v citaci nesou poznámku „převážně k 137/2006 Sb.“.
  **Finanční arbitr:** orgán mimosoudního řešení spotřebitelských sporů (ne regulátor) – nálezy a rozhodnutí o námitkách jsou
  rozhodnutí ve sporech, nález je soudně vykonatelný; Sbírka je výběr bez smírně vyřešených sporů. Výsledek ve výpisu je
  podle výroku dokumentu (strojově), výsledek celého řízení podle webu arbitra je zvlášť („podle webu arbitra (celé řízení): …“)
  – u nálezu, který pak změnilo rozhodnutí o námitkách, se mohou lišit; cituj podle výroku. Duplicity jsou odstraněné. Nálezy zhruba od 2018 mají jen č. j. („FA/SR/PS/1954/2022 – 49“), starší ev. č.
  a sp. zn. Starší nálezy se mohou týkat dřívějšího zák. č. 284/2009 Sb., o platebním styku – ověř, podle kterého
  zákona arbitr rozhodoval. **MMR (portál
  o veřejných zakázkách):** část dokumentů je zastaralá – dokumenty k zák. č. 137/2006 Sb. mají ⚠ v platnosti; názvy a roky
  jsou opravené, přesto datum, předpis a limity ověř v textu;
  metodiky MMR často paragraf formálně necitují, k ustanovení je proto hledej fulltextem. **Věstníky jsou zčásti po celých částkách**
  (Cenový věstník, Věstník vlády, věstníky resortů, Sbírka instrukcí a sdělení MSp, část Finančního zpravodaje): konkrétní
  předpis hledej v textu částky (`reserse_dokument`). Dotčené předpisy jsou určené strojově (orientačně). Texty z PDF
  a skenů („text z OCR skenu“) mohou mít chyby v číslech. **ÚPV:** databáze je výběr rozhodnutí (správní linie ÚPV), ne všechna
  rozhodnutí; starší rozhodnutí jsou anonymizovaná; u rozhodnutí je spisová značka (u ÚPV = značka přihlášky či zápisu,
  „O-560501“, „PV 2003-2327“), u novějších i č. j. z textu; instance (I. stupeň, rozklad – předseda ÚPV, soud ČR s názvem
  soudu, Soudní dvůr EU), výsledek podle ÚPV; účastníci jen firmy určené strojově z textu; ustanovení uvádí ÚPV jen u části
  rozhodnutí, ostatní jsou z textu (orientačně); rozhodnutí odstraněné z databáze ÚPV zmizí až s novým úplným exportem.
  **SÚKL:** pravomocná správní řízení o ceně a úhradě léčivých přípravků 2008–2026 (asi 22 tis., `zdroj: "sukl"`,
  `cislo: "SUKLS272697/2026"`) jsou zatím jen údaje o řízení z přehledu SÚKL (typ a stav řízení, přípravky, účinné látky,
  referenční skupiny, žadatel, právní moc) bez textu rozhodnutí – obsah rozhodnutí z nich nevyvozovat, uvést odkaz na spis
  v aplikaci SÚKL a chybějící text jako omezení.
  **Věstník SÚKL** 2005–2026 (`zdroj: "sukl"`, `kategorie: "vestnik"`) je celý v textu (pokyny SÚKL, sdělení, přehledy).
  **Seznam cen a úhrad (SCAU) a seznamy CAU z úřední desky** jsou jen průvodní text s odkazy na datové soubory: maximální
  ceny, úhrady a doplatky konkrétních přípravků v databázi nejsou – uveď odkaz na seznam k rozhodnému dni a omezení.
  **MPO:** jen výběr stanovisek a metodik (živnostenský zákon, energetika, ochrana spotřebitele, technická harmonizace).
  **Chybí:** texty rozhodnutí SÚKL o ceně a úhradě, Věstník MŽP 2004–2016.
- **Sbírka ÚSC:** vychází od 1. 1. 2022; starší předpisy obcí a krajů jsou v ní, jen byly-li do ní vloženy (jinak ve zdroji
  chybí – uveď jako omezení). Stav platnosti a účinnosti je podle Sbírky ke dni stažení dat (`reserse_stav`); `platne_k`
  počítá s účinností od a zrušením podle Sbírky, záznamy „Vyřazeno“ (vyřazené ze Sbírky) k datu po stažení vynechá.
  U skenů je text z OCR. Krajské hygienické stanice předpisy ve Sbírce nemají. Změnovou vyhlášku čti s měněnou.

## Doporučené zdroje podle typu dotazu

| Typ | Kromě znění předpisu |
|---|---|
| `tax` | metodika GFŘ k ustanovení (`reserse_metodika` s `predpis`, `jen_platne: true`), příspěvky KV KDP (`typ: "kv-kdp"`), judikatura NSS a ÚS, u DPH i SDEU (`reserse_dokument` s `eu:<CELEX>`; podvody na DPH: Optigen `eu:62003CJ0354`, Kittel `eu:62004CJ0439`, Mahagében `eu:62011CJ0080`, Italmoda `eu:62013CJ0131`, Kemwater ProChemie `eu:62020CJ0154`; usnesení mají `CO`, např. `eu:62019CO0610`), rozšířený senát NSS 1 Afs 334/2017-208 (`jud:ECLI:CZ:NSS:2022:1.Afs.334.2017.208`) |
| `dsr`, `privacy` | ÚOOÚ: metodiky, otázky a odpovědi, stanoviska, rozhodnutí (`reserse_metodika`, `zdroj: "uoou"`, `predpis: "GDPR čl. …"`), česká znění dokumentů EDPB u ÚOOÚ (`typ: "edpb"`) a web EDPB (`zdroj: "edpb"`: pokyny, stanoviska podle čl. 64, závazná rozhodnutí podle čl. 65, 1 600 konečných rozhodnutí podle čl. 60 – převážně anglicky), judikatura NSS a ÚS, SDEU |
| `hold`, `subpoena`, `nda`, `insurance` | judikatura (NS celá databáze, ÚS; vazby podle soudu i podle textu, k tomu fulltext s citací paragrafu, např. `"§ 129 o. s. ř."`, `"§ 2051 o. z."`), důvodová zpráva |
| `ujma` | Metodika NS k náhradě nemajetkové újmy na zdraví (`jud:Cpjn 14/2014`), nález Pl. ÚS 27/23 (`jud:ECLI:CZ:US:2024:Pl.US.27.23.4`), judikatura NS k § 2910, 2924, 2958, 2959 OZ a § 269 ZP (vazby i fulltext s citací a podle skutku – „mokrá podlaha“, „uklouzla“), důvodová zpráva; rozhodnutí okresních a krajských soudů zatím nejsou |
| `vendor`, `custom` | judikatura, důvodová zpráva; správní praxe podle oboru (`reserse_regulator`): ÚOHS (veřejné zakázky, hospodářská soutěž, významná tržní síla vůči dodavatelům potravin), ČNB a finanční arbitr (finanční služby), ČTÚ (elektronické komunikace a pošta), portál o veřejných zakázkách (`mmr`); u veřejného zadavatele typ `vz`, u platebních a finančních služeb `finance` |
| `vz` | rozhodnutí ÚOHS a předsedy ÚOHS o rozkladu (`reserse_regulator`, `zdroj: "uohs"`, `oblast: "vz"`, podle potřeby `instance` a `vysledek`, hlavně fulltext podle předmětu a pojmů – „funkční celek“, „časová souvislost“; `predpis: "134/2016 §18"` doplňkově; pasáže v textu `reserse_dokument` s `hledat`), metodiky MMR (`zdroj: "mmr"`, ověř aktuálnost), nařízení vlády č. 172/2016 Sb. ve znění k rozhodnému dni (`reserse_dokument` s `predpis:172/2016 Sb.`), důvodová zpráva k ZZVZ (tisk 637/7), judikatura NSS a krajských soudů (úroveň 3) |
| `finance` | nálezy a rozhodnutí o námitkách finančního arbitra (`reserse_regulator`, `zdroj: "finarbitr"`, fulltext podle skutku – „phishing“, „hrubá nedbalost“, „autorizovan*“; `cislo` s č. j.; `vysledek` podle výroku, projdi obě strany), dohledová sdělení, benchmarky a stanoviska ČNB (`zdroj: "cnb"`), směrnice 2015/2366 (`reserse_eu` s `act: "PSD2"`), judikatura NS, ÚS a SDEU (úroveň 3) |
| `tax` (doplňkově) | Finanční zpravodaj (pokyny D před rokem 2009, sdělení ke smlouvám o zamezení dvojímu zdanění), metodické informace Celní správy (spotřební daně), Cenový věstník a stanoviska MF k cenám (`reserse_regulator`, `zdroj: "mf"` nebo `"celni"`) |
| průmyslové vlastnictví (`custom`: ochranné známky, patenty, vzory) | rozhodnutí ÚPV, předsedy ÚPV o rozkladu a soudů (`reserse_regulator`, `zdroj: "upv"`, `predpis: "441/2003 §4"`, `"441/2003 §7"`, fulltext např. „zaměnitelnost“, „rozlišovací způsobilost“, „dobrá víra“), judikatura NSS a SDEU (`reserse_hledat` s `judikatura: true`, `reserse_eu`), nařízení (EU) 2017/1001 (`reserse_eu`) |
| `privacy` (doplňkově) | metodiky NÚKIB ke kybernetické bezpečnosti (`reserse_regulator`, `zdroj: "nukib"`) |
| AML (strategie `aml`) | metodické pokyny, stanoviska a rozhodnutí FAÚ, stanoviska a dohledová sdělení ČNB (`reserse_regulator`, `zdroj: "fau,cnb"`) |
| `mistni` | vyhlášky obce účinné k rozhodnému dni (`reserse_usc` s `vydavatel`/`ico` a `platne_k`), vyhlášky podle zmocnění (`predpis`; k paragrafu `reserse_souvisejici` s `druh: "usc"` a `vydavatel`), rozhodnutí MV o pozastavení účinnosti a nálezy ÚS (`druh: "akt"`), Věstník vlády pro orgány krajů a obcí (`reserse_regulator`, `zdroj: "mv"`) |
| energetika (strategie `energie`) | cenové výměry a cenová rozhodnutí účinné k rozhodnému dni (`reserse_eru` s `platne_k`, `odvetvi`), stanoviska, metodiky a FAQ ERÚ (`reserse_metodika`, `zdroj: "eru"`), pravomocná rozhodnutí ERÚ (`reserse_eru`, `druh: "rozhodnuti"`, k paragrafu `reserse_souvisejici` s `druh: "eru"`), judikatura NSS, vyhlášky ERÚ ve Sbírce zákonů (`reserse_paragraf`) |
| `ifrs` | znění EU pro účetní období (`reserse_ifrs` bez `standard` s `obdobi`: novely, mimo konsolidaci, EFRAG), text odstavců česky i anglicky, Basis for Conclusions a příklady z odkazů [Refer] (`druh: "zaver"`, `"priklady"`, `"pokyny"` s odstavcem), agendová rozhodnutí IFRS IC k odstavci i ke standardu (`reserse_souvisejici` s `druh: "agendove_rozhodnuti"`, fulltext `zdroj: "ifrs"`), rozhodnutí EECS, ECEP a prohlášení ESMA (`druh: "esma"`, fulltext `zdroj: "esma"`); TRG a PIR ke standardu (`query` `"post-implementation review"`, `"Transition Resource Group"` se `standard`, `zdroj: "ifrs"`), ECEP letošní i loňský vždy, u APM a MPM Pokyny ESMA k APM a Q&A ESMA; české právo jen když na něm závěr stojí (kontrolní seznam v `ifrs.md`, oddíl 4). Vydání IFRIC Update jsou v databázi do listopadu 2026 – v Rozsahu uveď prověřená vydání (od září roku před obdobím). **Nejsou**: EY International GAAP a publikace Big 4 (praxe), IASB Update a pracovní plán IASB (stav rozhodnutí předaných IASB a projektů ověřit na ifrs.org), vydání IFRIC Update po listopadu 2026 – uveď v Rozsahu rešerše |

## Formát citací

- Pokyn GFŘ: *„Pokyn GFŘ č. GFŘ-D-59 k jednotnému postupu při uplatňování některých ustanovení zákona
  č. 586/1992 Sb. (ze dne 22. 12. 2022)“*.
- Příspěvek KV KDP: *„Příspěvek KV KDP č. 625/30.04.25 (Osvobození příjmů z úplatného převodu kryptoaktiv),
  stanovisko GFŘ, zápis z jednání KV KDP ze dne 29. 4. 2026“*.
- Informace GFŘ: *„Informace GFŘ k … (ze dne …)“*.
- ÚOOÚ: *„Rozhodnutí předsedy ÚOOÚ č. j. UOOU-01670/14-25 ze dne 31. 1. 2018“*, *„ÚOOÚ, Otázky a odpovědi:
  Cookies (19. 3. 2024)“*.
- Důvodová zpráva: *„Důvodová zpráva k vládnímu návrhu …, sněmovní tisk 362/6, k § 1720 návrhu (§ 1730 OZ)“*.
- Cenový výměr / cenové rozhodnutí ERÚ: *„Cenový výměr ERÚ č. 12/2026 ze dne 26. 11. 2026, kterým se stanovují ceny
  za související službu v elektroenergetice odběratelům ze sítí nízkého napětí (Energetický regulační věstník 14/2026),
  bod (1.1)“*; *„Cenové rozhodnutí ERÚ č. 4/2014 ze dne 25. 11. 2014 … (Energetický regulační věstník …)“*.
- Rozhodnutí ERÚ: *„Rozhodnutí ERÚ č. j. 09434-16/2025-ERU, sp. zn. 09434/2025-ERU, právní moc 9. 4. 2026“*
  (u II. instance „rozhodnutí předsedy ERÚ o rozkladu“, je-li tak v textu).
- Stanovisko ERÚ: *„Výkladové stanovisko ERÚ č. 2/2022 (…) ze dne …“*; časté dotazy: *„ERÚ, Často kladené dotazy: Ceny
  energií (aktualizováno …)“*.
- Rozhodnutí ÚOHS: *„Rozhodnutí ÚOHS ze dne 21. 4. 2021, č. j. ÚOHS-10412/2021/164, sp. zn. ÚOHS-R0187/2020/TS (druhá instance)“*.
  Datum je **datum vydání** z textu rozhodnutí (u novějších rozhodnutí v záhlaví nebo u podpisu, např. „Brno 16. 5. 2022“),
  výpis nástroje ho uvádí jako „vydáno …“ (z textu, právní moc zvlášť) – před citací ho přesto ověř v textu. U rozhodnutí I. stupně připoj rozhodnutí předsedy ÚOHS
  o rozkladu, existuje-li: *„… ve spojení s rozhodnutím předsedy ÚOHS ze dne …, č. j. …, které nabylo právní moci dne …“*;
  když rozklad podán nebyl, uveď právní moc I. stupně.
- Stanovisko ČNB: *„Stanovisko ČNB RS2026-02 Správa majetku srovnatelná s obhospodařováním (§ 15 ZISIF) ze dne 24. 2. 2026“*;
  dohledový benchmark: *„Dohledový benchmark ČNB č. 5/2013 – Propagace pojistných produktů“*.
- Nález finančního arbitra: novější podle č. j. a sp. zn. *„Nález finančního arbitra ze dne 27. 6. 2024, č. j. FA/SR/PS/2337/2022 – 61,
  sp. zn. FA/SR/PS/2337/2022“* (č. j. = sp. zn. a za pomlčkou pořadové číslo písemnosti; obojí v záhlaví nálezu, datum
  u „Praha …“); rozhodnutí o námitkách *„Rozhodnutí finančního arbitra o námitkách ze dne …, č. j. FA/SR/PS/… – …“*
  (připoj k nálezu, existuje-li); starší nálezy podle evidenčního čísla *„Nález finančního arbitra ze dne 21. 11. 2017,
  ev. č. FA/32448/2017, sp. zn. FA/PS/1916/2016“*. Výsledek cituj podle výroku, ne podle metadat.
- Rozhodnutí ÚPV: *„Rozhodnutí ÚPV ze dne 18. 1. 2022, č. j. O-560501/D20045712/2020/ÚPV, sp. zn. O-560501 (námitky,
  ochranná známka „medicinka.cz“)“*; u II. stupně *„rozhodnutí předsedy ÚPV o rozkladu ze dne …, sp. zn. …“*; soudní
  rozhodnutí z databáze ÚPV citovat jako rozhodnutí soudu (*„rozsudek Městského soudu v Praze ze dne …, sp. zn. 9 A 92/2011“*)
  s odkazem na PDF z databáze ÚPV.
- Věstníky: *„Finanční zpravodaj 5/2019“*, *„Cenový věstník 7/2021“*, *„Telekomunikační věstník, částka 5/2007“*, *„Instrukce
  MSp č. j. … (Sbírka instrukcí a sdělení MSp, částka 5a/2010)“*, *„metodická informace Celní správy MI-2025-001“*.
- Místní předpis: *„Obecně závazná vyhláška obce Drslavice č. 1/2023, o nočním klidu, vyhlášená 10. 5. 2023 (Sbírka právních
  předpisů ÚSC, https://sbirkapp.gov.cz/detail/…)“*; nařízení kraje nebo SVS obdobně s vydavatelem.
- Rozsudek SDEU: *„rozsudek Soudního dvora ze dne 9. 12. 2021, Kemwater ProChemie, C‑154/20, EU:C:2021:989, bod …“*
  (datum, název účastníků a ECLI z prvního řádku výstupu `reserse_dokument` s `eu:…`; u usnesení „usnesení Soudního dvora“).
- IFRS (text EU): *„IFRS 16 odst. B34 (nařízení (EU) 2023/1803, konsolidované znění ke dni 30. 7. 2025; období od 1. 1. 2026)“* s odkazem na EUR-Lex z řádku `URL:`; anglicky *„IFRS 16.B34“* (para. B34). Odrážka v oddílu Citace: `- **IFRS 16 odst. B34** (IFRS 16.B34) – CS: „…“ (EN: „…“)`. Text mimo konsolidaci: *„nařízení Komise (EU) 2026/2694, příloha, IFRS 16 odst. …“*.
- IFRS Foundation: *„IFRS 16 BC156 (Basis for Conclusions, edice 2026 Required)“* – parafráze, doslovně nanejvýš jedna krátká fráze v odpovědi.
- Agendové rozhodnutí: *„IFRIC Update, listopad 2019, agendové rozhodnutí ‚Lease Term and Useful Life of Leasehold Improvements‘ (IFRS 16 a IAS 16)“*.
- ESMA: *„ESMA, rozhodnutí EECS/0121-03 (výtah z databáze EECS ze dne …)“*, *„ESMA, European common enforcement priorities for 2025 corporate reporting (14. 10. 2025)“*.
- Judikatura a předpisy: jako ve skillu.

## Adresy

- e-Sbírka: https://www.e-sbirka.cz/ · NALUS: https://nalus.usoud.cz/ · Sbírka NS: https://sbirka.nsoud.cz/ ·
  vyhledávač NSS: https://vyhledavac.nssoud.cz/ · Finanční správa: https://financnisprava.gov.cz/ ·
  ÚOOÚ: https://uoou.gov.cz/ · ERÚ: https://eru.gov.cz/ · sněmovní tisky: https://www.psp.cz/ ·
  Sbírka ÚSC: https://sbirkapp.gov.cz/ · ÚOHS: https://uohs.gov.cz/ · ČNB: https://www.cnb.cz/ ·
  finanční arbitr: https://finarbitr.gov.cz/
