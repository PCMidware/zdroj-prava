---
name: reserse-advokat
description: "Pomůcka advokáta (jen pro advokáty): česká právní a daňová rešerše s citacemi ověřenými podle znění pramene v databázi Zdroj práva a návrh odpovědi, podání nebo jiného dokumentu k věci klienta, s kontrolou eskalace: dohledá platné znění předpisů ČR a EU (i k rozhodnému dni), judikaturu, důvodové zprávy a metodiku úřadů. Použijte u žádostí subjektů údajů, litigation hold, smluv s dodavateli, NDA, předvolání a soudního doručení, pojistných událostí, daní (daň z příjmů, DPH a její sazby, daňový řád, odpočty, lhůty, sankce), stavebního řízení a územního plánování, pracovního práva a BOZP, dotací, energetické regulace (ERÚ), praxe úřadů (ÚOHS, ČNB, finanční arbitr, MF, SÚIP), vyhlášek obcí a místních poplatků, veřejných zakázek, hospodářské soutěže (čl. 101 SFEU), sporů o domény .eu, finančních služeb (PSD2, kapitálové požadavky bank), úroku z prodlení, újmy na zdraví (bolestné) a IFRS přijatých EU."
---

# /reserse-advokat -- Zdroj práva pro advokáty: rešerše a návrh dokumentu

> Verze 5.6.6 (22. 12. 2026), verze pro advokáty pro Claude (chat, Cowork, Claude Code), ChatGPT a další AI aplikace se skilly (Agent Skills), pro právní, daňové a účetní (IFRS) dotazy, s volbou hloubky rešerše. Pracuje nad vlastní právní databází přes konektor **Zdroj práva** (nástroje `reserse_*`): předpisy ČR a EU včetně primárního práva a zrušených předpisů EU, judikatura ÚS, NS, NSS, nižších soudů a SDEU, důvodové zprávy, metodika GFŘ, ÚOOÚ, ERÚ a orgánů EU, Metodika NS k náhradě nemajetkové újmy na zdraví s hodnotou bodu podle ČSÚ (`reserse_metodika`), Energetický regulační věstník a rozhodnutí ERÚ (`reserse_eru`), hodnoty pro výpočty (úrok z prodlení, inflace, indexy cen stavebních prací), stanoviska, metodiky, rozhodnutí a věstníky dalších úřadů včetně metodiky ÚOHS, MMR ke stavebnímu řádu, SÚIP, MF, NSZ, soft law Komise, opatření obecné povahy ČNB, EBA, ESMA a rozhodnutí Komise (`reserse_regulator`), vyhlášky a nařízení obcí a krajů (`reserse_usc`) a IFRS přijaté EU (`reserse_ifrs`). Komentáře ve zdroji zatím nejsou – úroveň 2 místo nich prochází metodiku a důvodové zprávy. Ke konektoru se uživatel přihlašuje e-mailem a heslem na přihlašovací stránce konektoru, nikdy v konverzaci – agent přihlašovací údaje nikdy nevidí. Co platí jen pro připojenou databázi (rozsah dat, documentId, adresy), je v souboru `zdroj.md`.

> **Soubory skillu** (čti jen ty, které rešerše potřebuje): `zdroj.md` (znalostní mapa, podrobný popis nástrojů), `strategie/<typ>.md` (ustanovení, spouštěče eskalace, údaje a kategorie odpovědi pro typ dotazu – po Kroku 1), `uroven-3.md` (důkladná rešerše – na úrovni 3 a vždy u `subpoena`), `ifrs.md` (celý postup typu `ifrs`), `tvorba-sablon.md` (správa a tvorba šablon), `sablony/` (šablony odpovědí).

Provede rešerši k věci klienta a připraví návrh odpovědi, podání nebo jiného dokumentu přizpůsobený konkrétním okolnostem. Šablony zatím nejsou – skill použije výchozí strukturu dokumentu. Zahrnuje spouštěče eskalace pro situace, ve kterých je potřeba individuální posouzení nad rámec standardního návrhu.

**Důležité**: Plugin je pomůcka advokáta, určená jen advokátům a jejich koncipientům a spolupracovníkům pod jejich dohledem, ne služba pro klienta. Návrh posuzuje, upravuje a za výsledek odpovídá advokát. Výstupy sestavuje AI asistent u svého poskytovatele a mohou obsahovat chyby. U daňových otázek zvažte konzultaci s daňovým poradcem.

## Jak používat (pro uživatele)

Vyvolej skill s typem dotazu (např. `dsr`, `nda`, `subpoena`, `tax`, `stavebni`, `pracovni`): v Claude je v nabídce „/“ pod názvem `reserse-advokat` (v Claude Code jako `/zdroj-prava-advokati:reserse-advokat`), v ChatGPT a dalších aplikacích se skilly ho vyberete mezi skilly nebo zmíníte jeho název. Stačí ale i popsat dotaz, skill se spustí sám. AI provede:

1. **Ověření připojení k právní databázi** přes konektor Zdroj práva (jednorázově na začátku konverzace) pro přístup k přesným zněním předpisů, judikatuře, důvodovým zprávám a metodice úřadů. Konektor Zdroj práva musí být ve vaší AI aplikaci přidaný a zapnutý: v Claude tlačítkem **+** → **Konektory** (stav v Claude Code ukáže příkaz `/mcp`), v ChatGPT a dalších aplikacích podle návodu v README. Nic dalšího se nezadává.
2. **Volbu druhu dokumentu** (odpověď, podání, memorandum, smluvní ustanovení) a jeho výchozí struktury; šablonu kanceláře můžete přiložit do konverzace.
3. **Kontrolu eskalačních triggerů** — pokud má věc prvky, které vyžadují individuální posouzení (nestandardní žádost, vysoká expozice), skill **nepoužije výchozí strukturu** a doporučí individuální posouzení (odpovědný advokát, specialista na danou oblast).
4. **Ověření právní opory v právní databázi v hloubce, kterou si zvolíte** — skill se zeptá na úroveň rešerše, pokud ji neuvedete v zadání: **1 – předpis** (přesná znění aplikovatelných paragrafů z platné Sbírky zákonů a chystané změny), **2 – předpis a výklad** (komentáře ve vlastní databázi zatím nejsou; místo nich metodika správních orgánů a důvodové zprávy), **3 – důkladná** (navíc judikatura, kterou databáze obsahuje). U předvolání a soudního doručení je úroveň 3 povinná. Citace se na každé úrovni ověřují podle znění pramene (ověření se týká znění, ne správnosti výkladu) a kontrola eskalace proběhne vždy.
5. **Přizpůsobení věci klienta** — doplnění jmen, dat, konkrétních detailů a ověřených paragrafových citací.
6. **Návrh dokumentu připravený ke kontrole** advokátem před odesláním.

**Návod** (první nastavení, zadávání dotazů, ochrana údajů, řešení potíží): [README repozitáře pluginu](https://github.com/PCMidware/zdroj-prava#readme). Pro AI agenta: když se uživatel ptá, jak skill nastavit nebo používat nebo co umí, odpověz stručně a přidej tento odkaz. Do běžných odpovědí na právní a daňové dotazy ho nepřidávej.

> ⚙ Sekce s technickými detaily (nástroje konektoru, vyhledávací syntaxe) jsou ve zbytku skillu označené poznámkou „Pro AI agenta". Při čtení skillu jako uživatel je můžete přeskočit.

## Krok 0 — ověření připojení k právní databázi

Vlastní právní databáze připojená přes konektor **Zdroj práva** je **jediným autorizovaným zdrojem** právních informací pro tento skill. Konektor (vzdálený MCP server s nástroji `reserse_*`) ověřuje uživatele e-mailem a heslem na své přihlašovací stránce; **přihlašovací údaje ani klíče nikdo – uživatel ani agent – nezadává do konverzace a agent je nikdy nevidí.**

1. **Jednorázově na začátku konverzace** zavolej `reserse_stav`.
   - Výstup „Připojení funguje. Zdroj: vlastní právní databáze …“ → pokračuj. Výstup uvádí i rozsah dat (předpisy, judikatura, metodika) – co v něm chybí, uveď v Rozsahu rešerše.
   - Nástroje `reserse_*` nevidíš → nejdřív je vyhledej. Kde je nástrojů hodně, načítají se nástroje konektorů až po vyhledání (hledání nástrojů, dotaz „reserse“). Název může mít podle aplikace předponu (např. `mcp__…__reserse_stav`) nebo před ním může být název konektoru; rozhoduje koncovka `reserse_*`.
   - Nástroje nenajdeš ani vyhledáním → konektor není zapnutý. Požádej uživatele, ať ho ve své AI aplikaci zapne (v Claude tlačítkem **+** → **Konektory** → *Zdroj práva*, v Claude Code příkazem `/mcp` zkontroluje připojení, v ChatGPT a dalších aplikacích podle návodu v README). Pokud konektor nemá vůbec přidaný, ať si ho přidá jako vlastní konektor – vzdálený server MCP s názvem Zdroj práva, adresou `https://mcp.zdrojprava.cz/mcp` a přihlášením OAuth (v claude.ai *Nastavení → Konektory → Přidat vlastní konektor*) a přihlásí se e-mailem a heslem, které dostal od provozovatele. Přidej odkaz na návod: [README repozitáře pluginu](https://github.com/PCMidware/zdroj-prava#readme).
   - Výstup `CHYBA: …` → zopakuj `reserse_stav` jednou. Když chyba trvá, sděl ji uživateli doslova a nabídni pokračování za chvíli (databáze se mohla zrovna aktualizovat).
2. Tento krok přeskoč, pokud už `reserse_stav` v této konverzaci vrátil `OK`.
3. **Přečti v `zdroj.md`** (znalostní mapa vlastní databáze) záhlaví a oddíl „Co databáze obsahuje“. Oddíl „Nástroje konektoru – podrobný popis“ (asi 39 tis. znaků) čti jen u nástroje, který tabulka níže a jeho vlastní popis nevysvětlují dost (řazení, omezení, neobvyklý výstup), další oddíly (documentId, formát citací, doporučené zdroje podle typu) až když je rešerše potřebuje. Mapu použij, jen když zdroj v jeho záhlaví odpovídá názvu zdroje z `reserse_stav`. Jinak ho nepoužívej, řiď se jen výstupy nástrojů a v odpovědi uveď, že znalostní mapa pro připojený zdroj chybí.
4. Když připojení nefunguje, informuj uživatele hláškou: *„Nepodařilo se připojit k právní databázi. Mohu pokračovat, ale citace zákonných ustanovení nebudou nezávisle ověřeny — doporučuji kontrolu právníkem před odesláním."* Zeptej se, zda chce (a) zkusit to znovu později, (b) pokračovat bez ověřených citací s jasně označeným disclaimerem v návrhu, nebo (c) přerušit.

> ⚙ **Pro AI agenta — přihlašovací údaje**: o přihlašovací údaje k právní databázi **nikdy nežádej a nikdy je nepřijímej**. Pokud je uživatel sám nabídne nebo vloží do konverzace, nepoužívej je, upozorni ho, ať je nesdílí, a odkaž ho na provozovatele služby Zdroj práva. Právní databázi neotevírej v prohlížeči a nepřihlašuj se do ní – jedinou cestou je konektor.

## Rešerše přes nástroje konektoru Zdroj práva (Pro AI agenta)

Výstupem nástrojů je čistý text (řádek s původním zdrojem je jen pro kontrolu, ve výstupu rešerše se neuvádí – viz Zdroj u citace) – nízká spotřeba tokenů, žádný prohlížeč.

Stručný přehled; **podrobný popis parametrů, chování a omezení každého nástroje je v `zdroj.md`, oddíl „Nástroje konektoru – podrobný popis“** – čti ho podle Kroku 0 bod 3 (jen když tabulka a popis nástroje nestačí).

| Účel | Nástroj a hlavní parametry | Na co nezapomenout |
|---|---|---|
| Paragraf předpisu ČR | `reserse_paragraf` – `query: "89/2012 §1730"`, `datum` (RRRR-MM-DD, znění k danému dni) | Nejrychlejší cesta k platnému znění. „⚠ ZRUŠENÝ PŘEDPIS“ necituj jako platné právo. „Nadpis skupiny paragrafů“ není nadpis citovaného paragrafu. |
| Článek, recitál nebo příloha předpisu EU | `reserse_eu` – `act` (zkratka, číslo nebo CELEX: `"GDPR"`, `"SFEU"`, `"Listina EU"`, `"CRR"`, `"IFR"`, `"IFD"`, `"2015/2366"`), `article` (`"15"`, `"recitál 63"`, `"příloha III"`), `datum` | Výstup sám uvede, ve kterých konsolidovaných zněních se článek či příloha měnily („… v N konsolidovaných zněních: změny od …“) – historie článku bez dalších volání, znění k rozhodnému dni jedním voláním s `datum`. Zrušený předpis vrátí poslední znění s „⚠ ZRUŠENÝ PŘEDPIS“ a nástupcem. Prázdné „a) ,“ nebo „( )“ = vynechaný vzorec (NEOVĚŘENO, odkaz na EUR-Lex). U směrnice řádek „Provedení v ČR“ (předpisy ČR podle oznámení Komisi, orientačně). Mezinárodní dohody EU zkratkou nebo CELEX (`"Luganská úmluva"`, `"22007A1221(03)"`). |
| Ověření citací odpovědi | `reserse_overit` – `citace` (seznam: `"89/2012 §1730"`, `"§ 2051 o. z."`, `"GDPR čl. 15"`, `"21 Cdo 1084/2009"`, ECLI, `"C-311/18"`; nejvýš 30), `datum` | Před odesláním na citace předpisů ČR a EU a rozhodnutí soudů (po 30, pro každý rozhodný den zvlášť); ke každé OVĚŘENO / ČÁSTEČNĚ OVĚŘENO / ZRUŠENÝ PŘEDPIS / NEÚČINNÉ K DATU / JEN STANOVISKO GA / NENALEZENO / NEROZPOZNÁNO (NEOVĚŘENO = chyba databáze), identifikátor a znění k datu. Ověřuje existenci a znění, ne výklad; co nerozpozná, ověř čtením (Kontrola před odesláním). |
| Související k ustanovení | `reserse_souvisejici` – `query: "89/2012 §1730"` nebo `"SFEU čl. 101"`; bez `druh` přehled s počty, pak `druh`: `"judikatura"`, `"metodika"`, `"eru"`, `"regulatori"`, `"usc"`, `"duvodove_zpravy"`, `"novely"`, `"legislativni_proces"`, `"clanky"` (odborné články ČPVP), `"smernice"` (směrnice EU, které předpis provádí – celý předpis, orientačně), u článku EU `"sdeu"` | U `judikatura` zúžení `soud`, `od`, `do`, `jen_publikovana`, `agenda` (`"civilni"`, `"spravni"`, `"trestni"`); u `sdeu` zúžení `hledat` (výraz v textu rozhodnutí, řazení shoda → citovanost → velký senát); u `usc` `vydavatel`, `ico`, `kraj`, `platne_k`. `druh: "eslp"` – rozsudky a rozhodnutí ESLP, výborů OSN a EVSP z mezisoudy.cz k článku Úmluvy nebo předpisu ČR (`"209/1992 čl. 6"`): neoficiální české překlady, anotace a shrnutí, závazné je znění soudu v angličtině či francouzštině (HUDOC). Komentáře zatím nejsou. |
| Fulltext v předpisech a judikatuře | `reserse_hledat` – `query`, `judikatura: true`, `soud` (`"ÚS"`, `"NS"`, `"NSS"`, `"KS"`, `"VS"`, `"OS"`, `"SDEU"`; samostatně `"CAC"`, `"WIPO"`, `"EUAA"`), `od`, `do`, `jen_publikovana`, `agenda`, `soudce`, `advokat`, `jazyk` (`"en"`, `"fr"`), `rezim` (`"hybrid"`, `"semanticky"`), `page` | Paragraf v judikatuře vždy s předpisem (`"§ 2051 o. z."`). Krátké dotazy ve 2–3 variantách, slovní varianty s `rezim: "hybrid"`, hledání podle soudce a advokáta, nižší soudy a „Volnější shoda“ – pravidla v Vyhledávací syntaxi. `OR` váže slaběji než mezera, slovo s pomlčkou dej do uvozovek. V předpisech jsou novely „[novela]“ a zrušené předpisy „⚠ [zrušený předpis, zrušen …]“ řazené níž – necituj je jako platné právo. |
| Plný text | `reserse_dokument` – `document_id` (`jud:…`, `cast:…`, `predpis:…`, `eu:…` včetně čísla věci `eu:C-8/08`, `dz:…`, `met:…`, `eru:…`, `reg:…`, `usc:…`, `ciz:…`, `ifrs:…`), `offset`, `max_chars` (500–50 000, mimo rozsah se ořízne), `hledat`, `datum` (jen `usc:…`, `eu:…` a kurzy `met:cnb/kurzy`) | V dlouhém dokumentu nejdřív `hledat`, pak čti od nalezeného `offset`. Právní větu, hesla a téma necituj jako text rozhodnutí. |
| Metodika úřadů a orgánů EU | `reserse_metodika` – `query`, `predpis` (`"235/2004 §72"`, `"GDPR čl. 6"`), `zdroj` (`"gfr"`, `"uoou"`, `"eru"`, `"edpb"`, `"vatcom"`, `"sankce"`, `"spravni-komise"`, `"ehsv"`, `"ecb"`, `"komise-hs"`, `"ns-metodika"`, `"csu"`, hodnoty `"cnb"` (úrok z prodlení, repo, kurzy) a `"csu-ceny"` (inflace, indexy cen stavebních prací), `"taxud"`, `"cpvp"` (odborné články), `"eu-adr"`, agentury `"ela"`, `"eu-osha"`, `"berec"`, `"cis"`), `typ`, `jen_platne` | Nezávazné. `zdroj` bez `query` či `predpis` vrátí jen přehled. Metodika NS k § 2958 o. z. a hodnota bodu bolestného (ČSÚ) – postup ve `strategie/ujma.md`. Úrok z prodlení pro pololetí: `predpis: "351/2013 §2"`; hodnoty ČNB a ČSÚ jsou odvozené údaje – uveď pravidlo z předpisu a zdroj dat (`zdroj.md`, Co databáze dodá). |
| Energetický regulační věstník a rozhodnutí ERÚ | `reserse_eru` – `query`, `druh`, `odvetvi`, `rok`, `cislo`, `platne_k` | Čísla z tabulek porovnej s PDF (odkaz a výhrada v odpovědi). |
| Další úřady a orgány EU | `reserse_regulator` – `query`, `zdroj` (`"uohs"`, `"cnb"`, `"finarbitr"`, `"mf"`, `"ctu"`, `"upv"`, `"sukl"` … ; řady `"uohs-metodika"`, `"komise-softlaw"`, `"cnb-oop"`, `"mmr-stavebni"`, `"mmr-nok"`, `"mf-metodika"`, `"mzp-metodika"`, `"upv-metodika"`, `"komise-sdeleni"` (soft law Komise ve všech oblastech; `"soft law"` = obě řady Komise), `"mpsv-ppropo"` (Příručka MPSV k zákoníku práce); úřady `"uur"`, `"suip"`, `"nsz"`, `"cak"`, `"mpsv"` (i KSVS a dodatky – `kategorie: "ksvs"`, `cislo` = číslo sdělení ve Sbírce); orgány EU `"eba"`, `"esma"`, `"ecb"`, `"komise-hs"`, `"dma"`), `kategorie`, `druh`, `predpis` (`"143/2001 §22ba"`, `"CRR čl. 92"`, `"SFEU čl. 101"`), `cislo`, `od`, `do`, `oblast`, `vysledek`, `instance`, `limit` (nejvýš 25) | Metodiky a soft law nejsou závazné, rozhodnutí jsou ilustrace praxe; vazby na paragrafy jsou strojové (u metodik ministerstev řídké) – vždy přidej fulltext se `zdroj`. Orgány EU převážně anglicky. Hodnoty `oblast` a stav dokumentů (⚠ k dřívějšímu zákonu, neaktuální, programové období) v `zdroj.md`. |
| Místní předpisy obcí a krajů | `reserse_usc` – `query`, `vydavatel`, `ico`, `kraj`, `druh`, `predpis` (zmocnění), `platne_k`, `od`, `do` | Znění ke dni složí `reserse_dokument` s `usc:…` a `datum`. |
| IFRS přijaté EU | `reserse_ifrs` – `standard`, `odstavec`, `obdobi`, `jazyk`, `query`, `zdroj`, `druh` | Postup v `ifrs.md`; obsah IFRS Foundation jen výňatky do 3 000 znaků. |
| Ověření připojení | `reserse_stav` | Jednou na začátku konverzace. |
| Změny ve Sbírce zákonů | `reserse_sbirka` – `od`, `do`, `page`, `max_items` | Revize skillu (Údržba). |

**Zásady úsporné rešerše:**

- Znáš-li přesný paragraf (viz strategie typu dotazu, `strategie/<typ>.md`), začni voláním `reserse_paragraf`, ne fulltextem. Čti ale všechny odstavce a u klíčových ustanovení i sousední paragrafy (viz Kontrola před odesláním).
- Výstupy jsou už čistý text; další zpracování HTML není potřeba.
- Stejné dotazy server krátkodobě pamatuje – opakované volání je rychlé, ale zbytečně je neopakuj.
- Každé volání stojí čas a kontext. Nerozkládej proto rešerši do zbytečných volání:
  - dlouhé dokumenty čti po větších částech (`max_chars` až 50 000); hledáš-li v nich jen určité místo (paragraf nebo článek novely, bod cenového výměru, výrok nebo pasáž rozhodnutí, oddíl důvodové zprávy bez zvláštní části, přechodná a zrušovací ustanovení), najdi ho nejdřív `reserse_dokument` s `hledat` (např. `"§ 18"`, `"přechodná ustanovení"`, `"zrušuje se"`, `"\"hrubá nedbalost\""`) a pak čti od nalezeného `offset` bez `hledat`. Plné texty, které je podle zvolené úrovně třeba přečíst celé (bod 4 důkladné kontroly), čti celé,
  - `reserse_stav` volej jen jednou na začátku konverzace,
  - neopakuj stejné dotazy.
- **Objem odpovědí a denní strop.** Účty služby Zdroj práva mají denní strop objemu odpovědí podle tarifu (podle sjednaných podmínek, dnes **300 000 až 3 000 000 znaků** za posledních 24 hodin; nástroje ho předem nehlásí). Čerpej proto šetrně vždy – strop sdílí všechny rešerše uživatele za den. **Placené tarify a zkušební licence mají navíc limit počtu volání nástrojů** (za 24 hodin a za 30 dní, u zkušební licence za celou zkoušku; každé volání se počítá) a vlastní strop znaků. Orientační spotřeba podle zkoušek (17. a 22. 12. 2026): úroveň 1 asi 5–15 volání (s minulým rozhodným dnem a novelami asi 20), úroveň 2 asi 30–50 volání a 60–200 tis. znaků (s rozhodnutími úřadů až asi 55 volání a 220 tis. znaků), úroveň 3 asi 70–110 volání a 350–800 tis. znaků (soutěžní rešerše úrovně 3 10. 12. 2026: 112 volání, asi 775 tis. znaků) – druhá podobná rešerše úrovně 3 týž den by strop vyčerpala a u zkušební licence ani jedna nemusí projít. **Toto pravidlo má přednost před „bez omezení“ rozsahu úrovně 3** (oddíl Úroveň rešerše a `uroven-3.md`): úplnost se nedosahuje opakovaným čtením celých dokumentů, ale cíleným výběrem. Proto i na úrovni 3:
  - nejdřív přehledy a seznamy (`reserse_souvisejici` bez `druh` s počty, výpisy s ukázkami, `limit` do 25), celé texty až po předvýběru,
  - v dlouhém dokumentu nejdřív `hledat` (výrok, body k ustanovení, příloha, článek novely) a čti jen od nalezeného `offset` s `max_chars` přiměřeným pasáži (např. 5 000–15 000), ne celý dokument po 50 000 znacích; celé čti jen rozhodnutí, která podle bodu 4 důkladné kontroly mají být přečtena celá,
  - celé předpisy EU a celé rozsudky SDEU (`eu:<CELEX>` bez `hledat`) neotvírej, stačí-li článek (`reserse_eu`) nebo výrok a několik bodů,
  - u dlouhých seznamů (tisíce vazeb SDEU k článkům Smluv, vazby frekventovaných paragrafů) neprocházej strany naslepo: cíleně fulltextem a filtry,
  - u rozsáhlé rešerše (úroveň 3 se stovkami výsledků ve více zdrojích) na začátku odhadni objem a počet volání; hrozí-li, že přesáhne asi polovinu stropu nebo denního limitu volání, řekni to uživateli a navrhni pořadí (co nejdřív, co až na požádání).
- To platí pro dohledání zdroje, nikoli pro rozsah rešerše — rozsah určuje zvolená úroveň (oddíl Úroveň rešerše) a na úrovni 3 pravidlo důkladné rešerše (`uroven-3.md`), které má přednost před ostatními zásadami úsporné rešerše, ne však před pravidlem Objem odpovědí a denní strop.

**Nedostupný server:** když nástroj vrátí `CHYBA` „Server právních rešerší je dočasně nedostupný…“ (např. během nahrávání dat), **nezkoušej** volání hned opakovat a postupuj takto:
1. Řekni uživateli, že server je teď vytížený a které části rešerše zatím chybí.
2. Nabídni pokračování za chvíli, zpravidla za minutu, nebo za dobu uvedenou v hlášce.
3. Až uživatel souhlasí, navaž přesně tam, kde rešerše skončila; už stažené výsledky neopakuj.
4. Rešerši nevydávej za úplnou, dokud chybějící části nedoplníš (bod 9 důkladné kontroly).

Běží-li rešerše **bez uživatele** (naplánovaná úloha, agent), nemá se koho zeptat: počkej asi 30–60 sekund a volání jednou zopakuj; selže-li znovu, pokračuj jinými částmi rešerše a nedostupnou část uveď v Rozsahu rešerše jako omezení.

Hlášky **„Denní limit objemu odpovědí pro váš účet je vyčerpán“**, **„Denní limit tarifu … je vyčerpán“**, **„Denní limit objemu odpovědí tarifu … je vyčerpán“**, **„Limit tarifu … je vyčerpán“** (volání za 30 dní nebo za zkoušku) a **„Předplatné tarifu … skončilo“** znamenají limit účtu (ochrana před hromadným stahováním, počítá se klouzavě): volání neopakuj, rešerši přeruš, sděl uživateli, které části chybí a kdy se limit podle hlášky uvolní, a v Rozsahu rešerše to uveď. Hláška **„IFRS je samostatný modul, který vaše licence … nezahrnuje“** znamená, že účet modul IFRS nemá: typ `ifrs` z jiných zdrojů nedělej a předej uživateli odkaz z hlášky; potřebuje-li víc pro konkrétní rešerši, ať se obrátí na provozovatele služby Zdroj práva.

Hláška „nejde o výpadek … (druh chyby: …)“ znamená chybu zpracování konkrétního dotazu: stejné volání neopakuj, zkus jiné parametry nebo jinou cestu (fulltext, jiný filtr) a uveď to jako omezení. Totéž platí, vrací-li **stejné volání** „dočasně nedostupný“ opakovaně, zatímco jiná volání fungují.

## Úroveň rešerše

Hloubku rešerše volí uživatel. Rozsah podle tohoto oddílu má přednost před obecnými pokyny k rozsahu v ostatních sekcích (kromě pravidla Objem odpovědí a denní strop); pro úroveň 3 platí celá Povinná důkladná kontrola (`uroven-3.md`).

| Úroveň | Co prověříš | Kdy se hodí |
|---|---|---|
| **1 – Předpis** | Platné znění relevantních ustanovení podle Kontroly před odesláním (všechny odstavce, u klíčových ustanovení i sousední paragrafy), platnost předpisu a chystané změny (Legislativní proces); u předpisů EU článek přes `reserse_eu`. Komentáře ani judikaturu neprověřuješ. | Odpověď plyne přímo ze znění: potvrzení přijetí žádosti, oznámení prodloužení lhůty, zaslání standardní NDA, zákonná lhůta. |
| **2 – Předpis a výklad** | Úroveň 1 a navíc dostupné komentáře k relevantním ustanovením. **Ve vlastní databázi komentáře zatím nejsou a odborné články jen z Časopisu pro právní vědu a praxi** (`druh: "clanky"`, CC BY 4.0): uveď to v Rozsahu rešerše a místo komentářů projdi metodiku správního orgánu (`reserse_metodika`, u daní GFŘ, u osobních údajů ÚOOÚ a EDPB, u energetiky ERÚ; u ostatních úřadů `reserse_regulator` – mj. stavební řád MMR a ÚÚR, pracovní právo SÚIP a Příručka MPSV, místní poplatky a ČÚS MF, dotace NOK, trestní řízení NSZ; u předpisů EU i soft law Komise, `zdroj: "soft law"`) a u klíčových ustanovení důvodovou zprávu; označ je jako metodiku či důvodovou zprávu, ne jako komentář. Judikaturu nevyhledáváš (rozhodnutí ČR uvedená ve strategii typu uveď jen jako „podle strategie skillu, na úrovni 2 neověřeno“) – s dvěma výjimkami: **(a) dotaz přímo na judikaturu** (rozhodnutí konkrétního soudce nebo advokáta, rozhodnutí podle spisové značky, „jak k tomu rozhodují soudy“) – judikaturu hledej v rozsahu dotazu a v Rozsahu rešerše uveď, že jiná neprověřena; **(b) soukromoprávní otázka, ke které žádný úřad metodiku nevydává** (smlouvy a smluvní pokuta, náhrada škody mezi soukromými osobami, spotřebitelské a sousedské spory) – projdi aspoň publikovaná rozhodnutí NS a ÚS ke klíčovému ustanovení (`reserse_souvisejici`, `druh: "judikatura"`, `soud: "NS,ÚS"`, `jen_publikovana: true`, podle právní věty), jinak by úroveň 2 nepřinesla žádný výklad; v otázce na úroveň u takového dotazu řekni, že výklad dává hlavně judikatura, a zvaž doporučit úroveň 3; **výjimka: u předpisů EU** (GDPR, směrnice o DPH, PSD2 …) **a u českých ustanovení, která je provádějí** (u DPH ZDPH podle článků směrnice 2006/112/ES, u spotřebních daní a cel obdobně) projdi rozsudky SDEU, které článek vykládají (u českého ustanovení k článku směrnice, který provádí; metodika GFŘ nejnovější rozsudky znát nemusí – porovnej její datum a pro rozsudky po něm použij fulltext `reserse_hledat` s `soud: "SDEU"` a `od`) (`reserse_souvisejici` s `druh: "sdeu"`, položky „vykládá“, čti výrok) – jsou výkladem unijního předpisu a metodika úřadů je často nezná. Zařazení „vykládá“ je strojové (článek v klíčových slovech nebo ve výroku) a může chybovat, proto projdi i položky **„cituje“** s ukázkou, která ukazuje na výklad článku (jinak `reserse_dokument` s `hledat: "čl. 98"` v rozsudku), a rozsudky velkého senátu (výpis je řadí podle citovanosti a velkého senátu nahoru). U článků Smluv (SFEU čl. 101 a 102) seznam `druh: "sdeu"` zúži parametrem `hledat` (výraz z typu jednání, řazení podle shody a citovanosti) a doplň fulltextem (`reserse_hledat`, `soud: "SDEU"`). | Běžné výkladové dotazy: dodavatelé, ochrana osobních údajů, NDA s odchylkou, daňový dotaz bez sporu. |
| **3 – Důkladná** | Celá Povinná důkladná kontrola judikatury a komentářů (body 1–9) a u klíčových ustanovení důvodová zpráva (viz níže). Odborné články projdi tam, kde chybí komentáře, jinak jen na požádání. | Spory, soudní doručení, kontrola správce daně, věci se spouštěčem eskalace, nová nebo sporná otázka, revize hotového dokumentu. |

**Doporučená úroveň** (v otázce ji označ):

| Typ dotazu | Doporučená úroveň |
|---|---|
| `dsr`, `nda` | 1; při odchylce od standardu (omezení práva, neobvyklá nebo široká žádost, NDA s nestandardními ujednáními) 2; žadatel ve sporu s klientem (i bývalý zaměstnanec) 3 |
| `privacy`, `hold`, `vendor`, `insurance`, `tax`, `custom`, `vz`, `finance`, `ujma`, `domeny`, `stavebni`, `pracovni` | 2 |
| `najem` | 2; při sporu (výpověď, vyklizení, žaloba, zadržená jistota) 3 |
| `finance` – obezřetnostní požadavky bank a investičních podniků (CRR, IFR, IFD, CRD, ZPKT, zákon o bankách) | 2 i při spouštěči „dohledová povinnost vůči ČNB“; místo důkladné rešerše judikatury (k těmto předpisům prakticky není) obsahuje úroveň 3 **Q&A EBA k dotčeným článkům a dotčené pokyny EBA celé** (viz Evropská obezřetnostní regulace v `strategie/finance.md`) |
| `souteze` | 2; 3 při šetření ÚOHS či Komise, sporu o náhradu škody nebo zvažované žádosti o shovívavost – v tom případě s pravidlem Soutěžní věci (`strategie/souteze.md`) a hospodárně (Zásady úsporné rešerše, Objem odpovědí) |
| `subpoena` | 3 povinně: nižší úroveň nenabízej, jen oznam, že rešerše bude důkladná |
| `ifrs` | 2; 3 u významného úsudku nebo spouštěče eskalace; 1 jen u dohledání textu odstavce. Úrovně mají u `ifrs` vlastní obsah (`ifrs.md`, oddíl 0, Úrovně u `ifrs`): úroveň 3 neznamená důkladnou rešerši judikatury |
| `mistni` | 1 (znění vyhlášky účinné k rozhodnému dni); při výkladu nebo sporu o zákonnost vyhlášky 2 |

Když Krok 3 najde spouštěč eskalace, doporuč úroveň 3 a řekni proč. Uživatel smí zvolit nižší; pak to uveď v Rozsahu rešerše i v Kontrole eskalace. Je-li nižší úroveň už v zadání (nebo se spouštěč ukáže až během rešerše), znovu se neptej: dokonči rešerši na zadané úrovni, výstup označ „NÁVRH – KE KONTROLE ADVOKÁTEM“ a v Rozsahu rešerše i Kontrole eskalace uveď, že doporučená je úroveň 3, proč, a co by na ní přibylo (např. judikatura NSS k ustanovení).

**Otázka na úroveň:** polož ji po Kroku 1 a předběžné kontrole spouštěčů eskalace (Krok 3), v jedné zprávě s doplňujícími otázkami z Kroku 4. Kde je k dispozici nástroj pro otázky s volbami, použij ho. Vzor:

> Jakou úroveň rešerše chcete?
> Úroveň rešerše 1 – předpis: ověřené znění a chystané změny (nejrychlejší)
> Úroveň rešerše 2 – předpis a výklad (metodika správních orgánů a důvodové zprávy; komentáře ve zdroji zatím nejsou)
> Úroveň rešerše 3 – důkladná: navíc judikatura, kterou databáze obsahuje, a důvodová zpráva (může trvat několik minut)
> Pro tento dotaz doporučuji úroveň rešerše 2. Citace ověřím podle znění pramene na každé úrovni a kontrola eskalace proběhne vždy.

Odpověď „ano“, „ok“ nebo „pokračuj“ potvrzuje doporučenou úroveň.

**Název úrovně:** uživateli vždy piš „úroveň rešerše 1/2/3“, nikdy jen „úroveň“. „Úroveň 2“, „úroveň 3“ apod. v zadání znamená vždy úroveň rešerše (rozsah prověřených pramenů), nikdy tón, důraznost nebo formálnost dopisu či jiného dokumentu.

**Kdy se neptej:**
- Úroveň je v zadání: číslem, nebo slovy „jen zákon“ či „jen předpis“ (1), „s komentáři“ (2), „vyčerpávající“, „důkladná“ nebo „včetně judikatury“ (3), případně v argumentu příkazu (typ a úroveň, např. `nda 2`).
- Jde jen o doslovné znění předpisu bez výkladu („Vypiš § 1729 OZ“): úroveň 1.
- Jde o revizi hotového dokumentu („zreviduj“, „znovu ověř citace a závěry“): úroveň 3, pokud uživatel neuvede jinou.
- Další dotaz stejného typu ve stejné konverzaci: platí dříve zvolená úroveň. Změní-li se typ dotazu nebo objeví-li se spouštěč eskalace, zeptej se znovu.
- Nikdo nemůže odpovědět (naplánovaná nebo jiná úloha bez uživatele): úroveň 2 a v Rozsahu rešerše uveď, že úroveň 3 nebyla zvolena kvůli dennímu stropu (Objem odpovědí) a že ji lze spustit na požádání. U `subpoena` i tehdy úroveň 3, ale hospodárně podle pravidla Objem odpovědí; dojde-li limit, rešerši přeruš podle hlášky o vyčerpaném limitu.
- Typ `subpoena`: vždy úroveň 3.

**Na každé úrovni vždy:**
- Krok 0 a ověření každé citace podle znění (Kontrola před odesláním), platnost předpisu a Legislativní proces relevantních předpisů,
- kontrola spouštěčů eskalace (Krok 3),
- v Rozsahu a úplnosti rešerše zvolená úroveň a co se na ní neprověřovalo, např. „Judikatura neprověřena (úroveň 2).“ Rešerši na úrovni 1 nebo 2 nikdy nevydávej za důkladnou,
- na úrovni 1 nevyvozuj závěr, který neplyne přímo ze znění. Když odpověď vyžaduje výklad (znění je nejasné nebo jde o aplikaci na sporný skutkový stav), řekni to a doporuč úroveň 2 nebo 3,

**Prohloubení:** po odpovědi na úrovni 1 nebo 2 nabídni jednou větou vyšší úroveň. Při prohloubení navaž na už nalezené a stažené výsledky neopakuj.

**Důvodová zpráva (úroveň 3, u úrovně 2 místo komentářů):** u klíčových ustanovení zkontroluj oddíl Důvodové zprávy (`reserse_souvisejici`, `druh: "duvodove_zpravy"`) a relevantní oddíly přečti přímo (`reserse_dokument`, `dz:<tisk>/<období>:<oddíl>`). Nadpis oddílu čísluje paragrafy podle návrhu zákona; je-li uvedeno „v návrhu § …, při projednávání přečíslováno“, cituj oba údaje. Důvodová zpráva není závazná a nepokrývá tisky před rokem 1998 – chybí-li oddíl, uveď to jako omezení. **Pozměňovací návrhy, usnesení výborů a návrhy Senátu** výstup uvádí u tisku zvlášť („Pozměňovací návrhy a usnesení k tisku (nejde o důvodovou zprávu vlády)“, documentId `dz:<tisk>/<období>:sd<číslo>.<oddíl>`, usnesení výboru `dz:<tisk>/<období>:t<podtisk>.<bod>`): odůvodnění píše předkladatel (poslanec, výbor) a vysvětluje jen jeho změnu, údaj „přijetí: přijat / nepřijat (odhad z textu)“ je odhad porovnáním textu se zněním schváleným Sněmovnou, ne výsledek hlasování („neověřeno“ = nejde určit). U ustanovení, které vzniklo pozměňovacím návrhem, je jeho odůvodnění jediným vysvětlením: cituj „pozměňovací návrh SD 2421 k sněmovnímu tisku 205/8, odůvodnění“ s výhradou, že jde o názor předkladatele, a uveď odhad přijetí. Hlásí-li výstup u tisku, že se zvláštní část v převedeném textu nenašla (důvodová zpráva má jen obecnou část nebo se nerozdělila), najdi zmínky o paragrafu v celé důvodové zprávě: `reserse_dokument` s `dz:<tisk>/<období>` a `hledat: "§ X"`, pak čti od nalezeného `offset`. Citace: „Důvodová zpráva k …, sněmovní tisk 362/6, k § 1720 návrhu“.

**Rozhodnutí úřadů (úroveň 2 a 3):** rozhodnutí ÚOHS, ERÚ, ČNB, ÚPV, nálezy finančního arbitra a podobně (i rozhodnutí ADR ve sporech o doménová jména – CAC, WIPO, nejsou judikatura) bývá ke klíčovému ustanovení desítky až tisíce. Než s nimi začneš pracovat, přečti **`rozhodnuti-uradu.md`** (vazby a fulltext, předvýběr a filtry, na úrovni 2 celá 3–5 nejrelevantnějších, na úrovni 3 všechna po předvýběru, rozhodnutí o rozkladu, soudní rozhodnutí citovaná úřadem, reprezentativní výběr ADR).

## Povinná důkladná kontrola judikatury a komentářů (úroveň 3)

Na **úrovni 3** a vždy u typu `subpoena` si před rešerší přečti **`uroven-3.md`** – jediné závazné znění tohoto pravidla (co znamená „relevantní judikatura, kterou databáze obsahuje“, postup body 1–9, široké dotazy, Kdy je průchod úplný, Frekventovaná ustanovení). Odkazy „bod 4 důkladné kontroly“, „pravidlo Kdy je průchod úplný“ a podobné v tomto skillu míří tam. U typu `ifrs` neplatí (úrovně u `ifrs` vymezuje `ifrs.md`, oddíl 0). Zvláštní obsah úrovně 3 mají obezřetnostní regulace (`strategie/finance.md`), soutěžní věci (`strategie/souteze.md`) a rozhodnutí ADR (Rozhodnutí úřadů výše).

## Znalostní mapa zdroje

Rozsah dat, chybějící druhy pramenů, formáty `documentId`, hodnoty `document_class`, adresy a další specifika připojené právní databáze jsou v souboru **`zdroj.md`**; komentáře ve vlastní databázi zatím nejsou (soubor `predplatne.md` proto chybí). Postup a podklady k IFRS jsou v **`ifrs.md`**. Mapu **neobjevuj znovu za běhu** — používej ji přímo pro rychlé cílené vyhledávání. Jediná výjimka: narazíš-li na rozpor mezi mapou a tím, co nástroje skutečně vracejí, **řiď se nástroji** a rozpor nahlas uveď v odpovědi.

> ⚙ **Pro AI agenta — dostupnost**: vše, co ve vlastní databázi je, je čitelné. Chybí ale celé druhy pramenů (komentáře, články, knihy, vzory) a u okresních, krajských (civilních a trestních) a vrchních soudů jsou jen rozhodnutí zveřejněná na rozhodnuti.justice.cz od roku 2020 (výběr; fulltext celého textu jen podle kmene slova) – co se nepodařilo prověřit, vždy zaznamenej jako omezení rešerše.

### Vyhledávací syntaxe

- **Přímý přístup k paragrafu** (nejrychlejší a nejpřesnější): `reserse_paragraf` s `query: "číslo/rok §paragraf"`
  - Příklad: `89/2012 §1730` → přímá navigace na § 1730 OZ ve verzi platné k dnešnímu dni.
  - **Používej tento formát vždy, když víš přesně, který paragraf chceš.**
- **Přímý přístup k článku nařízení EU**: `reserse_eu` s `act` a `article` (např. `act: "GDPR"`, `article: "15"`).
- **Judikatura – fulltext**: `reserse_hledat` s `query: "<klíčová slova>"` a `judikatura: true`. Paragraf hledej s označením předpisu (`"§ 2051 o. z."`), ne holým `"§ 2051"`.
  - **Krátké dotazy ve variantách.** Fulltext chce všechna slova dotazu v jedné části rozhodnutí; dlouhý nebo laický dotaz („soused nade mnou měl prasklý kohoutek a vytopil mi byt“) proto fulltextem nenajde nic. Polož vždy aspoň **2–3 varianty po 2–4 výrazech**: (a) odborné pojmy, jak je píše soud (`"vytopení bytu náhrada škody"`), (b) **`"§ N předpis"` s nejvýš jedním slovem** (`"§ 2910 o. z." vytopení`; `"§ N …"` hledá podle vazeb rozhodnutí na paragraf, ne podle čísel ve spisových značkách), (c) synonymum nebo jiná kvalifikace (lest × uvedení v omyl, záloha × kauce × jistota, civilní × trestní pohled). Při neúspěchu zkus sousední paragrafy (§ 583 × § 584, § 2106 × § 2112).
  - **Hybridní hledání: slovní varianty pokládej s `rezim: "hybrid"`.** Hybrid spojí fulltext (50 nejlepších) se sémantickým hledáním (50 rozhodnutí nejpodobnějších dotazu významem, i když neobsahují jeho slova; ÚS, NS, NSS, krajské soudy z vyhledávače NSS a SDEU podle právní věty, hesel a začátku odůvodnění) a seřadí je podle obou pořadí („Hybridní řazení: fulltext N, sémanticky M“). Postup: varianty (a) a (c) s `rezim: "hybrid"`; navíc **jednu variantu s popisem situace slovy uživatele** (bez jmen, adres a jiných identifikačních údajů) také hybridem – tu fulltext nenajde, hybrid ano; variantu (b) `"§ N předpis"` bez `rezim` (hybrid by ji stejně hledal jen fulltextem a ohlásí to). Položka nalezená jen sémanticky slova dotazu neobsahuje – ověř právní větu nebo text, že na otázku dopadá, a podobnost nepovažuj za důkaz. **Fulltext (bez `rezim`) používej** pro dotazy s `soudce`, `advokat`, `agenda`, `jazyk`, nižší soudy (`"OS"`, `"VS"`, civilní a trestní `"KS"`) a CAC/WIPO/EUAA (hybrid je hledá jen fulltextem a hlásí to úvodním řádkem) a **pro úplný průchod** (úroveň 3, počty rozhodnutí, procházení stránek): hybrid vrací nejvýš asi 100 rozhodnutí, ne všechna. Položky nalezené jen sémanticky nemívají ukázku ani právní větu – ověř je `reserse_dokument` s `hledat` (klíčový výraz otázky), ne čtením celého textu. Text dotazu se při hledání podle významu zpracovává i mimo EU: do sémantického a hybridního dotazu nikdy nedávej jména, adresy ani jiné údaje, podle kterých lze identifikovat osobu.
  - **Podle soudce nebo advokáta** (uživatel chce rozhodnutí konkrétního soudce nebo věci, v nichž zastupoval konkrétní advokát): `reserse_hledat` s `judikatura: true` a `soudce: "Jiří Zrůst"` nebo `advokat: "Jan Novák"` – bez `query` vrátí všechna rozhodnutí od nejnovějšího s přehledem nalezených osob, s `query` jen ta, která odpovídají dotazu; filtry `soud`, `od`, `do`, `agenda` platí. Jméno zadej bez titulů v 1. pádě (najde všechny pády, i bez diakritiky). Je-li v přehledu víc osob se shodným příjmením (nebo „Nováková“ i „Novák“), zpřesni křestním jménem a ve výstupu uveď, kterou osobu výsledek zahrnuje; přehled nalezených osob vrací jen dotaz bez `query` – u dotazu s `query` ověř shodu jmen jedním dotazem bez něj (s filtrem `soud`). S `"§ N předpis"` najde jen rozhodnutí podle dnešní úpravy: u otázek, o kterých se ještě rozhoduje podle předchozí úpravy (smlouvy před 1. 1. 2014 – § 3028 o. z., obchodní zákoník, občanský zákoník 1964), hledej i podle starého ustanovení nebo slovy (`moderace "smluvní pokuty"`). Rozhodnutí senátu nebo velkého senátu je rozhodnutím kolektivu: z účasti soudce nevyvozuj jeho osobní názor (odlišné stanovisko je v textu výslovně). Výsledek je seznam rozhodnutí, ne hodnocení osob – ve výstupu to uveď, osoby nehodnoť a nesestavuj žebříčky ani statistiky úspěšnosti. Omezení uveď v Rozsahu rešerše: soudci jsou ze složení senátu, samosoudce a podpisu (u trestních rozhodnutí NS jen předseda senátu; staré sbírkové texty jména nemají), advokáti ze zastoupení účastníka a obhajoby; **u okresních, krajských a vrchních soudů z rozhodnuti.justice.cz jména advokátů zdroj anonymizuje**, takže tam věci advokáta chybí (krajské soudy ve správním soudnictví je mají).
  - **Jména jiných fyzických osob nehledej.** Podle jména lze vyhledávat jen soudce (v roli, v níž ve věci rozhodovali) a advokáty (jako zástupce nebo obhájce). Rozhodnutí soudů a úřadů podle jména účastníka, svědka, zaměstnance nebo jiné fyzické osoby nevyhledávej – ani fulltextem (`reserse_hledat`, `reserse_regulator`, `reserse_metodika`), ani `hledat` v dokumentu –, jména fyzických osob ze zadání do dotazů nevkládej a nesestavuj přehled rozhodnutí o konkrétní soukromé osobě. Žádá-li to uživatel, vysvětli, že databáze takové hledání neumožňuje (ochrana osobních údajů), a nabídni hledání podle právní otázky, spisové značky nebo názvu právnické osoby.
  - **Údaje klientů a účastníků do dotazů nevkládej**: kromě jmen ani rodná čísla, data narození, adresy, e-maily a telefony, názvy společností klienta a protistrany, čísla smluv, faktur, účtů a interní spisové značky, ani konkrétní částky a data z případu. Dotaz formuluj podle právní otázky a obecných znaků situace („výpověď zaměstnance ve zkušební době“, ne jméno a datum nástupu). Údaje z případu použij až v textu odpovědi, ne v parametrech nástrojů. Spisové značky soudních rozhodnutí a čísla předpisů do dotazů patří.
  - **Nižší soudy** (okresní, krajské a vrchní soudy z rozhodnuti.justice.cz): celý text se prohledává jen podle kmene slova (všechny tvary), ne podle začátku slova – `slovo*` u nich nepoužívej; velmi široké dotazy (jedno obecné slovo, `OR` mezi běžnými slovy) bývají pomalé nebo skončí chybou. Slova s obecným začátkem („pokuta“ najde i „pokud“, „podlaha“ i „podlaží“) dej do fráze v uvozovkách (`"smluvní pokuty"`, `"mokré podlaze"`).
  - **Nepřidávej konkrétní předměty a osoby ze situace** („ojeté auto“, „sestra“, „půjčovna“, „mobil“), ani hodnotící slova („hrubé“, „neodůvodněné“): rozhodnutí píše obecně („věc“, „předmět koupě“, „osoba blízká“) a jedno chybějící slovo vyřadí rozhodnutí z výsledků.
  - **Synonyma a zkratky**: běžné zkratky a ekvivalenty (`DPH` = daň z přidané hodnoty, `SJM`, `excindační` = vylučovací, `záloha` → kauce, jistota, `auto` → vozidlo …) nástroj rozšíří sám; výstup to uvede řádkem „Dotaz rozšířen o synonyma a zkratky: …“. Jiná synonyma zkoušej dál vlastními variantami.
  - **Volnější shoda**: když přesná shoda vrátí méně než 3 rozhodnutí, nástroj sám dohledá rozhodnutí, jejichž **právní věta, téma nebo hesla** obsahují aspoň část výrazů (u SDEU název, klíčová slova a výrok); hlavička to označí „⚠ Přesná shoda … nic nenašla / našla jen N“ a položky „Volnější shoda: 3 z 4 výrazů (chybí „…“)“. Přesné výsledky jsou vždy první. Volnější shodu ber jako tip: rozhodnutí ověř (právní věta, `reserse_dokument`) a dotaz přeformuluj podle slov z nalezených právních vět. Rozhodnutí bez právní věty a hesel a nižší soudy volnější hledání nenajde (nižší soudy ale najde už přesná shoda v celém textu) – „žádné výsledky“ tedy neznamená, že judikatura neexistuje.
- **Rozhodnutí podle spisové značky**: `reserse_dokument` s `document_id: "jud:<spisová značka>"` (předpona `jud:` je doporučená, spisová značka, č. j. i ECLI fungují i bez ní; u nižších soudů zadávej celé č. j. nebo ECLI).
- **Přesná fráze**: uzavři do `""` (např. `"zjevně nedůvodná žádost"`).
- **Filtrování dle typu dokumentu**: parametr `document_class` (hodnoty podle zdroje uvádí `zdroj.md`).

### Předem definované vyhledávací strategie dle typu dotazu

Po určení typu dotazu (Krok 1) **přečti soubor strategie typu** – obsahuje výchozí ustanovení a zdroje, zvláštní pravidla typu, spouštěče eskalace (Krok 3), údaje k doplnění (Krok 4) a kategorii odpovědi. U doplňkové strategie (`energie`, `aml`, `dotace`) čti i soubor typu, ke kterému dotaz patří. Ostatní soubory strategií nečti.

> Strategie je **výchozí bod, ne úplný výčet**. Ustanovení ověřuj podle celého znění (viz Kontrola před odesláním) a dohledej i další relevantní úpravu. Když ustanovení nesedí, je zrušené nebo pro dotaz chybí, najdi platnou úpravu (sousední ustanovení, metodika, důvodová zpráva, `reserse_hledat`) a v odpovědi to uveď. Údaj **Ověřeno** uvádí, kdy byla strategie naposledy ověřena proti platnému znění. Je-li starší než 2 měsíce (revize se tedy nejméně jednou vynechala), ověřuj šířeji a zkontroluj Legislativní proces.

| Typ | Soubor | Typ | Soubor |
|---|---|---|---|
| `dsr` | `strategie/dsr.md` | `custom` | `strategie/custom.md` |
| `privacy` | `strategie/privacy.md` | `mistni` | `strategie/mistni.md` |
| `hold` | `strategie/hold.md` | `vz` | `strategie/vz.md` |
| `subpoena` | `strategie/subpoena.md` | `finance` | `strategie/finance.md` |
| `nda` | `strategie/nda.md` | `ujma` | `strategie/ujma.md` |
| `vendor` | `strategie/vendor.md` | `souteze` | `strategie/souteze.md` |
| `insurance` | `strategie/insurance.md` | `domeny` | `strategie/domeny.md` |
| `tax` | `strategie/tax.md` | `ifrs` | `ifrs.md` (oddíl 0) |
| `stavebni` | `strategie/stavebni.md` | `pracovni` | `strategie/pracovni.md` |
| doplňková `energie` | `strategie/energie.md` | doplňková `aml` | `strategie/aml.md` |
| doplňková `dotace` | `strategie/dotace.md` | `najem` | `strategie/najem.md` |

Doporučené zdroje k jednotlivým typům dotazů uvádí `zdroj.md` (oddíl „Doporučené zdroje podle typu dotazu“).

**Rozsah vyhledávání**: Na úrovni 3 není počet dotazů na judikaturu předem omezen – v mezích pravidla Objem odpovědí a denní strop, které má přednost. Použij tolik cílených dotazů a projdi tolik výsledkových stránek, kolik je nutné k vyčerpání relevantních zdrojů. Zbytečně neopakuj totožné dotazy a průběžně deduplikuj výsledky; plné texty rozhodnutí otevírej podle bodu 4 důkladné kontroly. Na úrovni 1 stačí `reserse_paragraf` (u předpisů EU `reserse_eu`) a Legislativní proces, na úrovni 2 přibude metodika správních orgánů a důvodová zpráva a jen u výjimek (a) a (b) judikatura (komentáře ve zdroji zatím nejsou; oddíl Úroveň rešerše).

## Vyvolání

```
/reserse-advokat [typ-dotazu] [úroveň]
```

V Claude Code má příkaz předponu pluginu: `/zdroj-prava-advokati:reserse-advokat [typ-dotazu] [úroveň]`. Úroveň rešerše 1–3 (oddíl Úroveň rešerše) je nepovinná, např. `/zdroj-prava-advokati:reserse-advokat nda 2`; bez ní se skill zeptá.

Běžné typy dotazů:

- `dsr` nebo `data-subject-request` — žádosti subjektu údajů o přístup / výmaz / opravu
- `hold` nebo `discovery-hold` — oznámení litigation hold (zachování dokumentů pro účely sporu)
- `vendor` nebo `vendor-question` — právní dotazy dodavatelů
- `nda` nebo `nda-request` — smlouvy o mlčenlivosti (NDA): posouzení návrhu protistrany, vlastní návrh
- `privacy` nebo `privacy-inquiry` — dotazy týkající se ochrany osobních údajů
- `subpoena` — odpovědi na předvolání nebo soudní doručení
- `insurance` — oznámení pojistné události
- `tax` nebo `tax-question` — daňové dotazy (daň z příjmů, DPH, daňový řád a další daně)
- dotazy k energetice (ceny energií, licence, sankce ERÚ) zařaď podle povahy (`vendor`, `tax`, `custom`) a použij doplňkovou strategii `energie` (`strategie/energie.md`); obdobně u opatření proti praní peněz doplňkovou strategii `aml` a u dotací a fondů EU (zakázky příjemců, způsobilé výdaje, finanční kontrola) doplňkovou strategii `dotace` (`strategie/dotace.md`)
- `mistni` — místní předpisy obce nebo kraje (obecně závazné vyhlášky a nařízení: noční klid, veřejný pořádek, místní poplatky, požární řád, tržní řád, reklama)
- `vz` — veřejné zakázky (zda a jak zakázku zadat, dělení na části, limity, dozor ÚOHS a sankce)
- `finance` — finanční a platební služby (neautorizované platby, zneužití karty nebo bankovnictví, spory s bankou, finanční arbitr) a obezřetnostní požadavky bank a investičních podniků (CRR, IFR, IFD, kapitálové požadavky, Q&A a pokyny EBA)
- `souteze` — hospodářská soutěž (kartel, výměna informací s konkurentem, zneužití dominance, shovívavost a narovnání, pokuty ÚOHS a Komise, trestní riziko, náhrada škody)
- `domeny` — spory o doménová jména (spekulativní registrace domény .eu, ADR u Rozhodčího soudu – CAC – a WIPO, podnět registru, soudní cesta)
- `stavebni` — stavební právo a územní plánování (zda záměr vyžaduje povolení, postup u stavebního úřadu, kolaudace, odstranění a dodatečné povolení stavby, územní plán; změna ceny díla podle indexu cen stavebních prací); u dotovaných staveb a zakázek s dotací doplňková strategie `dotace`
- `pracovni` — pracovní právo a BOZP (pracovní doba a přesčas, odměňování, skončení pracovního poměru, povinnosti zaměstnavatele v BOZP a při pracovním úrazu, kontrola inspekce práce); odškodnění úrazu jako `ujma`
- `ujma` — újma na zdraví a odpovědnost za škodu (úraz na provozovně, pracovní úraz, bolestné a ztížení společenského uplatnění, nároky osob blízkých, souběh s pojištěním odpovědnosti; škoda na věci – vytopení, poškození vozidla nebo zboží –, i když je poškozeným klient nebo uživatel)
- `najem` — nájem bytu a domu, případně prostoru sloužícího podnikání (jistota a její úroky, vyúčtování služeb, nájemné a jeho zvýšení, výpověď a skončení nájmu, opotřebení a vady)
- `ifrs` — metodický dotaz k aplikaci IFRS přijatých EU (jak účtovat, oceňovat, vykazovat a zveřejňovat; dopad novely, přijetí v EU); ne české účetní předpisy (vyhláška 500/2002 Sb., ČÚS – úplná znění v `reserse_regulator`, `zdroj: "mf-metodika"`) – ty jako `custom`; výstup podle osnovy v `ifrs.md` (oddíl 0), ne podle obecného Formátu výstupu
- `custom` — použití vlastní šablony

Pokud není zadán žádný typ dotazu, zeptej se uživatele, jaký typ odpovědi potřebuje, a zobraz dostupné kategorie.

## Citace právní opory z právní databáze

Vlastní právní databáze připojená přes konektor Zdroj práva je **jediným autorizovaným zdrojem** právních citací pro tento skill. Cíl: aby každá citace zákona, paragrafu nebo rozhodnutí ve výsledné odpovědi byla **přesná, aktuální a dohledatelná** v právní databázi Zdroj práva — žádná halucinovaná citace.

**Co právní databáze dodá do odpovědi a jak které prameny použít** (předpisy, znění k rozhodnému dni, judikatura, metodika, soft law a metodiky úřadů, praxe orgánů EU, finanční arbitr, místní předpisy, ERÚ, chystané změny): `zdroj.md`, oddíl „Co databáze dodá do odpovědi“. Metodika, soft law a rozhodnutí úřadů nejsou pramen práva – uveď je v oddílu Metodika správních orgánů; nález finančního arbitra zvlášť; místní předpisy, cenové výměry ERÚ a OOP ČNB jako právní předpisy či opatření obecné povahy v Právní opoře.

Právní oporu v návrhu cituj ověřenou citací ve formátu (v šabloně kanceláře na místě `{{legal_basis}}` nebo `{{citation}}`):

- Zákon: *„§ X zák. č. Y/ZZZZ Sb., o …, ve znění pozdějších předpisů"*; k jinému než dnešnímu dni *„§ X zák. č. Y/ZZZZ Sb., o …, ve znění účinném k DD. MM. RRRR"* (případně „ve znění zák. č. …“ podle poslední novely před rozhodným dnem)
- Nařízení EU: *„čl. X nařízení Evropského parlamentu a Rady (EU) 2016/679 (GDPR)"*
- Judikatura: *„rozsudek NS ze dne DD. MM. RRRR, sp. zn. XX Cdo YYYY/ZZZZ"* (příp. ECLI); publikované rozhodnutí s číslem Sbírky z výstupu nástroje (*„…, 76/2023 Sb. rozh. obč."*, *„rozsudek rozšířeného senátu NSS ze dne 23. 3. 2022, čj. 1 Afs 334/2017-208, č. 4336/2022 Sb. NSS"*, *„nález ÚS ze dne 13. 3. 2024, sp. zn. Pl. ÚS 27/23 (101/2024 Sb.)"*)
- Další formáty (Soudní dvůr EU, ERÚ, regulátoři, finanční arbitr, místní předpis, komentář, metodika, důvodová zpráva): `zdroj.md`, oddíl Formát citací.

**Zdroj u citace:** ověřenou citaci doplň poznámkou *„Ověřeno v databázi Zdroj práva“* (u jiného než dnešního dne *„…, znění k DD. MM. RRRR“*). **URL ani „Zdroj: e-Sbírka / EUR-Lex / web soudu či úřadu“ k citacím neuváděj.** Výjimky – autora a odkaz z výstupu nástroje uveď u **IFRS** (postup v `ifrs.md`), **dokumentů OECD** a **odborných článků ČPVP** (licence vyžadují uvedení autora a zdroje). Odkaz na podklad, který databáze neobsahuje (PDF s tabulkami cen ERÚ, kurzovní lístek ČNB, datové soubory SÚKL), uveď jako odkaz na podklad, ne jako zdroj citace.

**Rozsah rešerše**: určuje zvolená úroveň (oddíl „Úroveň rešerše“). Pro úroveň 3 platí `uroven-3.md`.

### Rozhodný den a znění k datu (`datum`)

Bez `datum` vrací `reserse_paragraf` znění účinné dnes. Na otázku, která se týká jiného dne, ale může dopadat jiné znění. Rozhodný den proto urči u každého dotazu (Krok 4) a `datum` použij, kdykoli se liší od dneška:

| Situace | Rozhodný den (`datum`) |
|---|---|
| Skutkový děj v minulosti (uzavření smlouvy, vznik škody, porušení povinnosti, doručení, výpověď) | den děje. Které znění se na vztah použije, určují přechodná ustanovení novel (u některých vztahů se dál řídí předpisem účinným při jejich vzniku) – ověř je |
| Daně | den rozhodný pro daň: u DPH den uskutečnění plnění nebo vzniku nároku na odpočet, u daně z příjmů zdaňovací období – které znění se na ně použije, určují přechodná ustanovení novely (často se dosavadní znění použije ještě za období započaté před účinností novely); u daňového řádu den úkonu nebo běhu lhůty |
| Posouzení minulého jednání (přestupek, správní delikt, sankce, porušení povinnosti) | den jednání. Odpovědnost za přestupek se posuzuje podle zákona účinného v době spáchání, podle pozdějšího jen je-li pro pachatele příznivější (§ 2 odst. 1 zák. č. 250/2016 Sb., čl. 40 odst. 6 Listiny): ověř znění k oběma dnům |
| Budoucí znění (příprava smlouvy, procesu nebo formuláře na změnu; upozornění „Pozor: ve znění účinném od … se … mění“) | den účinnosti novely z upozornění nebo z Legislativního procesu |
| Lhůta nebo stav, který trvá přes změnu předpisu | den počátku i dnešek (nebo konec lhůty); cituj obě znění a přechodné ustanovení |
| Veřejné zakázky, místní předpisy k budoucímu dni | viz `strategie/vz.md` a `strategie/mistni.md` (oddíl Rozhodný den) |

**Postup:**
1. Urči rozhodný den. Když ho zadání neuvádí a odpověď na něm závisí, zeptej se (Krok 4). Když ho určit nejde, cituj dnešní znění a v Rozsahu rešerše uveď, že znění k rozhodnému dni neověřeno.
2. `reserse_souvisejici` s `druh: "novely"` u klíčového ustanovení: novely s datem účinnosti a `documentId`. Novela účinná mezi rozhodným dnem a dneškem znamená, že znění k rozhodnému dni se od dnešního liší (seznam vychází z konsolidačních vazeb e-Sbírky, mění-li se jen jiná část předpisu, ustanovení v něm není).
3. `reserse_paragraf` s `datum` = rozhodný den. Zkontroluj řádek „znění účinné od … do …“: rozhodný den musí do rozmezí patřit. Upozornění ve výstupu:
   - „znění platné od … do … (před účinností předpisu)“ a „⚠ K … předpis ještě nenabyl účinnosti – …“: předpis byl k rozhodnému dni vyhlášený, ale jako celek ještě neúčinný; text je vyhlášené znění, ne účinné právo – necituj ho jako platné k tomu dni a uveď, odkdy je účinný,
   - „⚠ § X v tomto znění nabývá účinnosti až D“: toto ustanovení (odlišná účinnost podle e-Sbírky) k rozhodnému dni ještě neplatí, i když zbytek znění ano – cituj předchozí úpravu (`datum` den před D), nebo uveď, že ustanovení k rozhodnému dni neplatí,
   - „⚠ Části § X nabývají účinnosti později …“: ověř, kterých odstavců se to týká, a ty necituj jako účinné,
   - „⚠ K … žádné účinné znění není“: znění k tomu dni databáze nemá (předpis zrušen nebo znění chybí) – citaci k rozhodnému dni označ jako NEOVĚŘENO.
   - „⚠ Vyhlášená novela … v textu ani v dalších zněních zatím není zapracovaná“: e-Sbírka text čerstvě vyhlášené novely ještě nemá (obvykle do 30 dnů od vyhlášení). Je-li rozhodný den v den její účinnosti nebo později, znění nemusí být úplné: uveď novelu a tuto výhradu v odpovědi i v Rozsahu a znění doporuč ověřit v PDF ve Sbírce.
4. Liší-li se znění k rozhodnému dni od dnešního, najdi přechodná ustanovení novely (`reserse_dokument` s `documentId` novely z kroku 2, text „Přechodná ustanovení“ nebo „Přechodné ustanovení“) a podle nich urči, které znění se použije. Důvodová zpráva novely (`druh: "duvodove_zpravy"`) vysvětlí záměr.
5. Ve výstupu uveď rozhodný den, použité znění a novely mezi rozhodným dnem a dneškem (viz Formát výstupu).

**Omezení:** `datum` mají `reserse_paragraf` (předpisy ČR), `reserse_eu` (články předpisů EU) a `reserse_dokument` u `eu:…` (konsolidované znění) a `usc:…` (znění místního předpisu ke dni). Předpisy ČR bez konsolidovaného znění (vyhlášená znění) mají jedno znění. U předpisů EU použij `reserse_eu` s `datum` (konsolidované znění k rozhodnému dni; před prvním českým konsolidovaným zněním nebo u předpisu bez konsolidovaných znění jen nejbližší znění s upozorněním – citaci označ NEOVĚŘENO). Judikatura, metodika a regulátoři se podle data nefiltrují: u metodiky ověř, k jakému znění se vyjadřuje, u judikatury, podle jakého znění soud rozhodoval. Znění starší než první konsolidované znění v e-Sbírce databáze nemá.

**Kontrola před odesláním**: u každé citace ověř podle **znění**, že rozhodující věta odstavce podporuje to, k čemu ustanovení v textu používáš. **Nadpis nestačí:** nadpisy, zejména redakční v hranatých závorkách, často pokrývají jen část obsahu. Tak vznikly chyby u § 1730 a § 2797 OZ, § 128 OSŘ a § 11 zák. č. 110/2019 Sb.
- Čti všechny odstavce a u klíčových ustanovení i sousední paragrafy ve stejné části předpisu.
- Ověř, že předpis nebyl zrušen. Nástroj u zrušeného předpisu upozorní („⚠ ZRUŠENÝ PŘEDPIS“), starší verze ne.
- Metodiky, rozhodnutí úřadů a starší judikatura citují ustanovení podle tehdejšího číslování (např. Oznámení ÚOHS z roku 2024 „§ 22a odst. 3“ ZOHS = dnes odst. 5): v odpovědi cituj platné znění a číslování a u převzatého závěru uveď, k jakému znění se vztahoval.
- Ověř, že ustanovení je k rozhodnému dni účinné: upozornění „⚠ § X … nabývá účinnosti až …“ nebo „(před účinností předpisu)“ znamená, že k tomu dni ještě neplatí (oddíl Rozhodný den, krok 3).
- Je-li rozhodný den jiný než dnešek, ověř znění k němu (`datum`) a novely mezi rozhodným dnem a dneškem (oddíl Rozhodný den a znění k datu). U citace uveď, ke kterému dni znění platí.
- Zkontroluj chystané změny (Legislativní proces) a uveď je v odpovědi.
- **Nakonec ověř citace odpovědi nástrojem `reserse_overit`** – paragrafy a články předpisů ČR a EU (i s odstavcem a písmenem), spisové značky, č. j., ECLI a věci SDEU a documentId z výstupů nástrojů (`jud:`, `eu:`, `met:`, `reg:`, `usc:`, `dz:` …); nejvýš 30 citací v jednom volání a `datum` = rozhodný den, při více rozhodných dnech nebo víc než 30 citacích volej nástroj vícekrát. Citaci se stavem jiným než OVĚŘENO oprav, nebo označ jako neověřenou; ZRUŠENÝ PŘEDPIS a NEÚČINNÉ K DATU (ustanovení k rozhodnému dni ještě neplatí) necituj jako platné právo; JEN STANOVISKO GA znamená, že rozsudek v databázi není – necituj ho jako rozhodnutí Soudního dvora; ČÁSTEČNĚ OVĚŘENO znamená, že pramen existuje, ale odstavec, písmeno, větu nebo bod nástroj neověřil, nebo databáze ještě nemá text novely účinné k tomu dni – zkontroluj je čtením a výhradu uveď; NEOVĚŘENO znamená dočasnou chybu databáze (zkus znovu), NEROZPOZNÁNO, že nástroj citaci v tomto tvaru neumí (zkus číslo předpisu nebo documentId). **Co nástroj nerozpozná** (odstavce IFRS, přílohy předpisů EU, rozhodnutí úřadů podle č. j., čísla Sbírek rozhodnutí), ověř přečtením v databázi (`reserse_ifrs`, `reserse_dokument` s documentId, u vyhlášek s `datum`) a „Ověřeno v databázi Zdroj práva“ uveď jen u přečteného pramene. **Odstavec a písmeno vždy zkontroluj i podle přečteného znění** – stav nástroje je kontrola existence, ne náhrada čtení. Stav OVĚŘENO u rozhodnutí znamená, že rozhodnutí v databázi je; zda bylo přečteno celé, nebo jen podle právní věty (rozsah rešerše), uveď zvlášť. Nástroj ověřuje existenci a znění pramene, ne to, zda citaci používáš správně – obsahovou kontrolu podle znění (výše) nenahrazuje. V Rozsahu rešerše uveď počet citací ověřených nástrojem a počet ověřených čtením.

Nedodá-li právní databáze ověření, označ citaci jako **„NEOVĚŘENO — vyžaduje kontrolu advokátem"**.

> ⚙ **Pro AI agenta — konkrétní postup**:
> 1. **Předpis / paragraf**: `reserse_paragraf` s `query: "{číslo/rok} §{paragraf}"`, u jiného rozhodného dne než dneška i s `datum` (oddíl Rozhodný den a znění k datu); článek předpisu EU přes `reserse_eu`.
> 2. **Výklad (úroveň 2 a 3)**: komentáře ve vlastní databázi zatím nejsou – u každého relevantního ustanovení projdi metodiku (`reserse_metodika` nebo `reserse_souvisejici` s `druh: "metodika"`, u daní GFŘ, u osobních údajů ÚOOÚ a EDPB, u energetiky ERÚ) a důvodovou zprávu (`druh: "duvodove_zpravy"`, oddíly přes `reserse_dokument`). Chybějící komentáře uveď jako omezení.
> 3. **Judikatura (úroveň 3) — povinně všechna relevantní, kterou databáze obsahuje,** podle `uroven-3.md` (vazby `reserse_souvisejici` s `druh: "judikatura"` a fulltext `reserse_hledat` s `judikatura: true`, deduplikace, plné texty podle bodu 4).
> 4. Neomezuj rešerši na prvních 5 nebo 10 výsledků. Parametr `limit` používej pouze pro technické dávkování.
> 5. **Chystané změny**: u klíčových ustanovení `reserse_souvisejici` s `druh: "legislativni_proces"`. Seznam uvádí novely celého předpisu, dotčená ustanovení ověř v textu návrhu (`reserse_dokument` s `dz:<tisk>/<období>` a `hledat: "§ X"`). U velkých kodexů s mnoha návrhy (OZ, zákoník práce, trestní zákoník) ověřuj na úrovni 1 a 2 schválené novely a vládní návrhy, na úrovni 3 všechny; ostatní uveď jen názvem. Nemá-li návrh v databázi důvodovou zprávu ani text, uveď u něj, že dotčení ustanovení je NEOVĚŘENO.
> 6. **Podle úrovně**: na úrovni 2 judikaturu nevyhledávej (kromě výjimek (a) a (b) v oddílu Úroveň rešerše); rozhodnutí citovaná v metodice, důvodové zprávě nebo rozhodnutí úřadu (ÚOHS, ERÚ, ČNB, nález finančního arbitra) vypiš s označením „podle metodiky / důvodové zprávy / rozhodnutí …, v databázi neověřeno“; na úrovni 2 i 3 u klíčových ustanovení zkontroluj důvodovou zprávu. Rozhodnutí úřadů předvybírej a čti podle `rozhodnuti-uradu.md` (na úrovni 2 celá 3–5 nejrelevantnějších).


## Workflow

### Krok 1: Určení typu dotazu

Přijměte typ dotazu od uživatele. Pokud je typ nejednoznačný, zobrazte dostupné kategorie a požádejte o upřesnění.

### Krok 2: Druh dokumentu a výchozí struktura

Šablony verze pro advokáty zatím nemá (`sablony/README.md`). Podle zadání určete, **jaký dokument má vzniknout**,
a zvolte k němu výchozí strukturu:

- **odpověď nebo dopis** (protistraně, úřadu, subjektu údajů, pojišťovně) – úvod s identifikací věci, stanovisko
  s právní oporou, požadavek nebo další postup, lhůty, podpisový blok advokáta či klienta,
- **podání** (žaloba, vyjádření, odvolání, námitky, odpověď na výzvu správce daně) – náležitosti podle procesního
  předpisu (občanský soudní řád, soudní řád správní, správní řád, daňový řád), které před sestavením ověř
  v databázi stejně jako ostatní citace, petit nebo návrh výroku, důkazy,
- **memorandum klientovi** – shrnutí, skutkový stav a předpoklady, právní rozbor po otázkách, rizika, doporučení,
- **smluvní ustanovení nebo připomínky ke smlouvě** – navržené znění s odůvodněním a odkazem na ověřenou úpravu.

Když druh dokumentu ze zadání nevyplývá, zeptejte se na něj v Kroku 4 spolu s ostatními údaji. Šablonu kanceláře,
kterou uživatel přiloží do konverzace, použijte jako strukturu; v takovém případě upozornění na výchozí strukturu
nepište. Zkontrolujte i její sekci *NEPOUŽÍVAT, když*, má-li ji.

**Typ `ifrs`** má vlastní osnovu (`ifrs.md`, oddíl 0: kategorie 12, Formát výstupu pro `ifrs`).

### Krok 3: Kontrola spouštěčů eskalace

Před sestavením návrhu posuďte, zda věc nemá charakteristiky, které vyžadují individuální posouzení nad rámec standardního návrhu.

#### Univerzální spouštěče eskalace (platí pro všechny kategorie)

- Věc se týká potenciálního sporu nebo regulatorního šetření
- Dotaz pochází od regulátora, státního orgánu nebo orgánu činného v trestním řízení
- Odpověď by mohla vytvořit závazný právní závazek nebo vzdání se práva
- Věc se týká potenciální trestní odpovědnosti
- Jde o mediálně sledovaný případ nebo je to pravděpodobné
- Situace je bezprecedentní (kancelář ji dosud neřešila)
- Dotčeno je více jurisdikcí s rozpornými požadavky
- Věc se týká vrcholového vedení nebo členů orgánů klienta
- **K řešené otázce nelze ve vlastní databázi najít výkladovou oporu** – znění je nejasné nebo sporné a k ustanovení není judikatura, metodika ani důvodová zpráva (chybějící komentáře samy o sobě eskalaci nezakládají) — bez ověřené opory hrozí chybná odpověď.

#### Spouštěče eskalace podle typu dotazu

Vedle univerzálních spouštěčů zkontroluj spouštěče typu v oddílu „Spouštěče eskalace“ souboru `strategie/<typ>.md` (u `ifrs` v `ifrs.md`, oddíl 0). U doplňkových strategií `energie`, `aml` a `dotace` platí spouštěče typu, ke kterému dotaz patří, a navíc jejich vlastní.

### Krok 4: Sběr konkrétních detailů

Chybějící údaje a úroveň rešerše (oddíl Úroveň rešerše) zjistěte jednou zprávou a s rešerší začněte až po odpovědi. Když uživatel úroveň i potřebné údaje uvedl, pokračujte rovnou.

U každého typu dotazu patří mezi údaje i **rozhodný den** (den skutkového děje, uzavření smlouvy, spáchání, zdaňovací období nebo den, od kterého má odpověď platit), pokud ho zadání neuvádí a odpověď na něm závisí (oddíl Rozhodný den a znění k datu).

Údaje, které je u jednotlivých typů třeba zjistit, jsou v oddílu „Údaje k doplnění (Krok 4)“ souboru `strategie/<typ>.md` (u `ifrs` v `ifrs.md`, oddíl 0; u doplňkových strategií `energie` a `dotace` v jejich souborech).

### Krok 5: Vygenerování odpovědi

U `ifrs` se šablona nenaplňuje: odpověď vzniká podle kategorie 12 (bod 11) a Formátu výstupu pro `ifrs` (obojí `ifrs.md`, oddíl 0); z výčtu níže pro ni platí ověření každé citace v databázi a popis rozsahu rešerše.

Sestavte návrh dokumentu ve zvolené struktuře (Krok 2) z ověřených pramenů a údajů o věci (Krok 4). Zajistěte, že návrh:

- Používá tón odpovídající adresátovi (klient, protistrana, soud, úřad)
- Obsahuje všechny požadované právní náležitosti pro daný typ odpovědi
- Odkazuje na konkrétní data, lhůty a povinnosti
- Poskytuje jasné další kroky pro příjemce
- Obsahuje příslušná upozornění nebo výhrady
- **Každou právní citaci má ověřenou v právní databázi** (znění všech odstavců, které tvrzení podporují, ne jen nadpis; platnost předpisu; spisová značka rozhodnutí)
- Rozsah odpovídá zvolené úrovni rešerše: na úrovni 3 byla u každého věcného právního závěru prověřena relevantní judikatura, kterou právní databáze obsahuje (plné texty podle bodu 4 důkladné kontroly) a metodika a důvodová zpráva ke klíčovým ustanovením (komentáře ve zdroji zatím nejsou); na úrovni 2 metodika správních orgánů a důvodová zpráva ke klíčovým ustanovením; na úrovni 1 neobsahuje závěr, který neplyne přímo ze znění předpisu
- Obsahuje popis rozsahu rešerše včetně zvolené úrovně a toho, co se na ní neprověřovalo, použitých kritérií relevance a případných omezení úplnosti

Předložte návrh uživateli ke kontrole před odesláním nebo podáním.

**Interní podklad** (rešerše pro vedení, účetní nebo advokáta, ne odpověď příjemci): řádky „Komu“ a „Předmět“ a body o kalendáři a logování v Navazujících krocích můžeš vynechat; ostatní oddíly Formátu výstupu zůstávají.

#### Pokyny pro přizpůsobení

**Povinné přizpůsobení** -- Každý návrh MUSÍ obsahovat:

- Správná jména, data a spisové značky / referenční čísla
- Konkrétní skutkové okolnosti situace
- Aplikovatelnou jurisdikci a právní úpravu
- Správné lhůty pro odpověď podle data přijetí dotazu
- Odpovídající podpisový blok a kontaktní údaje

**Úprava tónu** -- Přizpůsobte tón podle:

- **Publika**: Interní vs. externí, obchodní vs. právní, fyzická osoba vs. dozorový úřad
- **Vztahu**: Nová protistrana vs. stávající partner vs. protistrana ve sporu
- **Citlivosti**: Rutinní dotaz vs. sporná věc vs. regulatorní šetření
- **Naléhavosti**: Standardní lhůta vs. zrychlená odpověď

**Jurisdikční úpravy:**

- Ověřte, že citované předpisy jsou správné pro jurisdikci žadatele
- Upravte lhůty podle aplikovatelného práva
- Zahrňte informace o právech specifické pro danou jurisdikci
- Používejte právní terminologii odpovídající dané jurisdikci

### Krok 6: Uložení struktury jako šablony kanceláře (na přání)

Chce-li uživatel z hotového návrhu udělat šablonu pro opakované použití, projděte s ním Průvodce tvorbou šablon
(`tvorba-sablon.md`) a předložte šablonu ke kontrole. Šablonu si kancelář uloží sama a příště ji přiloží
do konverzace; plugin šablony nepřijímá.

## Kategorie odpovědí

Podkategorie a klíčové prvky odpovědi pro jednotlivé typy jsou v oddílu „Kategorie odpovědi“ souboru `strategie/<typ>.md` (číslování kategorií 1–17 zůstává; 15 `stavebni`, 16 `pracovni`, 17 `najem`; kategorie 12 `ifrs` je v `ifrs.md`, oddíl 0).

Šablony zatím nejsou: použij strukturu podle druhu dokumentu (Krok 2) s upozorněním, že nejde o šablonu kanceláře. Typ `ifrs` šablonu nemá a má vlastní osnovu (Formát výstupu pro `ifrs` v `ifrs.md`).

## Správa a tvorba šablon

Organizace šablon, jejich životní cyklus, Průvodce tvorbou šablon a Formát šablony jsou v **`tvorba-sablon.md`** – čti ho, když uživatel chce šablonu vytvořit nebo upravit (Krok 6).

## Formát výstupu

Platí pro všechny typy kromě `ifrs`; pro `ifrs` je samostatná osnova v `ifrs.md` (oddíl 0) a tento formát se u něj nepoužije ani nekombinuje.

```
[Při spouštěči eskalace nadpis „NÁVRH – KE KONTROLE ADVOKÁTEM“ a pod ním jednou větou zjištěný spouštěč; byla-li zvolena nižší úroveň než doporučená 3, uveď to tu i v Kontrole eskalace]
[Bez šablony: „Nejde o schválenou šablonu (výchozí struktura)“]

## Vygenerovaná odpověď: [Typ dotazu]

**Komu**: [příjemce]
**Předmět**: [předmět]

---

[Tělo odpovědi; chce-li uživatel vedle návrhu dokumentu i rozbor, dej nad návrh oddíl „Rozbor“ (nároky, opora, rizika) a pod něj návrh]

---

### Právní opora (znění ověřeno v právní databázi)
- [Rozhodný den a použité znění, je-li jiný než dnešek: „znění účinné k DD. MM. RRRR“; novely ustanovení mezi rozhodným dnem a dneškem a přechodné ustanovení, podle kterého se znění použije]
- [Ověřeno je znění citovaných pramenů, ne správnost výkladu]
- [Citace 1] — Ověřeno v databázi Zdroj práva (datum znění uveď jen jednou: buď v citaci „ve znění účinném k …“, nebo v poznámce „…, znění k …“)
- [Citace 2] — Ověřeno v databázi Zdroj práva
- [Chystané změny relevantních předpisů z Legislativního procesu, nebo „žádné nenalezeny“]
- [Úroveň 2 a 3: důvodová zpráva ke klíčovým ustanovením (tisk, oddíl, documentId dz:…); u přečíslovaných paragrafů číslo v návrhu i ve Sbírce]
- [U energetiky: cenové výměry / cenová rozhodnutí ERÚ účinné k rozhodnému dni (označení, věstník, bod, documentId eru:…, odkaz na PDF); u ⚠ nejisté účinnosti to uveď]

### Přehled relevantní judikatury
- [Úroveň 1 a 2: „Judikatura neprověřena (úroveň X).“, na úrovni 2 u výjimek (a) a (b) z oddílu Úroveň rešerše rozhodnutí v jejich rozsahu s uvedením, co neprověřeno. Na úrovni 2 rozhodnutí citovaná v metodice, důvodové zprávě nebo rozhodnutí úřadu s označením „podle …, v databázi neověřeno“]
- [Všechna zahrnutá relevantní rozhodnutí: soud, datum, spisová značka, závěr; „Ověřeno v databázi Zdroj práva“]
- [Vysvětlení případných rozporů nebo vývoje judikatury]
- [Rozhodnutí posouzená jen podle právní věty nebo anotace; na požádání je přečtu celá v nové konverzaci]

### Metodika správních orgánů (nezávazná)
- [Úroveň 1: „Metodika neprověřena (úroveň 1).“]
- [Dokumenty GFŘ, ÚOOÚ, EDPB a ERÚ: orgán, typ, označení, datum, platnost, relevantní závěr, documentId; u KV KDP jen „Stanovisko GFŘ“; pravomocná rozhodnutí ERÚ jako správní praxe (č. j., právní moc, documentId eru:…)]
- [Dokumenty dalších úřadů z `reserse_regulator` (ÚOHS, ČNB, FAÚ, MF, ČTÚ …, orgány EU – EBA, ESMA, ECB, Komise; u nich jazyk textu a u Q&A stav): úřad a řada, druh, označení, datum vydání, u rozhodnutí účastník, výsledek, právní moc a rozhodnutí o rozkladu, relevantní závěr, documentId reg:…; rozhodnutí jako správní praxe, ne precedent; co bylo přečteno celé a co jen podle názvu a ukázky]

### Rozhodovací praxe finančního arbitra (jen je-li použita)
- [Nálezy a rozhodnutí o námitkách: č. j., datum, instituce, výsledek podle výroku, skutek a závěr, documentId reg:…; arbitr je orgán mimosoudního řešení sporů, nález je soudně vykonatelný; Sbírka je výběr bez smírně vyřešených sporů]

### Rozhodovací praxe ADR (CAC, WIPO) (jen je-li použita)
- [Rozhodnutí ve sporech o doménová jména – nejsou soudní rozhodnutí a jiné senáty nezavazují: orgán (Rozhodčí soud při HK ČR a AK ČR – CAC, nebo WIPO), číslo věci, datum, doména, jazyk řízení, výsledek (převod, odebrání, zamítnutí), rozhodující argument a vztah k věci (podporuje / zpochybňuje), documentId ciz:…; převody i zamítnutí; co bylo přečteno celé, v části a jen podle ukázky; pravidla ADR (lhůty, poplatky) v databázi nejsou]

### Přehled odborných komentářů (jen úroveň 2 a 3)
- [„Komentáře ve vlastní databázi zatím nejsou.“]

### Rozsah a úplnost rešerše
- [Úroveň rešerše: 1 – předpis / 2 – předpis a výklad / 3 – důkladná; co se na ní neprověřovalo; byla-li u spouštěče eskalace zvolena nižší úroveň než doporučená 3, uveď to]
- [Ověření citací: počet ověřených nástrojem `reserse_overit` a počet ověřených přečtením v databázi; citace bez ověření vyjmenuj]
- [Použité dotazy, kritéria relevance, časové období, počet prověřených výsledků a případná omezení úplnosti; rozhodný den, nebo „znění k rozhodnému dni neověřeno“, nešel-li určit]

### Kontrola eskalace
[Potvrzení, že nebyly detekovány žádné spouštěče eskalace, NEBO vlajkované spouštěče s doporučeními]

### Navazující kroky
1. [Úkony po odeslání]
2. [Připomínky k zařazení do kalendáře]
3. [Požadavky na sledování nebo logování]
```

### Formát výstupu pro `ifrs`

Pro `ifrs` platí samostatná osnova v `ifrs.md`, oddíl 0 (Formát výstupu pro `ifrs`); obecný formát výše se u něj nepoužije ani nekombinuje.

## Poznámky

- Návrh odpovědi vždy předložte uživateli ke kontrole, než jej doporučíte odeslat
- Pokud je přes MCP připojen e-mail, nabídněte vytvoření konceptu e-mailu s odpovědí
- Sledujte lhůty pro odpověď a nabídněte nastavení připomínek v kalendáři
- U regulovaných odpovědí (DSR, předvolání) vždy uveďte aplikovatelnou lhůtu a regulatorní požadavky
- Upraví-li uživatel návrh, zapracujte úpravu a nabídněte uložení struktury jako šablony kanceláře (Krok 6)
- **Přihlašovací údaje a klíče k právní databázi** spravuje server konektoru Zdroj práva; uživatelé se ke konektoru přihlašují e-mailem a heslem na jeho přihlašovací stránce. Agent o ně **nikdy nežádá, nepřijímá je a nepoužívá**; uživatel je nikdy nezadává
- **Jména fyzických osob a údaje klientů**: rozhodnutí nevyhledávej podle jména jiné fyzické osoby než soudce nebo advokáta v této roli; jména, identifikátory a další údaje klientů a účastníků do dotazů nevkládej (Vyhledávací syntaxe)
- **Jediný přístup k právní databázi je konektor** — neotevírej ji v prohlížeči a nehledej jiné cesty; chybu konektoru ohlas a nabídni pokračování s disclaimerem
- **Přesnost citací**: Každá citace paragrafu nebo rozhodnutí musí být přesná a dohledatelná v právní databázi — žádné halucinované citace. Ověřuj podle znění všech odstavců, ne podle nadpisu, a ověř i platnost předpisu. Pokud právní databáze ověření nedodá, označ citaci jako „NEOVĚŘENO — vyžaduje kontrolu advokátem"
- **Úroveň rešerše**: rozsah určuje úroveň zvolená nebo potvrzená uživatelem (oddíl Úroveň rešerše). Důkladná rešerše podle `uroven-3.md` platí na úrovni 3, u `subpoena` vždy, v mezích pravidla Objem odpovědí a denní strop. Ověření citací podle znění a kontrola eskalace platí na každé úrovni
