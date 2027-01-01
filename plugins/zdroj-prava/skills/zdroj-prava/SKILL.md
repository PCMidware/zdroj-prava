---
name: zdroj-prava
description: "Rešerše a citace v právní databázi Zdroj práva: AI asistent v ní vyhledá a ocituje platné znění předpisů ČR a EU (i k rozhodnému dni), judikaturu, důvodové zprávy a metodiku úřadů, ověří citace podle znění a uvede, co prohledal. Použijte u každé otázky na české nebo evropské právo, daně a praxi úřadů, i laicky položené: reklamace a nákup v e-shopu, nájem bytu a kauce, výpověď z práce, sousedé, dědictví, výživné, exekuce, pokuty, újma na zdraví (bolestné), pojištění, spor s bankou, dopis od soudu nebo úřadu; smlouvy a úrok z prodlení, daně a DPH, účetnictví, GDPR, stavební řízení, vyhlášky obcí a místní poplatky, energie (ERÚ), veřejné zakázky, dotace, hospodářská soutěž, domény .eu, finanční služby a IFRS přijaté EU. Je to návod k vyhledávání, ne právní ani daňové poradenství; výstupem je přehled pramenů."
---

# /zdroj-prava -- Zdroj práva: rešerše a citace pramenů

> Verze 5.7.1 (1. 1. 2027), veřejná verze pro Claude (chat, Cowork, Claude Code), ChatGPT a další AI aplikace se skilly (Agent Skills), pro právní, daňové a účetní (IFRS) dotazy, s volbou hloubky rešerše. Pracuje nad vlastní právní databází přes konektor **Zdroj práva** (nástroje `reserse_*`): předpisy ČR a EU včetně primárního práva a zrušených předpisů EU, judikatura ÚS, NS, NSS, nižších soudů a SDEU, důvodové zprávy, metodika GFŘ, ÚOOÚ, ERÚ a orgánů EU, Metodika NS k náhradě nemajetkové újmy na zdraví s hodnotou bodu podle ČSÚ (`reserse_metodika`), Energetický regulační věstník a rozhodnutí ERÚ (`reserse_eru`), hodnoty pro výpočty (úrok z prodlení, inflace, indexy cen stavebních prací), stanoviska, metodiky, rozhodnutí a věstníky dalších úřadů včetně metodiky ÚOHS, MMR ke stavebnímu řádu, SÚIP, MF, NSZ, soft law Komise, opatření obecné povahy ČNB, EBA, ESMA a rozhodnutí Komise (`reserse_regulator`), vyhlášky a nařízení obcí a krajů (`reserse_usc`) a IFRS přijaté EU (`reserse_ifrs`). Komentáře ve zdroji zatím nejsou – úroveň 2 místo nich prochází metodiku a důvodové zprávy. Ke konektoru se uživatel přihlašuje e-mailem a heslem na přihlašovací stránce konektoru, nikdy v konverzaci – agent přihlašovací údaje nikdy nevidí. Co platí jen pro připojenou databázi (rozsah dat, documentId, adresy), je v souboru `zdroj.md`.

> **Soubory skillu** (čti jen ty, které rešerše potřebuje): `zdroj.md` (znalostní mapa, podrobný popis nástrojů), `strategie/<typ>.md` (ustanovení a zdroje k tématu, kdy doporučit advokáta, co upřesnit – po Kroku 1), `uroven-3.md` (důkladná rešerše – na úrovni 3 a vždy u `subpoena`), `hledani-judikatury.md` (jak hledat rozhodnutí – kdykoli hledáš judikaturu), `rozhodnuti-uradu.md` (rozhodnutí ÚOHS, ERÚ, ČNB, finančního arbitra apod.), `ifrs.md` (celý postup typu `ifrs`).

Návod, jak AI asistent v databázi Zdroj práva vyhledává a cituje prameny: najde platné znění předpisů, judikaturu, metodiku úřadů a důvodové zprávy k tématu, ověří citace podle znění a uvede, co prohledal a co v databázi chybí. Výstupem je přehled pramenů s citacemi.

**Důležité**: Zdroj práva je informační zdroj a softwarový nástroj, ne právní služba podle zákona č. 85/1996 Sb., o advokacii, ani daňové poradenství podle zákona č. 523/1992 Sb., o daňovém poradenství a Komoře daňových poradců České republiky. Výstupem je přehled pramenů, ne posouzení konkrétní situace uživatele. Výstup sestavuje AI asistent uživatele u svého poskytovatele a může obsahovat chyby. Před rozhodnutím nebo odesláním dokumentu se obraťte na advokáta, u daní na daňového poradce.

## Jak používat (pro uživatele)

Vyvolej skill s tématem rešerše (např. `dsr`, `nda`, `subpoena`, `tax`, `stavebni`, `pracovni`): v Claude je v nabídce „/“ pod názvem `zdroj-prava` (v Claude Code jako `/zdroj-prava:zdroj-prava`), v ChatGPT a dalších aplikacích se skilly ho vyber mezi skilly nebo zmiň jeho název. Stačí ale i popsat, co hledáš, skill se spustí sám. AI provede:

1. **Ověření připojení k databázi** přes konektor Zdroj práva (jednorázově na začátku konverzace). Konektor Zdroj práva musí být ve vaší AI aplikaci přidaný a zapnutý: v Claude tlačítkem **+** → **Konektory** (stav v Claude Code ukáže příkaz `/mcp`), v ChatGPT a dalších aplikacích podle návodu v README.
2. **Upřesnění rešerše** – zeptá se na údaje, které mění, které prameny a které znění hledat (např. rozhodný den, druh plnění, typ subjektu, fáze řízení). Jména, částky ani doklady nepotřebuje.
3. **Rešerši v hloubce, kterou si zvolíte** — skill se zeptá na úroveň rešerše, pokud ji neuvedete v zadání: **1 – předpis** (přesná znění ustanovení a chystané změny), **2 – předpis a výklad** (navíc metodika úřadů a důvodové zprávy; komentáře v databázi zatím nejsou), **3 – důkladná** (navíc judikatura, kterou databáze obsahuje). U předvolání a soudního doručení je úroveň 3 povinná. Citace se na každé úrovni ověřují podle znění pramene (ověření se týká znění, ne správnosti výkladu).
4. **Výstup rešerše** – přehled nalezených pramenů s ověřenými citacemi, obecné poznámky k výkladu, rozsah prohledávání a co v databázi chybí; je-li to na místě, doporučení obrátit se na advokáta nebo daňového poradce.

Výstup není právní radou k vaší konkrétní situaci; k té se obraťte na advokáta, u daní na daňového poradce.

**Návod** (první nastavení, zadávání rešerší, ochrana údajů, řešení potíží): [README repozitáře pluginu](https://github.com/PCMidware/zdroj-prava#readme). Pro AI agenta: když se uživatel ptá, jak skill nastavit nebo používat nebo co umí, odpověz stručně a přidej tento odkaz. Do běžných výstupů rešerše ho nepřidávej.

> ⚙ Sekce s technickými detaily (nástroje konektoru, vyhledávací syntaxe) jsou ve zbytku skillu označené poznámkou „Pro AI agenta". Při čtení skillu jako uživatel je můžete přeskočit.

## Krok 0 — ověření připojení k právní databázi

Vlastní právní databáze připojená přes konektor **Zdroj práva** je **jediným autorizovaným zdrojem** právních informací pro tento skill. Konektor (vzdálený MCP server s nástroji `reserse_*`) ověřuje uživatele e-mailem a heslem na své přihlašovací stránce; **přihlašovací údaje ani klíče nikdo – uživatel ani agent – nezadává do konverzace a agent je nikdy nevidí.**

1. **Jednorázově na začátku konverzace** zavolej `reserse_stav`.
   - Výstup „Připojení funguje. Zdroj: vlastní právní databáze …“ → pokračuj. Výstup uvádí i rozsah dat (předpisy, judikatura, metodika) – co v něm chybí, uveď v Rozsahu rešerše.
   - Nástroje `reserse_*` nevidíš → nejdřív je vyhledej. Kde je nástrojů hodně, načítají se nástroje konektorů až po vyhledání (hledání nástrojů, dotaz „reserse“). Název může mít podle aplikace předponu (např. `mcp__…__reserse_stav`) nebo před ním může být název konektoru; rozhoduje koncovka `reserse_*`.
   - Nástroje nenajdeš ani vyhledáním → konektor není zapnutý. Požádej uživatele, ať ho ve své AI aplikaci zapne (v Claude tlačítkem **+** → **Konektory** → *Zdroj práva*, v Claude Code příkazem `/mcp` zkontroluje připojení, v ChatGPT a dalších aplikacích podle návodu v README). Pokud konektor nemá vůbec přidaný, ať si ho přidá jako vlastní konektor – vzdálený server MCP s názvem Zdroj práva, adresou `https://mcp.zdrojprava.cz/mcp` a přihlášením OAuth (v claude.ai *Nastavení → Konektory → Přidat vlastní konektor*) a přihlásí se e-mailem a heslem svého účtu, který si založil na https://zdrojprava.cz (zapomenuté heslo si obnoví odkazem „Zapomenuté heslo?“ na přihlašovací stránce). Přidej odkaz na návod: [README repozitáře pluginu](https://github.com/PCMidware/zdroj-prava#readme).
   - Výstup `CHYBA: …` → počkej 30–60 sekund a zopakuj `reserse_stav` jednou. Když chyba trvá, sděl ji uživateli doslova a nabídni pokračování za chvíli (databáze se mohla zrovna aktualizovat).
2. Bod 1 přeskoč, pokud už `reserse_stav` v této konverzaci připojení potvrdil.
3. **Na úrovni 2 a 3 přečti v `zdroj.md`** (znalostní mapa vlastní databáze; čti jen potřebné oddíly) záhlaví a oddíl „Co databáze obsahuje“. Na úrovni 1 stačí rozsah dat z výstupu `reserse_stav`. Oddíl „Nástroje konektoru – podrobný popis“ (asi 24 tis. znaků) čti jen u nástroje, který tabulka níže a jeho vlastní popis nevysvětlují dost (řazení, omezení, neobvyklý výstup), další oddíly (documentId, formát citací, doporučené zdroje podle typu) až když je rešerše potřebuje. Mapu použij, jen když zdroj v jeho záhlaví odpovídá názvu zdroje z `reserse_stav`. Jinak ho nepoužívej, řiď se jen výstupy nástrojů a ve výstupu uveď, že znalostní mapa pro připojený zdroj chybí.
4. Když připojení nefunguje, informuj uživatele hláškou: *„Nepodařilo se připojit k právní databázi. Mohu pokračovat, ale citace zákonných ustanovení nebudou nezávisle ověřeny — ověřte je u zdroje."* Zeptej se, zda chce (a) zkusit to znovu později, (b) pokračovat bez ověřených citací s jasným označením ve výstupu, nebo (c) přerušit. Bez uživatele viz „Rešerše bez uživatele“.

> ⚙ **Pro AI agenta — přihlašovací údaje**: o přihlašovací údaje k právní databázi **nikdy nežádej a nikdy je nepřijímej**. Pokud je uživatel sám nabídne nebo vloží do konverzace, nepoužívej je, upozorni ho, ať je nesdílí, a odkaž ho na provozovatele služby Zdroj práva. Právní databázi neotevírej v prohlížeči a nepřihlašuj se do ní – jedinou cestou je konektor.

## Rešerše přes nástroje konektoru Zdroj práva (Pro AI agenta)

Výstupem nástrojů je čistý text (řádek s původním zdrojem je jen pro kontrolu, ve výstupu rešerše se neuvádí – viz Zdroj u citace) – nízká spotřeba tokenů, žádný prohlížeč.

Stručný přehled; **podrobný popis parametrů, chování a omezení každého nástroje je v `zdroj.md`, oddíl „Nástroje konektoru – podrobný popis“** – čti ho podle Kroku 0 bod 3 (jen když tabulka a popis nástroje nestačí).

| Účel | Nástroj a hlavní parametry | Na co nezapomenout |
|---|---|---|
| Paragraf předpisu ČR | `reserse_paragraf` – `query: "89/2012 §1730"`, `datum` (RRRR-MM-DD, znění k danému dni) | Nejrychlejší cesta k platnému znění. „⚠ ZRUŠENÝ PŘEDPIS“ necituj jako platné právo. „Nadpis skupiny paragrafů“ není nadpis citovaného paragrafu. |
| Článek, recitál nebo příloha předpisu EU | `reserse_eu` – `act` (zkratka, číslo nebo CELEX: `"GDPR"`, `"SFEU"`, `"Listina EU"`, `"CRR"`, `"IFR"`, `"IFD"`, `"2015/2366"`), `article` (`"15"`, `"recitál 63"`, `"příloha III"`), `datum` | Výstup sám uvede, ve kterých konsolidovaných zněních se článek či příloha měnily („… v N konsolidovaných zněních: změny od …“) – historie článku bez dalších volání, znění k rozhodnému dni jedním voláním s `datum`. Zrušený předpis vrátí poslední znění s „⚠ ZRUŠENÝ PŘEDPIS“ a nástupcem. „[vzorec – text jen v EUR-Lex]“ = vynechaný vzorec (NEOVĚŘENO, odkaz na EUR-Lex). U směrnice řádek „Provedení v ČR“ (předpisy ČR podle oznámení Komisi, orientačně). Mezinárodní dohody EU zkratkou nebo CELEX (`"Luganská úmluva"`, `"22007A1221(03)"`). |
| Ověření citací odpovědi | `reserse_overit` – `citace` (seznam: `"89/2012 §1730"`, `"§ 2051 o. z."`, `"GDPR čl. 15"`, `"21 Cdo 1084/2009"`, ECLI, `"C-311/18"`, `"OZV Brno 24/2025 čl. 5"`; nejvýš 30), `datum` | Před odesláním na citace předpisů ČR a EU a rozhodnutí soudů (po 30, pro každý rozhodný den zvlášť); ke každé OVĚŘENO / ČÁSTEČNĚ OVĚŘENO / ZRUŠENÝ PŘEDPIS / NEÚČINNÉ K DATU / JEN STANOVISKO GA / NENALEZENO / NEROZPOZNÁNO (NEOVĚŘENO = chyba databáze), identifikátor a znění k datu. Ověřuje existenci a znění, ne výklad; u přílohy jen to, že existuje; co nerozpozná, ověř čtením (Kontrola citací). |
| Související k ustanovení | `reserse_souvisejici` – `query: "89/2012 §1730"` nebo `"SFEU čl. 101"`; bez `druh` přehled s počty, pak `druh`: `"judikatura"`, `"metodika"`, `"eru"`, `"regulatori"`, `"usc"`, `"duvodove_zpravy"`, `"novely"`, `"legislativni_proces"`, `"clanky"` (odborné články ČPVP), `"smernice"` (směrnice EU, které předpis provádí – celý předpis, orientačně), u článku EU `"sdeu"` | U `judikatura` zúžení `soud`, `od`, `do`, `jen_publikovana`, `vazba` (`"soud"` = ustanovení uvádí soud, `"text"` = citace v textu), `agenda` (`"civilni"`, `"spravni"`, `"trestni"`); u `sdeu` zúžení `hledat` (výraz v textu rozhodnutí, řazení shoda → citovanost → velký senát); u `usc` `vydavatel`, `ico`, `kraj`, `platne_k`. `druh: "eslp"` – rozsudky a rozhodnutí ESLP, výborů OSN a EVSP z mezisoudy.cz k článku Úmluvy nebo předpisu ČR (`"209/1992 čl. 6"`): neoficiální české překlady, anotace a shrnutí, závazné je znění soudu v angličtině či francouzštině (HUDOC). Komentáře zatím nejsou. |
| Fulltext v předpisech a judikatuře | `reserse_hledat` – `query`, `judikatura: true`, `soud` (`"ÚS"`, `"NS"`, `"NSS"`, `"KS"`, `"VS"`, `"OS"`, `"SDEU"`; samostatně `"ESLP"`, `"OSN"`, `"EVSP"`, `"CAC"`, `"WIPO"`, `"EUAA"`), `od`, `do`, `jen_publikovana`, `agenda`, `soudce`, `advokat`, `jazyk` (`"en"`, `"fr"`), `rezim` (`"hybrid"`, `"semanticky"`), `page` | Paragraf v judikatuře vždy s předpisem (`"§ 2051 o. z."`). Krátké dotazy ve 2–3 variantách, slovní varianty s `rezim: "hybrid"`, hledání podle soudce a advokáta, nižší soudy a „Volnější shoda“ – pravidla v Vyhledávací syntaxi. `OR` váže slaběji než mezera, slovo s pomlčkou dej do uvozovek. V předpisech jsou novely „[novela]“ a zrušené předpisy „⚠ [zrušený předpis, zrušen …]“ řazené níž – necituj je jako platné právo. |
| Plný text | `reserse_dokument` – `document_id` (`jud:…`, `cast:…`, `predpis:…`, `eu:…` včetně čísla věci `eu:C-8/08`, `dz:…`, `met:…`, `eru:…`, `reg:…`, `usc:…`, `ciz:…`, `ifrs:…`, `oecd:…`), `offset`, `max_chars` (500–50 000, mimo rozsah se ořízne), `hledat`, `datum` (jen `usc:…`, `eu:…` a kurzy `met:cnb/kurzy`) | V dlouhém dokumentu nejdřív `hledat`, pak čti od nalezeného `offset`. Právní větu, hesla a téma necituj jako text rozhodnutí. |
| Metodika úřadů a orgánů EU | `reserse_metodika` – `query`, `predpis` (`"235/2004 §72"`, `"GDPR čl. 6"`), `zdroj` (`"gfr"`, `"uoou"`, `"eru"`, `"edpb"`, `"vatcom"`, `"sankce"`, `"spravni-komise"`, `"ehsv"`, `"ecb"`, `"komise-hs"`, `"ns-metodika"`, `"csu"`, hodnoty `"cnb"` (úrok z prodlení, repo, kurzy) a `"csu-ceny"` (inflace, indexy cen stavebních prací), `"taxud"`, `"oecd"`, `"cpvp"` (odborné články), `"eu-adr"` (pravidla ADR .eu), agentury `"ela"`, `"eu-osha"`, `"berec"`, `"cis"`), `typ`, `jen_platne` | Nezávazné. `zdroj` bez `query` či `predpis` vrátí jen přehled. Metodika NS k § 2958 o. z. a hodnota bodu bolestného (ČSÚ) – postup ve `strategie/ujma.md`. Úrok z prodlení pro pololetí: `predpis: "351/2013 §2"`; hodnoty ČNB a ČSÚ jsou odvozené údaje – uveď pravidlo z předpisu a zdroj dat (`zdroj.md`, Co databáze dodá). |
| Energetický regulační věstník a rozhodnutí ERÚ | `reserse_eru` – `query`, `druh`, `odvetvi`, `rok`, `cislo`, `platne_k` | Čísla z tabulek porovnej s PDF (odkaz a výhrada v odpovědi). |
| Další úřady a orgány EU | `reserse_regulator` – `query`, `zdroj` (`"uohs"`, `"cnb"`, `"finarbitr"`, `"mf"`, `"ctu"`, `"upv"`, `"sukl"` … ; řady `"uohs-metodika"`, `"komise-softlaw"`, `"cnb-oop"`, `"mmr-stavebni"`, `"mmr-nok"`, `"mf-metodika"`, `"mzp-metodika"`, `"upv-metodika"`, `"komise-sdeleni"` (soft law Komise ve všech oblastech; `"soft law"` = obě řady Komise), `"mpsv-ppropo"` (Příručka MPSV k zákoníku práce); úřady `"uur"`, `"suip"`, `"nsz"`, `"cak"`, `"mpsv"` (i KSVS a dodatky – `kategorie: "ksvs"`, `cislo` = číslo sdělení ve Sbírce); orgány EU `"eba"`, `"esma"`, `"ecb"`, `"komise-hs"`, `"dma"`), `kategorie`, `druh`, `predpis` (`"143/2001 §22ba"`, `"CRR čl. 92"`, `"SFEU čl. 101"`), `cislo`, `od`, `do`, `oblast`, `vysledek`, `instance`, `limit` (nejvýš 25) | Metodiky a soft law nejsou závazné, rozhodnutí jsou ilustrace praxe; vazby na paragrafy jsou strojové (u metodik ministerstev řídké) – vždy přidej fulltext se `zdroj`. Orgány EU převážně anglicky. Hodnoty `oblast` a stav dokumentů (⚠ k dřívějšímu zákonu, neaktuální, programové období) v `zdroj.md`. |
| Místní předpisy obcí a krajů | `reserse_usc` – `query`, `vydavatel`, `ico`, `kraj`, `druh`, `predpis` (zmocnění), `platne_k`, `od`, `do` | Znění ke dni složí `reserse_dokument` s `usc:…` a `datum`. |
| IFRS přijaté EU | `reserse_ifrs` – `standard`, `odstavec`, `obdobi`, `jazyk`, `query`, `zdroj`, `druh` | Postup v `ifrs.md`; obsah IFRS Foundation jen výňatky do 3 000 znaků. |
| Ověření připojení | `reserse_stav` | Jednou na začátku konverzace. |
| Změny ve Sbírce zákonů | `reserse_sbirka` – `od`, `do`, `page`, `max_items` | Otázky „co se změnilo“ a „co platí od 1. 1.“: co za období vyšlo, nabylo a pozbylo účinnosti nebo bylo novelizováno. |

**Zásady úsporné rešerše:**

- Znáš-li přesný paragraf (viz strategie typu dotazu, `strategie/<typ>.md`), začni voláním `reserse_paragraf`, ne fulltextem. Čti ale všechny odstavce (zkrácený výstup zopakuj s vyšším `max_chars`) a u klíčových ustanovení i sousední paragrafy (viz Kontrola citací).
- Výstupy jsou už čistý text; další zpracování HTML není potřeba.
- Stejné dotazy server krátkodobě pamatuje – opakované volání je rychlé, ale zbytečně je neopakuj.
- Každé volání stojí čas a kontext. Nerozkládej proto rešerši do zbytečných volání:
  - dlouhé dokumenty čti po větších částech (`max_chars` až 50 000); hledáš-li v nich jen určité místo (paragraf nebo článek novely, bod cenového výměru, výrok nebo pasáž rozhodnutí, oddíl důvodové zprávy bez zvláštní části, přechodná a zrušovací ustanovení), najdi ho nejdřív `reserse_dokument` s `hledat` (např. `"§ 18"`, `"přechodná ustanovení"`, `"zrušuje se"`, `"\"hrubá nedbalost\""`) a pak čti od nalezeného `offset` bez `hledat`. Plné texty, které je podle zvolené úrovně třeba přečíst celé (bod 4 důkladné kontroly), čti celé,
  - `reserse_stav` volej jen jednou na začátku konverzace,
  - neopakuj stejné dotazy.
- **Objem odpovědí a denní strop.** Účty služby Zdroj práva mají denní strop objemu odpovědí podle tarifu (podle sjednaných podmínek, dnes **1 000 000 až 5 000 000 znaků** za posledních 24 hodin; nástroje ho předem nehlásí). Čerpej proto šetrně vždy – strop sdílí všechny rešerše uživatele za den. **Placené tarify a zkušební licence mají navíc limit počtu volání nástrojů** (za 24 hodin a za 30 dní, u zkušební licence za celou zkoušku; každé volání se počítá) a vlastní strop znaků. Orientační spotřeba podle zkoušek (prosinec 2026): jednotlivý dotaz na znění nebo lhůtu 5–15 volání, úroveň 1 s několika ustanoveními 20–40, úroveň 2 asi 30–55 volání a 60–250 tis. znaků, úroveň 3 asi 70–110 volání a 350–800 tis. znaků – při stropu 1 000 000 znaků se tak za den zpravidla dokončí jen jedna rešerše úrovně 3; to platí i pro zkušební licenci (150 volání a 1 000 000 znaků za 24 hodin). Blížíš-li se horní hranici, další prameny jen vyjmenuj v Rozsahu rešerše a nabídni pokračování. **Toto pravidlo má přednost před „bez omezení“ rozsahu úrovně 3** (oddíl Úroveň rešerše a `uroven-3.md`): úplnost se nedosahuje opakovaným čtením celých dokumentů, ale cíleným výběrem. Proto i na úrovni 3:
  - nejdřív přehledy a seznamy (`reserse_souvisejici` bez `druh` s počty, výpisy s ukázkami, `limit` do 25), celé texty až po předvýběru,
  - v dlouhém dokumentu nejdřív `hledat` (výrok, body k ustanovení, příloha, článek novely) a čti jen od nalezeného `offset` s `max_chars` přiměřeným pasáži (např. 5 000–15 000), ne celý dokument po 50 000 znacích; celé čti jen rozhodnutí, která podle bodu 4 důkladné kontroly mají být přečtena celá,
  - celé předpisy EU a celé rozsudky SDEU (`eu:<CELEX>` bez `hledat`) neotvírej, stačí-li článek (`reserse_eu`) nebo výrok a několik bodů,
  - u dlouhých seznamů (tisíce vazeb SDEU k článkům Smluv, vazby frekventovaných paragrafů) neprocházej strany naslepo: cíleně fulltextem a filtry,
  - u rozsáhlé rešerše (úroveň 3 se stovkami výsledků ve více zdrojích) na začátku odhadni objem a počet volání; hrozí-li, že přesáhne asi polovinu stropu nebo denního limitu volání, řekni to uživateli a navrhni pořadí (co nejdřív, co až na požádání).
- To platí pro dohledání zdroje, nikoli pro rozsah rešerše — rozsah určuje zvolená úroveň (oddíl Úroveň rešerše) a na úrovni 3 pravidlo důkladné rešerše (`uroven-3.md`), které má přednost před ostatními zásadami úsporné rešerše, ne však před pravidlem Objem odpovědí a denní strop.

**Nedostupný server:** když nástroj vrátí `CHYBA` „Server právních rešerší je dočasně nedostupný…“ (např. během nahrávání dat), **nezkoušej** volání hned opakovat a postupuj takto:
1. Řekni uživateli, že server je teď vytížený a které části rešerše zatím chybí.
2. Nabídni pokračování za chvíli, zpravidla za minutu.
3. Až uživatel souhlasí, navaž přesně tam, kde rešerše skončila; už stažené výsledky neopakuj.
4. Rešerši nevydávej za úplnou, dokud chybějící části nedoplníš (bod 9 důkladné kontroly).

**Rešerše bez uživatele** (naplánovaná úloha, agent – nikdo neodpoví na otázku):
- výpadek: počkej 30–60 sekund a volání jednou zopakuj; selže-li znovu, pokračuj jinými částmi a nedostupnou část uveď v Rozsahu rešerše. Není-li databáze dostupná vůbec, skonči s oznámením; citace z paměti nepiš,
- typ dotazu odvoď, chybějící údaj nahraď výslovně uvedeným předpokladem, úroveň rešerše podle oddílu Úroveň rešerše.

Hlášky **„Denní limit objemu odpovědí pro váš účet je vyčerpán“**, **„Denní limit tarifu … je vyčerpán“**, **„Denní limit objemu odpovědí tarifu … je vyčerpán“**, **„Limit tarifu … je vyčerpán“** (volání za 30 dní), **„Zkušební licence vyčerpala …“**, **„Zkušební licence skončila“**, **„Účet nemá předplatné“** a **„Předplatné tarifu … skončilo“** znamenají limit nebo konec licence účtu (ochrana před hromadným stahováním, počítá se klouzavě): volání neopakuj, rešerši přeruš, sděl uživateli, které části chybí a kdy se limit podle hlášky uvolní, a v Rozsahu rešerše to uveď; potřebuje-li víc pro konkrétní rešerši, ať se obrátí na provozovatele služby Zdroj práva. Hláška **„IFRS je samostatný modul, který vaše licence … nezahrnuje“** znamená, že účet modul IFRS nemá: typ `ifrs` z jiných zdrojů nedělej a předej uživateli odkaz z hlášky.

Hláška „nejde o výpadek … (druh chyby: …)“ znamená chybu zpracování konkrétního dotazu: stejné volání neopakuj, zkus jiné parametry nebo jinou cestu (fulltext, jiný filtr) a uveď to jako omezení. Totéž platí, vrací-li **stejné volání** „dočasně nedostupný“ opakovaně, zatímco jiná volání fungují.

## Úroveň rešerše

Hloubku rešerše volí uživatel. Rozsah podle tohoto oddílu má přednost před obecnými pokyny k rozsahu v ostatních sekcích (kromě pravidla Objem odpovědí a denní strop); pro úroveň 3 platí celá Povinná důkladná kontrola (`uroven-3.md`).

| Úroveň | Co prověříš | Kdy se hodí |
|---|---|---|
| **1 – Předpis** | Platné znění relevantních ustanovení podle Kontroly citací (všechny odstavce, u klíčových ustanovení i sousední paragrafy), platnost předpisu a chystané změny (Legislativní proces); u předpisů EU článek přes `reserse_eu`. Komentáře ani judikaturu neprověřuješ. | Otázka, na kterou dopadá přímo znění: zákonná lhůta, povinné náležitosti, kdo je povinen. |
| **2 – Předpis a výklad** | Úroveň 1 a navíc výklad: metodika správních orgánů a u klíčových ustanovení důvodová zpráva (podrobnosti pod tabulkou). Komentáře ve zdroji zatím nejsou, odborné články jen z Časopisu pro právní vědu a praxi (`druh: "clanky"`, CC BY 4.0) – uveď to v Rozsahu rešerše. Judikaturu nevyhledáváš, **kromě výjimek (a)–(c)** pod tabulkou. | Běžné výkladové otázky: smlouvy s dodavateli, ochrana osobních údajů, mlčenlivost, daně. |
| **3 – Důkladná** | Celá Povinná důkladná kontrola judikatury a komentářů (body 1–9) a u klíčových ustanovení důvodová zpráva (viz níže). K otázce polož jeden dotaz i do odborných článků ČPVP (`druh: "clanky"`). | Spory, soudní doručení, daňová kontrola, nová nebo sporná otázka, ověření citací v hotovém textu. |

**Výklad na úrovni 2:** projdi metodiku správního orgánu (`reserse_metodika`, u daní GFŘ, u osobních údajů ÚOOÚ a EDPB, u energetiky ERÚ; u ostatních úřadů `reserse_regulator` – mj. stavební řád MMR a ÚÚR, pracovní právo SÚIP a Příručka MPSV, místní poplatky a ČÚS MF, dotace NOK, trestní řízení NSZ; u předpisů EU i soft law Komise, `zdroj: "soft law"`) a důvodovou zprávu. Označ je jako metodiku či důvodovou zprávu, ne jako komentář. Rozhodnutí ČR uvedená ve strategii typu, která v rešerši sám neotevřeš, uveď jen s poznámkou „v této rešerši neotevřeno, neověřeno“ (slova „strategie“ a „skill“ do odpovědi nepiš).

**Výjimky pro judikaturu na úrovni 2:**

- **(a) dotaz přímo na judikaturu** (rozhodnutí konkrétního soudce nebo advokáta, rozhodnutí podle spisové značky, „jak k tomu rozhodují soudy“): hledej ji v rozsahu dotazu.
- **(b) soukromoprávní otázka, ke které žádný úřad metodiku nevydává** (smlouvy a smluvní pokuta, náhrada škody mezi soukromými osobami, spotřebitelské a sousedské spory, dědictví): projdi publikovaná rozhodnutí NS a ÚS ke klíčovému ustanovení (`reserse_souvisejici`, `druh: "judikatura"`, `soud: "NS,ÚS"`, `jen_publikovana: true`, podle právní věty) a otevři nejvýš asi 5 nejpřiléhavějších. V otázce na úroveň řekni, že výklad dává hlavně judikatura, a zvaž doporučit úroveň 3.
- **(c) předpis EU a české ustanovení, které ho provádí** (GDPR, směrnice o DPH a ZDPH, PSD2 a zákon o platebním styku, spotřební daně, cla, spotřebitelské směrnice): rozsudky SDEU jsou výkladem unijního předpisu a metodika úřadů nejnovější z nich často nezná. Vezmi `reserse_souvisejici` s článkem a `druh: "sdeu"`, přečti výrok nejvýš asi 5 rozsudků, které dopadají na otázku – z položek „vykládá“, z „cituje“ jen s ukázkou k výkladu článku, a rozsudky velkého senátu –, a **vždy zkontroluj rozsudky za poslední dva roky** (fulltext `reserse_hledat` se `soud: "SDEU"` a `od`). Zařazení „vykládá“ je strojové a může chybovat. U článků Smluv (SFEU čl. 101 a 102) seznam zúži parametrem `hledat`.

Co v rámci výjimky neprojdeš, uveď v Rozsahu rešerše („česká judikatura neprověřena, z rozsudků SDEU přečteny …“).

**Doporučená úroveň** (v otázce ji označ):

| Typ dotazu | Doporučená úroveň |
|---|---|
| `dsr`, `nda` | 1 (dotaz podle standardu); při odchylce od standardu (omezení práva, neobvyklá nebo široká žádost, NDA s nestandardními ujednáními) 2; žadatel ve sporu se správcem (i bývalý zaměstnanec) 3 |
| `privacy`, `hold`, `vendor`, `insurance`, `tax`, `custom`, `vz`, `finance`, `ujma`, `domeny`, `stavebni`, `pracovni`, `spotrebitel` | 2 (jednoduchá otázka na lhůtu, sazbu nebo povinnou náležitost 1) |
| `najem` | 2; při sporu (výpověď, vyklizení, žaloba, zadržená jistota) 3 |
| `finance` – obezřetnostní požadavky bank a investičních podniků (CRR, IFR, IFD, CRD, ZPKT, zákon o bankách) | 2 i u dohledové povinnosti vůči ČNB; místo důkladné rešerše judikatury (k těmto předpisům prakticky není) obsahuje úroveň 3 **Q&A EBA k dotčeným článkům a dotčené pokyny EBA celé** (viz Evropská obezřetnostní regulace v `strategie/finance.md`) |
| `souteze` | 2; 3 při šetření ÚOHS či Komise, sporu o náhradu škody nebo zvažované žádosti o shovívavost – v tom případě s pravidlem Soutěžní věci (`strategie/souteze.md`) a hospodárně (Zásady úsporné rešerše, Objem odpovědí) |
| `subpoena` | 3 povinně: nižší úroveň nenabízej, jen oznam, že rešerše bude důkladná |
| `ifrs` | 2; 3 u významného úsudku nebo situace k posouzení specialistou (`ifrs.md`); 1 jen u dohledání textu odstavce. Úrovně mají u `ifrs` vlastní obsah (`ifrs.md`, oddíl 0, Úrovně u `ifrs`): úroveň 3 neznamená důkladnou rešerši judikatury |
| doplňkové strategie `energie`, `aml`, `dotace` | podle typu, ke kterému dotaz patří |
| `mistni` | 1 (znění vyhlášky účinné k rozhodnému dni); při výkladu nebo sporu o zákonnost vyhlášky 2 |

Ukáže-li se v Kroku 3, že je na místě advokát nebo daňový poradce, doporuč úroveň 3 a řekni proč (výslovný údaj tabulky pro danou situaci má přednost). Uživatel smí zvolit nižší; pak to uveď v Rozsahu rešerše. Je-li nižší úroveň už v zadání (nebo se taková situace ukáže až během rešerše), znovu se neptej: dokonči rešerši na zadané úrovni a v Rozsahu rešerše uveď, že doporučená je úroveň 3, proč, a co by na ní přibylo (např. judikatura NSS k ustanovení).

**Otázka na úroveň:** polož ji po Kroku 1 a 2, v jedné zprávě s upřesňujícími otázkami z Kroku 4. Kde je k dispozici nástroj pro otázky s volbami, použij ho. Vzor:

> Jakou úroveň rešerše chcete?
> Úroveň rešerše 1 – předpis: ověřené znění a chystané změny (nejrychlejší)
> Úroveň rešerše 2 – předpis a výklad (metodika správních orgánů a důvodové zprávy; komentáře ve zdroji zatím nejsou)
> Úroveň rešerše 3 – důkladná: navíc judikatura, kterou databáze obsahuje, a důvodová zpráva (může trvat několik minut)
> Pro tuto rešerši doporučuji úroveň rešerše 2. Citace ověřím podle znění pramene na každé úrovni.

Odpověď „ano“, „ok“ nebo „pokračuj“ potvrzuje doporučenou úroveň.

**Název úrovně:** uživateli vždy piš „úroveň rešerše 1/2/3“, nikdy jen „úroveň“. „Úroveň 2“, „úroveň 3“ apod. v zadání znamená vždy úroveň rešerše (rozsah prověřených pramenů), nikdy tón, důraznost nebo formálnost dopisu či jiného dokumentu.

**Kdy se neptej:**
- Úroveň je v zadání: číslem, nebo slovy „jen zákon“ či „jen předpis“ (1), „s komentáři“ (2), „vyčerpávající“, „důkladná“ nebo „včetně judikatury“ (3), případně v argumentu příkazu (typ a úroveň, např. `nda 2`).
- Jde jen o doslovné znění předpisu bez výkladu („Vypiš § 1729 OZ“): úroveň 1.
- Jde o ověření citací v hotovém textu („znovu ověř citace“): úroveň 3, pokud uživatel neuvede jinou.
- Další dotaz stejného typu ve stejné konverzaci: platí dříve zvolená úroveň. Změní-li se téma rešerše nebo ukáže-li se, že jde o spor či řízení u úřadu, zeptej se znovu.
- Nikdo nemůže odpovědět (naplánovaná nebo jiná úloha bez uživatele): úroveň 2, úroveň 3 jen je-li v zadání úlohy, a v Rozsahu rešerše uveď, že úroveň 3 lze spustit na požádání. U `subpoena` i tehdy úroveň 3, ale hospodárně podle pravidla Objem odpovědí; dojde-li limit, rešerši přeruš podle hlášky o vyčerpaném limitu.
- Typ `subpoena`: vždy úroveň 3.

**Na každé úrovni vždy:**
- Krok 0 a ověření každé citace podle znění (Kontrola citací), platnost předpisu a Legislativní proces relevantních předpisů,
- upozornění, kdy je na místě advokát nebo daňový poradce (Krok 3),
- v Rozsahu a úplnosti rešerše zvolená úroveň a co se na ní neprověřovalo, např. „Judikatura neprověřena (úroveň 2).“ Rešerši na úrovni 1 nebo 2 nikdy nevydávej za důkladnou,
- na úrovni 1 nevyvozuj závěr, který neplyne přímo ze znění. Když odpověď vyžaduje výklad (znění je nejasné nebo jde o aplikaci na sporný skutkový stav), řekni to a doporuč úroveň 2 nebo 3.

**Prohloubení:** po výstupu na úrovni 1 nebo 2 nabídni jednou větou vyšší úroveň. Při prohloubení navaž na už nalezené a stažené výsledky neopakuj.

**Důvodová zpráva (úroveň 3, u úrovně 2 místo komentářů):** u klíčových ustanovení zkontroluj oddíl Důvodové zprávy (`reserse_souvisejici`, `druh: "duvodove_zpravy"`) a relevantní oddíly přečti přímo (`reserse_dokument`, `dz:<tisk>/<období>:<oddíl>`). Nadpis oddílu čísluje paragrafy podle návrhu zákona; je-li uvedeno „v návrhu § …, při projednávání přečíslováno“, cituj oba údaje. Důvodová zpráva není závazná a nepokrývá tisky před rokem 1998 – chybí-li oddíl, uveď to jako omezení. **Pozměňovací návrhy, usnesení výborů a návrhy Senátu** výstup uvádí u tisku zvlášť („Pozměňovací návrhy a usnesení k tisku (nejde o důvodovou zprávu vlády)“, documentId `dz:<tisk>/<období>:sd<číslo>.<oddíl>`, usnesení výboru `dz:<tisk>/<období>:t<podtisk>.<bod>`): odůvodnění píše předkladatel (poslanec, výbor) a vysvětluje jen jeho změnu, údaj „přijetí: přijat / nepřijat (odhad z textu)“ je odhad porovnáním textu se zněním schváleným Sněmovnou, ne výsledek hlasování („neověřeno“ = nejde určit). U ustanovení, které vzniklo pozměňovacím návrhem, je jeho odůvodnění jediným vysvětlením: cituj „pozměňovací návrh SD 2421 k sněmovnímu tisku 205/8, odůvodnění“ s výhradou, že jde o názor předkladatele, a uveď odhad přijetí. Hlásí-li výstup u tisku, že se zvláštní část v převedeném textu nenašla (důvodová zpráva má jen obecnou část nebo se nerozdělila), najdi zmínky o paragrafu v celé důvodové zprávě: `reserse_dokument` s `dz:<tisk>/<období>` a `hledat: "§ X"`, pak čti od nalezeného `offset`. Citace: „Důvodová zpráva k …, sněmovní tisk 362/6, k § 1720 návrhu“.

**Rozhodnutí úřadů (úroveň 2 a 3):** rozhodnutí ÚOHS, ERÚ, ČNB, ÚPV, nálezy finančního arbitra a podobně (i rozhodnutí ADR ve sporech o doménová jména – CAC, WIPO, nejsou judikatura) bývá ke klíčovému ustanovení desítky až tisíce. Než s nimi začneš pracovat, přečti **`rozhodnuti-uradu.md`** (vazby a fulltext, předvýběr a filtry, na úrovni 2 rozhodující pasáže nejvýš 3–5 nejrelevantnějších, na úrovni 3 všechna po předvýběru, rozhodnutí o rozkladu, soudní rozhodnutí citovaná úřadem, reprezentativní výběr ADR).

## Povinná důkladná kontrola judikatury a komentářů (úroveň 3)

Na **úrovni 3** a vždy u typu `subpoena` si před rešerší přečti **`uroven-3.md`** – jediné závazné znění tohoto pravidla (co znamená „relevantní judikatura, kterou databáze obsahuje“, postup body 1–9, široké dotazy, Kdy je průchod úplný, Frekventovaná ustanovení). Odkazy „bod 4 důkladné kontroly“, „pravidlo Kdy je průchod úplný“ a podobné v tomto skillu míří tam. U typu `ifrs` neplatí (úrovně u `ifrs` vymezuje `ifrs.md`, oddíl 0). Zvláštní obsah úrovně 3 mají obezřetnostní regulace (`strategie/finance.md`), soutěžní věci (`strategie/souteze.md`) a rozhodnutí ADR (Rozhodnutí úřadů výše).

## Znalostní mapa zdroje

Rozsah dat, chybějící druhy pramenů, formáty `documentId`, hodnoty `document_class`, adresy a další specifika připojené právní databáze jsou v souboru **`zdroj.md`**; komentáře ve vlastní databázi zatím nejsou. Postup a podklady k IFRS jsou v **`ifrs.md`**. Mapu **neobjevuj znovu za běhu** — používej ji přímo pro rychlé cílené vyhledávání. Jediná výjimka: narazíš-li na rozpor mezi mapou a tím, co nástroje skutečně vracejí, **řiď se nástroji** a rozpor nahlas uveď v odpovědi.

> ⚙ **Pro AI agenta — dostupnost**: vše, co ve vlastní databázi je, je čitelné. Chybí ale celé druhy pramenů (komentáře, články kromě ČPVP, knihy, vzory) a u okresních, krajských (civilních a trestních) a vrchních soudů jsou jen rozhodnutí zveřejněná na rozhodnuti.justice.cz od roku 2020 (výběr; fulltext celého textu jen podle kmene slova) – co se nepodařilo prověřit, vždy zaznamenej jako omezení rešerše.

### Vyhledávací syntaxe

- **Přímý přístup k paragrafu** (nejrychlejší a nejpřesnější): `reserse_paragraf` s `query: "číslo/rok §paragraf"`
  - Příklad: `89/2012 §1730` → přímá navigace na § 1730 OZ ve verzi platné k dnešnímu dni.
  - **Používej tento formát vždy, když víš přesně, který paragraf chceš.**
- **Přímý přístup k článku nařízení EU**: `reserse_eu` s `act` a `article` (např. `act: "GDPR"`, `article: "15"`).
- **Judikatura**: než začneš hledat rozhodnutí (úroveň 3, `subpoena`, výjimky (a)–(c) na úrovni 2), přečti **`hledani-judikatury.md`** – varianty dotazů, hybridní hledání, vazby na paragraf, soudce a advokát, nižší soudy, volnější shoda. Nejkratší pravidlo: krátké dotazy ve 2–3 variantách slovy, která píše soud, paragraf vždy s předpisem (`"§ 2051 o. z."`), rozhodnutí podle značky `reserse_dokument` s `"jud:<spisová značka>"`.
- **Jména jiných fyzických osob nehledej.** Podle jména lze vyhledávat jen soudce (v roli, v níž ve věci rozhodovali) a advokáty (jako zástupce nebo obhájce). Rozhodnutí soudů a úřadů podle jména účastníka, svědka, zaměstnance nebo jiné fyzické osoby nevyhledávej – ani fulltextem (`reserse_hledat`, `reserse_regulator`, `reserse_metodika`), ani `hledat` v dokumentu –, jména fyzických osob ze zadání do dotazů nevkládej a nesestavuj přehled rozhodnutí o konkrétní soukromé osobě. Žádá-li to uživatel, vysvětli, že databáze takové hledání neumožňuje (ochrana osobních údajů), a nabídni hledání podle právní otázky, spisové značky nebo názvu právnické osoby, která není klientem ani protistranou.
- **Údaje klientů a účastníků do dotazů nevkládej**: kromě jmen ani rodná čísla, data narození, adresy, e-maily a telefony, názvy společností klienta a protistrany, čísla smluv, faktur, účtů a interní spisové značky, ani konkrétní částky a data z případu (rozhodný den v `datum`, `platne_k`, `od` a `do` zadat smíš, stejně tak obec a u místního předpisu ulici bez čísla popisného; doménu nebo značku klienta ne). Dotaz formuluj podle právní otázky a obecných znaků situace („výpověď zaměstnance ve zkušební době“, ne jméno a datum nástupu). Údaje z případu použij až v textu odpovědi, ne v parametrech nástrojů. Spisové značky soudních rozhodnutí a čísla předpisů do dotazů patří.
- **Přesná fráze**: uzavři do `""` (např. `"zjevně nedůvodná žádost"`).
- **Filtrování dle typu dokumentu**: parametr `document_class` (hodnoty podle zdroje uvádí `zdroj.md`).

### Předem definované vyhledávací strategie dle typu dotazu

Po určení typu dotazu (Krok 1) **přečti soubor strategie typu** – obsahuje výchozí ustanovení a zdroje, zvláštní pravidla typu, kdy doporučit advokáta (Krok 3) a upřesnění rešerše (Krok 4). U doplňkové strategie (`energie`, `aml`, `dotace`) čti i soubor typu, ke kterému dotaz patří. Zasahuje-li dotaz do dvou typů (GDPR žádost propuštěného zaměstnance, úraz v práci, daň z nájmu), urči hlavní a přečti i druhý; platí situace k doporučení advokáta z obou a vyšší z doporučených úrovní. Další soubory strategií nečti.

> Strategie je **výchozí bod, ne úplný výčet**. Ustanovení ověřuj podle celého znění (viz Kontrola citací) a dohledej i další relevantní úpravu. Když ustanovení nesedí, je zrušené nebo pro dotaz chybí, najdi platnou úpravu (sousední ustanovení, metodika, důvodová zpráva, `reserse_hledat`) a ve výstupu to uveď. Údaj **Ověřeno** uvádí, kdy byla celá strategie naposledy ověřena proti platnému znění. Je-li starší než 2 měsíce, ověřuj šířeji a zkontroluj Legislativní proces. Novější rozsudky a novely vyhlášené po tomto datu strategie nezná – podívej se po nich vždy.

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
| `spotrebitel` | `strategie/spotrebitel.md` | | |

Doporučené zdroje k jednotlivým typům dotazů uvádí `zdroj.md` (oddíl „Doporučené zdroje podle typu dotazu“).

**Rozsah vyhledávání**: Na úrovni 3 není počet dotazů na judikaturu předem omezen – v mezích pravidla Objem odpovědí a denní strop, které má přednost. Použij tolik cílených dotazů a projdi tolik výsledkových stránek, kolik je nutné k vyčerpání relevantních zdrojů. Zbytečně neopakuj totožné dotazy a průběžně deduplikuj výsledky; plné texty rozhodnutí otevírej podle bodu 4 důkladné kontroly. Na úrovni 1 stačí `reserse_paragraf` (u předpisů EU `reserse_eu`), Legislativní proces a u minulého rozhodného dne novely s přechodnými ustanoveními, na úrovni 2 přibude metodika správních orgánů, důvodová zpráva a u výjimek (a)–(c) judikatura (oddíl Úroveň rešerše).

## Vyvolání

```
/zdroj-prava [téma] [úroveň]
```

V Claude Code má příkaz předponu pluginu: `/zdroj-prava:zdroj-prava [téma] [úroveň]`. Úroveň rešerše 1–3 (oddíl Úroveň rešerše) je nepovinná, např. `/zdroj-prava:zdroj-prava nda 2`; bez ní se skill zeptá.

Témata rešerše (typy):

- `dsr` — práva subjektu údajů (přístup, výmaz, oprava, lhůty a výjimky)
- `privacy` — ochrana osobních údajů obecně
- `hold` — uchování dokladů a důkazů před sporem (litigation hold), archivační a skartační lhůty
- `vendor` — smlouvy mezi podnikateli (splatnost, úrok z prodlení, vady, smluvní pokuta, výpověď)
- `spotrebitel` — nákup zboží a služeb spotřebitelem (reklamace, odstoupení od smlouvy z e-shopu, záruka, mimosoudní řešení sporů)
- `nda` — mlčenlivost, důvěrné informace a obchodní tajemství
- `subpoena` — předvolání, výzva nebo jiná písemnost od soudu, policie či úřadu (platební rozkaz, výzva k vyjádření, svědecká povinnost)
- `insurance` — pojištění a pojistné události
- `tax` — daně (daň z příjmů, DPH, daňový řád a další daně)
- doplňková témata: `energie` (ceny energií, licence, sankce ERÚ – `strategie/energie.md`), `aml` (opatření proti praní peněz) a `dotace` (dotace a fondy EU, zakázky příjemců, způsobilé výdaje, finanční kontrola – `strategie/dotace.md`); přiřaď je k tématu, ke kterému rešerše patří (`vendor`, `tax`, `custom` …)
- `mistni` — místní předpisy obce nebo kraje (obecně závazné vyhlášky a nařízení: noční klid, veřejný pořádek, místní poplatky, požární řád, tržní řád, reklama)
- `vz` — veřejné zakázky (režimy, dělení na části, limity, dozor ÚOHS a sankce)
- `finance` — finanční a platební služby (neautorizované platby, zneužití karty nebo bankovnictví, spotřebitelský úvěr, finanční arbitr) a obezřetnostní požadavky bank a investičních podniků (CRR, IFR, IFD, Q&A a pokyny EBA)
- `souteze` — hospodářská soutěž (kartel, výměna informací, zneužití dominance, spojování podniků, shovívavost a narovnání, pokuty ÚOHS a Komise, náhrada škody)
- `domeny` — spory o doménová jména (.eu, ADR u Rozhodčího soudu – CAC – a WIPO)
- `stavebni` — stavební právo a územní plánování (povolení záměru, kolaudace, odstranění a dodatečné povolení stavby, územní plán, změna ceny díla podle indexu cen stavebních prací)
- `pracovni` — pracovní právo a BOZP (pracovní doba, mzda a minimální mzda, dovolená, dohody, výpověď, odstupné a jiné skončení pracovního poměru, povinnosti zaměstnavatele v BOZP a při pracovním úrazu, kontrola inspekce práce)
- `ujma` — újma na zdraví a odpovědnost za škodu (dopravní nehoda, zvíře, výrobek, zdravotní péče, bolestné a ztížení společenského uplatnění, nároky osob blízkých, pojištění odpovědnosti)
- `najem` — nájem bytu, domu a prostoru sloužícího podnikání (jistota, nájemné, vyúčtování služeb, vady, výpověď a skončení nájmu, opotřebení)
- `ifrs` — IFRS přijaté EU (text standardu pro účetní období, výklad IASB, agendová rozhodnutí IFRS IC, ESMA; postup v `ifrs.md`, oddíl 0); ne české účetní předpisy (vyhláška 500/2002 Sb., ČÚS – úplná znění v `reserse_regulator`, `zdroj: "mf-metodika"`) – ty jako `custom`
- `custom` — jiné téma bez vlastního typu (dědictví, exekuce, výživné a rozvod, sousedské vztahy, přestupky, obchodní korporace, autorské právo …)

Není-li téma zadané, **odvoď ho z dotazu**; nehodí-li se žádné, použij `custom`. Na téma se ptej, jen když různá témata vedou k různé rešerši.

## Citace právní opory z právní databáze

Vlastní právní databáze připojená přes konektor Zdroj práva je **jediným autorizovaným zdrojem** právních citací pro tento skill. Cíl: aby každá citace zákona, paragrafu nebo rozhodnutí ve výstupu rešerše byla **přesná, aktuální a dohledatelná** v právní databázi Zdroj práva — žádná halucinovaná citace.

**Co právní databáze dodá do odpovědi a jak které prameny použít** (předpisy, znění k rozhodnému dni, judikatura, metodika, soft law a metodiky úřadů, praxe orgánů EU, finanční arbitr, místní předpisy, ERÚ, chystané změny): `zdroj.md`, oddíl „Co databáze dodá do výstupu rešerše“. Metodika, soft law a rozhodnutí úřadů nejsou pramen práva – uveď je v oddílu Metodika správních orgánů; nález finančního arbitra zvlášť; místní předpisy, cenové výměry ERÚ a OOP ČNB jako právní předpisy či opatření obecné povahy v Právní opoře.

Předpis nebo rozhodnutí cituj přímo (číslo předpisu a ustanovení, soud a spisová značka) ve formátu:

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
| Novela s dělenou účinností (části účinné dřív nebo později než zákon jako celek) | den účinnosti právě té části podle závěrečného ustanovení novely, ne den účinnosti zákona; např. zák. č. 215/2026 Sb. mění stavební zákon zčásti už od 1. 12. 2026 (`strategie/stavebni.md`). Nástroje dřívější účinnost části nemusí poznat: „předpis ještě nebyl účinný“, NEÚČINNÉ K DATU nebo ČÁSTEČNĚ OVĚŘENO u novely proto platí pro celek – o citovaném bodu rozhoduje závěrečné ustanovení, přečti ho |
| Veřejné zakázky, místní předpisy k budoucímu dni | viz `strategie/vz.md` a `strategie/mistni.md` (oddíl Rozhodný den) |

**Lhůty a sazby.** Uvádíš-li lhůtu, sazbu nebo částku, zkontroluj vždy: (1) znění k rozhodnému dni **a přechodné ustanovení** novely, která ji změnila – nárok nebo povinnost vzniklá dřív se často řídí starou lhůtou; (2) výjimky, prodloužení, stavění a souběžné lhůty v jiných odstavcích a jiných zákonech (např. uschovávání dokladů: účetnictví × DPH × mzdy); (3) počítání času: konec lhůty na sobotu, neděli nebo svátek (§ 607 o. z., § 33 odst. 4 daňového řádu, § 57 odst. 2 o. s. ř., § 40 odst. 1 písm. c) správního řádu, u unijních lhůt čl. 3 nařízení č. 1182/71) – den v týdnu ověř. Ptá-li se uživatel na konkrétní den a údaje uvedl, den spočítej a uveď předpoklady a pravidlo, ze kterého vychází.

**Postup:**
1. Urči rozhodný den. Když ho zadání neuvádí a odpověď na něm závisí, zeptej se (Krok 4). Když ho určit nejde, cituj dnešní znění a v Rozsahu rešerše uveď, že znění k rozhodnému dni neověřeno.
2. `reserse_souvisejici` s `druh: "novely"` u klíčového ustanovení: novely s datem účinnosti a `documentId`. Novela účinná mezi rozhodným dnem a dneškem znamená, že znění k rozhodnému dni se od dnešního liší (seznam vychází z konsolidačních vazeb e-Sbírky, mění-li se jen jiná část předpisu, ustanovení v něm není). **Seznam nemusí být úplný** a může uvádět i novelu, která ustanovení nezměnila: závisí-li na tom závěr, porovnej text k rozhodnému dni s dnešním (krok 3), ne jen seznam.
3. `reserse_paragraf` s `datum` = rozhodný den. Zkontroluj řádek „znění účinné od … do …“: rozhodný den musí do rozmezí patřit. Upozornění ve výstupu:
   - „znění platné od … do … (před účinností předpisu)“ a „⚠ K … předpis ještě nenabyl účinnosti – …“: předpis byl k rozhodnému dni vyhlášený, ale jako celek ještě neúčinný; text je vyhlášené znění, ne účinné právo – necituj ho jako platné k tomu dni a uveď, odkdy je účinný,
   - „⚠ § X v tomto znění nabývá účinnosti až D“: toto ustanovení (odlišná účinnost podle e-Sbírky) k rozhodnému dni ještě neplatí, i když zbytek znění ano – cituj předchozí úpravu (`datum` den před D), nebo uveď, že ustanovení k rozhodnému dni neplatí,
   - „⚠ Části § X nabývají účinnosti později …“: ověř, kterých odstavců se to týká, a ty necituj jako účinné,
   - „⚠ K … žádné účinné znění není“: znění k tomu dni databáze nemá (předpis zrušen nebo znění chybí) – citaci k rozhodnému dni označ jako NEOVĚŘENO.
   - „⚠ Vyhlášená novela … v textu ani v dalších zněních zatím není zapracovaná“: e-Sbírka text čerstvě vyhlášené novely ještě nemá (obvykle do 30 dnů od vyhlášení). Je-li rozhodný den v den její účinnosti nebo později, znění nemusí být úplné: uveď novelu a tuto výhradu ve výstupu i v Rozsahu a znění doporuč ověřit v PDF ve Sbírce. Je-li rozhodný den před její účinností, citace platí a stačí novelu zmínit jednou v chystaných změnách; u ustanovení, kterých se podle svého názvu zjevně netýká, ji neopakuj. Upozornění nemusí být u každé čerstvé novely; je-li rozhodný den v budoucnu, ověř změny i v Legislativním procesu.
4. Liší-li se znění k rozhodnému dni od dnešního, najdi přechodná ustanovení novely (`reserse_dokument` s `documentId` novely z kroku 2, text „Přechodná ustanovení“ nebo „Přechodné ustanovení“) a podle nich urči, které znění se použije. Důvodová zpráva novely (`druh: "duvodove_zpravy"`) vysvětlí záměr.
5. Ve výstupu uveď rozhodný den, použité znění a novely mezi rozhodným dnem a dneškem (viz Formát výstupu).

**Omezení:** `datum` mají `reserse_paragraf` (předpisy ČR), `reserse_eu` (články předpisů EU) a `reserse_dokument` u `eu:…` (konsolidované znění) a `usc:…` (znění místního předpisu ke dni). Předpisy ČR bez konsolidovaného znění (vyhlášená znění) mají jedno znění. U předpisů EU použij `reserse_eu` s `datum` (konsolidované znění k rozhodnému dni; před prvním českým konsolidovaným zněním nebo u předpisu bez konsolidovaných znění jen nejbližší znění s upozorněním – citaci označ NEOVĚŘENO). Judikatura, metodika a regulátoři se podle data nefiltrují: u metodiky ověř, k jakému znění se vyjadřuje, u judikatury, podle jakého znění soud rozhodoval (věci podle dřívější úpravy viz `hledani-judikatury.md`). Znění starší než první konsolidované znění v e-Sbírce databáze nemá.

**Kontrola citací**: u každé citace ověř podle **znění**, že rozhodující věta odstavce podporuje to, k čemu ustanovení v textu používáš. **Nadpis nestačí:** často pokrývá jen část obsahu. Totéž platí pro údaje převzaté ze strategie skillu – číslo, lhůtu i závěr rozhodnutí potvrď ve znění.
- Čti všechny odstavce a u klíčových ustanovení i sousední paragrafy ve stejné části předpisu. **Je-li text zkrácený, načti zbytek dřív, než z něj cituješ nebo vyvodíš závěr.** Bez `max_chars` vrátí `reserse_paragraf` a `reserse_eu` nejvýš 8 000 znaků; zkrácení hlásí výstup („zkráceno, celkem N znaků“ nebo „⚠ TEXT NENÍ CELÝ“). Zavolej znovu s `max_chars` aspoň N, nejvýš 50 000; delší text dočti přes `reserse_dokument` (`offset` nebo `hledat`). Výjimky bývají na konci.
- Ověř, že předpis nebyl zrušen. Nástroj u zrušeného předpisu upozorní („⚠ ZRUŠENÝ PŘEDPIS“), starší verze ne.
- Metodiky, rozhodnutí úřadů a starší judikatura citují ustanovení podle tehdejšího číslování (např. metodika ÚOHS k výši pokut z roku 2018 „§ 22a odst. 3“ ZOHS o pokutě sdružení = dnes odst. 5): ve výstupu cituj platné znění a číslování a u převzatého závěru uveď, k jakému znění se vztahoval.
- Ověř, že ustanovení je k rozhodnému dni účinné: upozornění „⚠ § X … nabývá účinnosti až …“ nebo „(před účinností předpisu)“ znamená, že k tomu dni ještě neplatí (oddíl Rozhodný den, krok 3).
- Je-li rozhodný den jiný než dnešek, ověř znění k němu (`datum`) a novely mezi rozhodným dnem a dneškem (oddíl Rozhodný den a znění k datu). U citace uveď, ke kterému dni znění platí.
- Zkontroluj chystané změny (Legislativní proces) a uveď je ve výstupu.
- **Nakonec ověř citace odpovědi nástrojem `reserse_overit`** – paragrafy a články předpisů ČR a EU (i s odstavcem a písmenem), spisové značky, č. j., ECLI a věci SDEU a documentId z výstupů nástrojů (`jud:`, `eu:`, `met:`, `reg:`, `usc:`, `dz:` …); nejvýš 30 citací v jednom volání a `datum` = rozhodný den, při více rozhodných dnech nebo víc než 30 citacích volej nástroj vícekrát. Citaci se stavem jiným než OVĚŘENO oprav, nebo označ jako neověřenou; ZRUŠENÝ PŘEDPIS a NEÚČINNÉ K DATU (ustanovení k rozhodnému dni ještě neplatí; výjimkou je část novely, která podle jejího závěrečného ustanovení nabyla účinnosti dřív) necituj jako platné právo; JEN STANOVISKO GA znamená, že rozsudek v databázi není – necituj ho jako rozhodnutí Soudního dvora; ČÁSTEČNĚ OVĚŘENO znamená, že pramen existuje, ale odstavec, písmeno, větu nebo bod nástroj neověřil, nebo databáze ještě nemá text novely účinné k tomu dni – zkontroluj je čtením a výhradu uveď; NEOVĚŘENO z nástroje znamená dočasnou chybu databáze (zopakuj, nejde o výsledek), NEROZPOZNÁNO, že nástroj citaci v tomto tvaru neumí (zkus číslo předpisu nebo documentId). **Co nástroj nerozpozná** (např. odstavce OECD, některé akty úřadů, čísla Sbírek rozhodnutí), ověř přečtením v databázi (`reserse_ifrs`, `reserse_dokument` s documentId, u vyhlášek s `datum`) a „Ověřeno v databázi Zdroj práva“ uveď jen u přečteného pramene. **Odstavec a písmeno vždy zkontroluj i podle přečteného znění** – stav nástroje je kontrola existence, ne náhrada čtení. **U rozhodnutí ověř, že citovaná pasáž je vlastní závěr soudu:** rozhodnutí nejdřív shrnuje názory účastníků, úřadu a nižších soudů, výskyt z `hledat` proto přečti i s okolím. Stav OVĚŘENO u rozhodnutí znamená, že rozhodnutí v databázi je; zda bylo přečteno celé, nebo jen podle právní věty (rozsah rešerše), uveď zvlášť. Nástroj ověřuje existenci a znění pramene, ne to, zda citaci používáš správně – obsahovou kontrolu podle znění (výše) nenahrazuje. V Rozsahu rešerše uveď počet citací ověřených nástrojem a počet ověřených čtením.

Nedodá-li právní databáze ověření, označ citaci jako **„NEOVĚŘENO — před použitím ověřte u zdroje"**.

> ⚙ **Pro AI agenta — konkrétní postup**:
> 1. **Předpis / paragraf**: `reserse_paragraf` s `query: "{číslo/rok} §{paragraf}"`, u jiného rozhodného dne než dneška i s `datum` (oddíl Rozhodný den a znění k datu); článek předpisu EU přes `reserse_eu`. **U předpisu EU ověř i použitelnost:** konsolidované znění obsahuje i ustanovení, která se použijí až později, a nástroj na to neupozorní. Přečti závěrečný článek (vstup v platnost a použitelnost) a přechodná ustanovení, u nedávno změněného článku i novelu; příklad: článek 12 nařízení č. 883/2004 ve znění od 1. 11. 2026 se na vyslané před 2. 11. 2028 nepoužije (článek 87b odst. 4).
> 2. **Výklad (úroveň 2 a 3)**: komentáře ve vlastní databázi zatím nejsou – u každého relevantního ustanovení projdi metodiku (`reserse_metodika` nebo `reserse_souvisejici` s `druh: "metodika"`, u daní GFŘ, u osobních údajů ÚOOÚ a EDPB, u energetiky ERÚ) a důvodovou zprávu (`druh: "duvodove_zpravy"`, oddíly přes `reserse_dokument`). Chybějící komentáře uveď jako omezení.
> 3. **Judikatura (úroveň 3) — povinně všechna relevantní, kterou databáze obsahuje,** podle `uroven-3.md` (vazby `reserse_souvisejici` s `druh: "judikatura"` a fulltext `reserse_hledat` s `judikatura: true`, deduplikace, plné texty podle bodu 4).
> 4. Neomezuj rešerši na prvních 5 nebo 10 výsledků. Parametr `limit` používej pouze pro technické dávkování.
> 5. **Chystané změny**: u klíčových ustanovení `reserse_souvisejici` s `druh: "legislativni_proces"`. Seznam uvádí novely celého předpisu, ne ustanovení. **Stačí jedno volání na předpis**, ne na každý paragraf. V důvodové zprávě a pozměňovacích návrzích (paragrafové znění návrhu v databázi není; `reserse_dokument` s `dz:<tisk>/<období>` a `hledat: "§ X"`) ověřuj jen návrhy, jejichž název nebo předmět míří na řešenou otázku, a schválené novely, které ještě nemají zapracovaný text; na úrovni 1 a 2 nejvýš tři. Ostatní uveď souhrnně („další návrhy novel téhož zákona: tisky …, dotčení ustanovení neověřeno“). U předpisů EU legislativní proces nástroj nemá: napiš „chystané změny předpisů EU databáze nesleduje“.
> 6. **Podle úrovně**: na úrovni 2 judikaturu nevyhledávej (kromě výjimek (a)–(c) v oddílu Úroveň rešerše); rozhodnutí citovaná v metodice, důvodové zprávě nebo rozhodnutí úřadu (ÚOHS, ERÚ, ČNB, nález finančního arbitra) vypiš s označením „podle metodiky / důvodové zprávy / rozhodnutí …, v databázi neověřeno“; na úrovni 2 i 3 u klíčových ustanovení zkontroluj důvodovou zprávu. Rozhodnutí úřadů předvybírej a čti podle `rozhodnuti-uradu.md` (na úrovni 2 rozhodující pasáže nejvýš 3–5 nejrelevantnějších).


## Postup

### Krok 1: Určení tématu rešerše

Urči téma rešerše podle zadání, nebo ho odvoď z dotazu (oddíl Vyvolání).

### Krok 2: Strategie tématu

Přečti soubor strategie tématu (oddíl Předem definované vyhledávací strategie): výchozí ustanovení a zdroje, zvláštní pravidla, kdy doporučit advokáta a co upřesnit. Typ `ifrs` má vlastní postup v `ifrs.md` (oddíl 0).

### Krok 3: Kdy je na místě advokát nebo daňový poradce

Výstupem je přehled pramenů, ne posouzení situace uživatele. Plyne-li ze zadání některá z těchto situací, uveď na začátku výstupu jednou větou, že je vhodné obrátit se na advokáta (u daní na daňového poradce):

- spor, hrozící spor nebo řízení u soudu či úřadu (kontrola, šetření, správní nebo daňové řízení),
- dotaz nebo výzva úřadu, soudu nebo orgánu činného v trestním řízení, nebo možná trestní odpovědnost,
- jednání, které by mohlo založit závazek nebo vzdání se práva,
- nová nebo sporná otázka, ke které databáze nemá výkladovou oporu (judikaturu, metodiku ani důvodovou zprávu; chybějící komentáře samy o sobě nestačí),
- běžící nebo uplynulá zákonná, soudní či úřední lhůta, jejíž zmeškání má právní následek,
- věc s více jurisdikcemi nebo s vysokou hodnotou.

Situaci posuzuj podle fakt dotazu, ne podle tématu: obecná otázka na znění, sazbu nebo lhůtu bez konkrétní sporné věci upozornění nepotřebuje. **Časově kritickou věc** (lhůta v řádu dnů, únik osobních údajů – 72 hodin, předvolání, dopis od soudu) napiš hned v první zprávě, ještě před otázkou na úroveň rešerše.

Situace typické pro téma jsou ve strategii (oddíl „Kdy doporučit advokáta nebo daňového poradce (Krok 3)“). Upozornění rešerši nezastavuje: rešerši dokonči a doporuč úroveň 3 (oddíl Úroveň rešerše).

### Krok 4: Upřesnění rešerše

Zjisti jednou zprávou, spolu s otázkou na úroveň rešerše (oddíl Úroveň rešerše), údaje, které mění, **které ustanovení, judikatura, metodika nebo znění** se hledá; když je zadání obsahuje, pokračuj rovnou. Patří sem vždy **rozhodný den**, pokud ho zadání neuvádí a rešerše na něm závisí (oddíl Rozhodný den a znění k datu), a podle tématu například druh plnění, typ subjektu, fáze řízení, důvod sporu (u odepřeného odpočtu DPH účast na podvodu, nebo neprokázaný dodavatel) a zahraniční prvek. Které údaje to u tématu jsou, uvádí oddíl „Upřesnění rešerše (Krok 4)“ ve strategii.

Údaje, které by sloužily jen k aplikaci na konkrétní případ – jména, částky, obsah dokladů, spisové značky, konkrétní den konce lhůty, podpis, tón dopisu – nežádej. Uvede-li je uživatel sám, použij je k výběru pramenů; do přehledu pramenů je nepiš, patří jen do oddílu Stručně k otázce. Lhůty vyhledej a uveď jejich pravidlo (délka, počátek běhu, ustanovení). Ptá-li se uživatel přímo na konkrétní den nebo částku a údaje sám uvedl, výsledek spočítej a uveď pravidlo a předpoklady, ze kterých vychází.

### Krok 5: Rešerše a výstup rešerše

Proveď rešerši na zvolené úrovni (oddíly Rešerše přes nástroje konektoru, Úroveň rešerše, Citace právní opory) a výsledek podej podle Formátu výstupu. Hledej prameny k oběma stranám otázky: zmíní-li zadání výklad úřadu, protistrany nebo jiný názor (např. „správce daně tvrdí, že šlo o dar“), dohledej i prameny, o které se ten výklad může opírat (metodika úřadu, rozhodnutí, judikatura), a to i dokumenty platné v rozhodném období, které už byly zrušeny (`jen_platne` pak nepoužij). Výstup:

- uvádí prameny s citacemi ověřenými podle znění pramene (znění všech odstavců, které citaci podporují, platnost předpisu, spisová značka rozhodnutí),
- začíná **stručnou odpovědí na položenou otázku**: co z pramenů plyne, za jakých podmínek a na čem výsledek závisí, slovy srozumitelnými laikovi,
- obsahuje obecné poznámky k výkladu nalezených pramenů, jak by je uvedla odborná publikace,
- popisuje rozsah rešerše (úroveň, co se na ní neprověřovalo, použité dotazy, kritéria relevance, omezení úplnosti).

Návrh dokumentu není krokem postupu ani výchozím výstupem a sám ho nenabízej. Vznikne-li na výslovnou žádost uživatele, udělej nejdřív rešerši, návrh nahoře označ „NÁVRH – KE KONTROLE ADVOKÁTEM“ a uveď, proč ho má před použitím posoudit advokát, u daní daňový poradce (situace z Kroku 3, neověřené otázky). U `ifrs` platí postup a osnova v `ifrs.md` (oddíl 0).

## Formát výstupu

Platí pro všechny typy kromě `ifrs`; pro `ifrs` je samostatná osnova v `ifrs.md` (oddíl 0) a tento formát se u něj nepoužije ani nekombinuje.

```
## Rešerše: [téma]

[Jen je-li na místě (Krok 3): „Doporučení: k této věci se obraťte na advokáta / daňového poradce – [situace jednou větou].“]

**Stručně k otázce:** [co z nalezených pramenů plyne, v několika větách a srozumitelně laikovi; nejdřív přímá odpověď na položenou otázku (ano / ne / záleží na …), podmínky, na kterých závisí, a co ze zákona následuje, když se nic neudělá; ptá-li se uživatel na den nebo částku a uvedl údaje, i konkrétní den nebo orientační rozpětí]
[Co nesnese odklad: jen existuje-li krok, u kterého podle pramenů rozhoduje čas (odpor proti platebnímu rozkazu, oznámení neautorizované platby bance, námitky), s lhůtou a ustanovením]
[Co ověřit a doložit: skutečnosti, na kterých výsledek závisí a které z dotazu neplynou – nejvýš pět]

**Rozhodný den a znění:** [znění účinné k DD. MM. RRRR, nebo dnešní znění; novely ustanovení mezi rozhodným dnem a dneškem a přechodné ustanovení, podle kterého se znění použije]

### Právní opora (znění ověřeno v právní databázi)
- [Ověřeno je znění citovaných pramenů, ne správnost výkladu]
- [Citace předpisu a ustanovení] — Ověřeno v databázi Zdroj práva — [rozhodující věta nebo stručný obsah ustanovení] (datum znění uveď jen jednou)
- [Chystané změny relevantních předpisů z Legislativního procesu, nebo „žádné nenalezeny“]
- [Úroveň 2 a 3: důvodová zpráva ke klíčovým ustanovením (tisk, oddíl, documentId dz:…); u přečíslovaných paragrafů číslo v návrhu i ve Sbírce]
- [U energetiky: cenové výměry / cenová rozhodnutí ERÚ účinné k rozhodnému dni (označení, věstník, bod, documentId eru:…, odkaz na PDF); u ⚠ nejisté účinnosti to uveď]

### Přehled relevantní judikatury
- [Na úrovni 1 a 2 oddíl vynech a „Judikatura neprověřena (úroveň X)“ uveď v Rozsahu; na úrovni 2 u výjimek (a)–(c) z oddílu Úroveň rešerše rozhodnutí v jejich rozsahu s uvedením, co neprověřeno, a rozhodnutí citovaná v metodice, důvodové zprávě nebo rozhodnutí úřadu s označením „podle …, v databázi neověřeno“]
- [Všechna zahrnutá relevantní rozhodnutí: soud, datum, spisová značka, právní závěr; „Ověřeno v databázi Zdroj práva“]
- [Vysvětlení případných rozporů nebo vývoje judikatury]
- [Rozhodnutí posouzená jen podle právní věty nebo anotace; na požádání je přečtu celá v nové konverzaci]

### Metodika správních orgánů (nezávazná; na úrovni 1 oddíl vynech)
- [Dokumenty GFŘ, ÚOOÚ, EDPB a ERÚ: orgán, typ, označení, datum, platnost, relevantní závěr, documentId; u KV KDP jen „Stanovisko GFŘ“; pravomocná rozhodnutí ERÚ jako správní praxe (č. j., právní moc, documentId eru:…)]
- [Dokumenty dalších úřadů z `reserse_regulator` (ÚOHS, ČNB, FAÚ, MF, ČTÚ …, orgány EU – EBA, ESMA, ECB, Komise; u nich jazyk textu a u Q&A stav): úřad a řada, druh, označení, datum vydání, u rozhodnutí výsledek, právní moc a rozhodnutí o rozkladu, relevantní závěr, documentId reg:…; rozhodnutí jako správní praxe, ne precedent; co bylo přečteno celé a co jen podle názvu a ukázky]

### Rozhodovací praxe finančního arbitra (jen je-li použita)
- [Nálezy a rozhodnutí o námitkách: č. j., datum, výsledek podle výroku, skutek a závěr, documentId reg:…; arbitr je orgán mimosoudního řešení sporů, nález je soudně vykonatelný; Sbírka je výběr bez smírně vyřešených sporů]

### Rozhodovací praxe ADR (CAC, WIPO) (jen je-li použita)
- [Rozhodnutí ve sporech o doménová jména – nejsou soudní rozhodnutí a jiné senáty nezavazují: orgán, číslo věci, datum, doména, jazyk řízení, výsledek, rozhodující argument, documentId ciz:…; co bylo přečteno celé, v části a jen podle ukázky]

### Poznámky k výkladu
- [Obecné poznámky k nalezeným pramenům, jak by je uvedla odborná publikace: vztah ustanovení, ustálený výklad v judikatuře a metodice, rozpory a otevřené otázky]

### Rozsah a úplnost rešerše
- [Komentáře v databázi zatím nejsou (úroveň 2 a 3); odborné články jen jako výňatky s autorem, názvem a odkazem na zdroj]
- [Úroveň rešerše: 1 – předpis / 2 – předpis a výklad / 3 – důkladná; co se na ní neprověřovalo; byla-li zvolena nižší úroveň než doporučená, uveď to]
- [Ověření citací: počet ověřených nástrojem `reserse_overit` a počet ověřených přečtením v databázi; citace bez ověření vyjmenuj]
- [Použité dotazy, kritéria relevance, časové období, počet prověřených výsledků a případná omezení úplnosti; rozhodný den, nebo „znění k rozhodnému dni neověřeno“, nešel-li určit]

---
Zdroj práva je informační zdroj, ne právní služba ani daňové poradenství. Výstup sestavil AI asistent a může obsahovat chyby; před rozhodnutím se obraťte na advokáta, u daní na daňového poradce.
```

### Formát výstupu pro `ifrs`

Pro `ifrs` platí samostatná osnova v `ifrs.md`, oddíl 0 (Formát výstupu pro `ifrs`); obecný formát výše se u něj nepoužije ani nekombinuje.

## Poznámky

- Výstupem je rešerše pramenů, ne právní ani daňová rada; k posouzení konkrétní situace doporuč advokáta, u daní daňového poradce. Návrh dokumentu na výslovnou žádost viz Krok 5
- **Přihlašovací údaje** ke konektoru Zdroj práva zadává uživatel jen na přihlašovací stránce konektoru (e-mail a heslo). Agent o ně **nikdy nežádá, nepřijímá je a nepoužívá**
- **Jediný přístup k databázi je konektor** — neotevírej ji v prohlížeči a nehledej jiné cesty; chybu konektoru ohlas a nabídni pokračování s upozorněním
- **Osobní údaje:** do nástrojů nezadávej jména ani jiné osobní údaje – nástroje je nepotřebují (hledej podle předpisu, pojmu nebo spisové značky; výjimkou je jen jméno soudce nebo advokáta v parametrech `soudce` a `advokat`). Neprověřuj konkrétní osoby a nesestavuj jejich profily
- **Přesnost citací**: Každá citace paragrafu nebo rozhodnutí musí být přesná a dohledatelná v databázi — žádné halucinované citace. Předpis nebo rozhodnutí cituj přímo (číslo a ustanovení, soud a spisová značka). Ověřuj podle znění všech odstavců, ne podle nadpisu, a ověř i platnost předpisu. Pokud databáze ověření nedodá, označ citaci jako „NEOVĚŘENO — před použitím ověřte u zdroje“
- **Obsah třetích osob** (IFRS Foundation mimo Úřední věstník, OECD, odborné články) uváděj jen ve výňatcích, s autorem a odkazem na zdroj
- **Úroveň rešerše**: rozsah určuje úroveň zvolená nebo potvrzená uživatelem (oddíl Úroveň rešerše). Důkladná rešerše podle `uroven-3.md` platí na úrovni 3, u `subpoena` vždy, v mezích pravidla Objem odpovědí a denní strop. Ověření citací podle znění platí na každé úrovni

