---
name: zdroj-prava
description: "Česká právní a daňová rešerše s ověřenými citacemi a odpovědi na běžné právní a daňové dotazy ze schválených šablon, s kontrolou eskalace: přes konektor Zdroj práva dohledá v právní databázi platné znění předpisů ČR a EU, judikaturu, důvodové zprávy a metodiku úřadů. Použijte u žádostí subjektů údajů, litigation hold, právních dotazů dodavatelů, smluv o mlčenlivosti, předvolání a soudního doručení, pojistných událostí a daňových dotazů (daň z příjmů, DPH, daňový řád, odpočty, daňové výdaje, lhůty a sankce); dále u energetické regulace (ceny energií, cenová rozhodnutí a výměry, licence a sankce ERÚ), správní praxe úřadů (ÚOHS, ČNB, finanční arbitr, MF, ČTÚ), místních předpisů (obecně závazné vyhlášky a nařízení obcí a krajů), veřejných zakázek, platebních a finančních služeb (PSD2), újmy na zdraví a náhrady škody (pracovní úraz, bolestné) podle českého práva a účetních dotazů podle IFRS přijatých EU (znění pro účetní období, agendová rozhodnutí IFRS IC, ESMA)."
---

# /zdroj-prava -- Zdroj práva: právní rešerše a odpověď ze šablony

> Verze 5.2 (10. 12. 2026), veřejná verze pro chat, Cowork i Claude Code, pro právní, daňové a účetní (IFRS) dotazy, s volbou hloubky rešerše. Pracuje nad vlastní právní databází přes konektor **Zdroj práva** (nástroje `reserse_*`): předpisy ČR a EU včetně primárního práva a zrušených předpisů EU, judikatura ÚS, NS, NSS, nižších soudů a SDEU (i stanoviska generálních advokátů a rozhodnutí jen v angličtině či francouzštině), důvodové zprávy, metodika GFŘ, ÚOOÚ a ERÚ a orgánů EU – EDPB, Výbor pro DPH, sankce, Správní komise, EHSV, ECB, agentury EU (`reserse_metodika`), Energetický regulační věstník a rozhodnutí ERÚ (`reserse_eru`), stanoviska, metodiky, rozhodnutí a věstníky dalších úřadů včetně EBA, ESMA a Evropské komise v hospodářské soutěži (`reserse_regulator`), vyhlášky a nařízení obcí a krajů ze Sbírky ÚSC (`reserse_usc`) a IFRS přijaté EU pro účetní období s výňatky z obsahu IFRS Foundation, agendovými rozhodnutími IFRS IC a dokumenty ESMA (`reserse_ifrs`, podklady v `ifrs.md`). Komentáře ve zdroji zatím nejsou – úroveň 2 místo nich prochází metodiku a důvodové zprávy. Ke konektoru se uživatel přihlašuje e-mailem a heslem na přihlašovací stránce konektoru, nikdy v konverzaci – agent přihlašovací údaje nikdy nevidí. Co platí jen pro připojenou databázi (rozsah dat, documentId, adresy), je v souboru `zdroj.md`.

Vygeneruje odpověď na běžný právní nebo daňový dotaz pomocí nakonfigurovaných šablon. Odpověď přizpůsobí konkrétním detailům a zahrnuje spouštěče eskalace pro situace, ve kterých se šablonová odpověď používat nemá.

**Důležité**: Tento plugin pomáhá s právními a daňovými workflow, ale neposkytuje právní poradenství ve smyslu zákona č. 85/1996 Sb. o advokacii ani daňové poradenství ve smyslu zákona č. 523/1992 Sb., o daňovém poradenství a Komoře daňových poradců České republiky. Veškeré závěry ověřte u kvalifikovaného advokáta, u daňových otázek u daňového poradce. Generované odpovědi by měl před odesláním zkontrolovat kvalifikovaný právník (u daňových otázek právník nebo daňový poradce), zejména u regulované komunikace.

## Jak používat (pro uživatele)

Vyvolej skill s typem dotazu (např. `dsr`, `nda`, `subpoena`, `tax`): v nabídce „/“ je pod názvem `zdroj-prava`, v Claude Code jako `/zdroj-prava:zdroj-prava`. Stačí ale i popsat dotaz, skill se spustí sám. AI provede:

1. **Ověření připojení k právní databázi** přes konektor Zdroj práva (jednorázově na začátku konverzace) pro přístup k přesným zněním předpisů, judikatuře, důvodovým zprávám a metodice úřadů. Konektor musí být zapnutý: v chatu a v Cowork tlačítkem **+** → **Konektory**, v Claude Code se načte z účtu claude.ai a jeho stav ukáže příkaz `/mcp`. Nic dalšího se nezadává.
2. **Načtení odpovídající šablony** ze schválených šablon (složka `sablony/` tohoto skillu; veřejná verze vlastní šablony nemá).
3. **Kontrolu eskalačních triggerů** — pokud má dotaz prvky, které vyžadují individuální posouzení (nestandardní žádost, vysoká expozice), skill **nepoužije šablonu** a doporučí předat seniornímu právníkovi.
4. **Ověření právní opory v právní databázi v hloubce, kterou si zvolíte** — skill se zeptá na úroveň rešerše, pokud ji neuvedete v zadání: **1 – předpis** (přesná znění aplikovatelných paragrafů z platné Sbírky zákonů a chystané změny), **2 – předpis a výklad** (komentáře ve vlastní databázi zatím nejsou; místo nich metodika správních orgánů a důvodové zprávy), **3 – vyčerpávající** (navíc veškerá relevantní judikatura). U předvolání a soudního doručení je úroveň 3 povinná. Ověření citací podle znění a kontrola eskalace proběhnou vždy.
5. **Personalizaci šablony** — doplnění jmen, dat, konkrétních detailů a ověřených paragrafových citací.
6. **Návrh odpovědi připravený k revizi** kvalifikovaným právníkem před odesláním.
7. **Uložení pramenů** — pracujete-li ve složce se systémem dokumentů (Claude Code, Cowork), uloží použitá rozhodnutí, znění paragrafů a výpisky z komentářů do systému a v odpovědi je cituje přes jejich ID, např. (D0123, bod 15). Jinde se nic neukládá.

**Návod** (první nastavení, zadávání dotazů, ochrana údajů, řešení potíží): [README repozitáře pluginu](https://github.com/PCMidware/zdroj-prava#readme). Pro AI agenta: když se uživatel ptá, jak skill nastavit nebo používat nebo co umí, odpověz stručně a přidej tento odkaz. Do běžných odpovědí na právní a daňové dotazy ho nepřidávej.

> ⚙ Sekce s technickými detaily (nástroje konektoru, vyhledávací syntaxe) jsou ve zbytku skillu označené poznámkou „Pro AI agenta". Při čtení skillu jako uživatel je můžete přeskočit.

## Krok 0 — ověření připojení k právní databázi

Vlastní právní databáze připojená přes konektor **Zdroj práva** je **jediným autorizovaným zdrojem** právních informací pro tento skill. Konektor (vzdálený MCP server s nástroji `reserse_*`) ověřuje uživatele e-mailem a heslem na své přihlašovací stránce; **přihlašovací údaje ani klíče nikdo – uživatel ani agent – nezadává do konverzace a agent je nikdy nevidí.**

1. **Jednorázově na začátku konverzace** zavolej `reserse_stav`.
   - Výstup „Připojení funguje. Zdroj: vlastní právní databáze …“ → pokračuj. Výstup uvádí i rozsah dat (předpisy, judikatura, metodika) – co v něm chybí, uveď v Rozsahu rešerše.
   - Nástroje `reserse_*` nevidíš → nejdřív je vyhledej. Kde je nástrojů hodně, načítají se nástroje konektorů až po vyhledání (hledání nástrojů, dotaz „reserse“). Název může mít podle prostředí předponu, např. `mcp__…__reserse_stav`; rozhoduje koncovka `reserse_*`.
   - Nástroje nenajdeš ani vyhledáním → konektor není zapnutý. Požádej uživatele, ať ho zapne: v chatu a v Cowork tlačítkem **+** → **Konektory** → *Zdroj práva*, v Claude Code ať příkazem `/mcp` zkontroluje, že je konektor připojený. Pokud konektor v seznamu vůbec není, ať si ho přidá jako vlastní konektor (v claude.ai *Nastavení → Konektory → Přidat vlastní konektor*, název Zdroj práva, adresa `https://mcp.zdrojprava.cz/mcp`) a přihlásí se e-mailem a heslem, které dostal od provozovatele. Přidej odkaz na návod: [README repozitáře pluginu](https://github.com/PCMidware/zdroj-prava#readme).
   - Výstup `CHYBA: …` → zopakuj `reserse_stav` jednou. Když chyba trvá, sděl ji uživateli doslova a nabídni pokračování za chvíli (databáze se mohla zrovna aktualizovat).
2. Tento krok přeskoč, pokud už `reserse_stav` v této konverzaci vrátil `OK`.
3. **Přečti `zdroj.md`** (znalostní mapa vlastní databáze: rozsah dat, documentId, specifika nástrojů). Použij ho, jen když zdroj v jeho záhlaví odpovídá názvu zdroje z `reserse_stav`. Jinak ho nepoužívej, řiď se jen výstupy nástrojů a v odpovědi uveď, že znalostní mapa pro připojený zdroj chybí.
4. Když připojení nefunguje, informuj uživatele hláškou: *„Nepodařilo se připojit k právní databázi. Mohu pokračovat, ale citace zákonných ustanovení nebudou nezávisle ověřeny — doporučuji kontrolu právníkem před odesláním."* Zeptej se, zda chce (a) zkusit to znovu později, (b) pokračovat bez ověřených citací s jasně označeným disclaimerem v návrhu, nebo (c) přerušit.

> ⚙ **Pro AI agenta — přihlašovací údaje**: o přihlašovací údaje k právní databázi **nikdy nežádej a nikdy je nepřijímej**. Pokud je uživatel sám nabídne nebo vloží do konverzace, nepoužívej je, upozorni ho, ať je nesdílí, a odkaž ho na správce. Právní databázi neotevírej v prohlížeči a nepřihlašuj se do ní – jedinou cestou je konektor.

## Rešerše přes nástroje konektoru Zdroj práva (Pro AI agenta)

Výstupem nástrojů je čistý text s URL zdroje – nízká spotřeba tokenů, žádný prohlížeč.

| Účel | Nástroj a parametry | Poznámka |
|---|---|---|
| Přesný paragraf předpisu | `reserse_paragraf` – `query: "89/2012 §1730"` | Nejrychlejší cesta; vrátí plné znění paragrafu v účinné verzi + URL. Funguje i pro paragrafy s písmenem (`99/1963 §78a`). U zrušeného předpisu začíná výstup upozorněním „⚠ ZRUŠENÝ PŘEDPIS“; takový text necituj jako platné právo. S `datum` (RRRR-MM-DD) vrátí znění účinné k danému dni – minulé i budoucí (schválená novela); kdy ho použít, viz Rozhodný den a znění k datu. Řádek „znění účinné od … do …“ ve výstupu ukazuje, které znění se vrátilo. Řádek „Nadpis skupiny paragrafů: …“ je nadpis nad více paragrafy, ne nadpis citovaného paragrafu. |
| Článek nařízení EU | `reserse_eu` – `act: "GDPR"`, `article: "15"` | Vyřízne konkrétní článek přímo z dokumentu. Primární právo zkratkou `"SEU"`, `"SFEU"`, `"Listina EU"` (Listina základních práv EU; samotné „Listina“ je česká Listina 2/1993). Předpis zkratkou (GDPR, DSA, NIS2, AI Act, eIDAS, DORA, PSD2, MiFID II, MiFIR, CRR, CRD, EMIR, MAR, SEPA, Solventnost II, IDD, UCITS, AIFMD, AMLD5, CCD, CCD2, UCPD …), číslem (`"2015/2366"`) nebo CELEX; seznam zkratek a další parametry v `zdroj.md`. S `datum` (RRRR-MM-DD) znění článku k danému dni z historických i budoucích konsolidovaných znění; výstup upozorní, zda se článek v dalším znění mění. Zrušený předpis (např. směrnice 95/46/ES, Brusel I) vrátí poslední znění s „⚠ ZRUŠENÝ PŘEDPIS (… zrušen předpisem …)“ – pro dnešní stav cituj nástupce. Celé znění: `reserse_dokument` s `eu:02006L0112-20240101` nebo `eu:<CELEX>` a `datum`. |
| Judikatura, metodika a další k ustanovení | `reserse_souvisejici` – `query: "89/2012 §1730"` (přehled), pak `druh: "judikatura"`, `"metodika"`, `"eru"`, `"regulatori"`, `"usc"`, `"duvodove_zpravy"`, `"novely"` nebo `"legislativni_proces"` | Přehled oddílů s počty a úplné seznamy po stránkách (`page`). Judikatura = rozhodnutí s vazbou na ustanovení: nejdřív **podle soudu** (soud ho uvádí mezi dotčenými předpisy), pak **podle textu** (citace s označením předpisu v textu rozhodnutí, „Vazba: podle textu“, s ukázkou z textu), na konci vazby soudu označené „⚠ nejistá“ (paragraf v textu není); hlavička uvádí počty obou druhů. S `druh: "judikatura"` lze zúžit `soud`, `od`, `do`, `jen_publikovana` (jako u fulltextu; jinde chyba). Citace bez určení předpisu se nepřiřazují – vždy doplň fulltextem (řádek Fulltext judikatury). U článku předpisu EU `druh: "sdeu"` = rozhodnutí SDEU, která článek vykládají nebo citují (strojově z textu). `eru` = akty Energetického regulačního věstníku a pravomocná rozhodnutí ERÚ, které ustanovení uvádějí (vazby určené strojově, orientačně; u energetického zákona např. § 91a – sankce, § 19a – regulace cen). `regulatori` = stanoviska, metodiky, rozhodnutí a věstníky dalších úřadů, které ustanovení citují (strojově, orientačně; i u článku EU). `usc` = vyhlášky a nařízení obcí a krajů ze Sbírky ÚSC k ustanovení: nejdřív ty s ustanovením v zákonném zmocnění, pak ty, které ho jen citují v úvodní větě (přehled uvádí obojí počty); s `druh: "usc"` lze zúžit parametry `vydavatel` (`"Brno"`, `"Středočeský kraj"`), `ico`, `kraj` (`"Jihomoravský kraj"`) a `platne_k` (RRRR-MM-DD, jen předpisy účinné k tomuto dni) – výstup je pak jako `reserse_usc` s `predpis`; bez `druh: "usc"` tyto parametry vrátí chybu. U předpisů EU funguje i článek směrnice (`"2015/2366 čl. 74"`, `"PSD2 čl. 72"`). Komentáře, články, knihy a vzory ve zdroji zatím nejsou (oddíl vrací chybu „zatím nejsou“). |
| Chystané změny předpisu | `reserse_souvisejici` – `query: "89/2012 §1730"`, `druh: "legislativni_proces"` | Schválené novely paragrafu s budoucí účinností a návrhy ve Sněmovně s fází projednávání. Návrhy jsou uvedené podle **celého předpisu**: zda mění právě dané ustanovení, ověř v důvodové zprávě návrhu (`reserse_dokument` s `dz:<tisk>/<období>` z výstupu; oddíl k paragrafu najde `druh: "duvodove_zpravy"`). Paragrafové znění návrhu ve zdroji není. |
| Fulltext judikatury | `reserse_hledat` – `query: "ochrana osobnosti"`, `judikatura: true` | Vrátí celkový počet rozhodnutí a u každého označení, právní větu nebo ukázku a `documentId`. Bez `judikatura` hledá v předpisech. Slova se hledají ve všech tvarech, přesná fráze v uvozovkách, `slovo*` podle začátku, `OR` i mezi frázemi. Nepovinné zúžení: `soud` (`"ÚS"`, `"NS"`, `"NSS"`, `"KS"`, `"VS"`, `"OS"`, i více oddělených čárkou), `od` a `do` (datum rozhodnutí RRRR-MM-DD), `jen_publikovana: true` (jen Sbírka nebo právní věta). Výstup uvede použité filtry. Na úrovni 3 filtry používej k cílení dalších dotazů, ne místo úplného průchodu; zúžený rozsah uveď v Rozsahu rešerše. **Paragraf v judikatuře:** `"§ 2051 o. z."`, `"§ 128 o. s. ř."`, `"§ 72 zákona č. 235/2004 Sb."`, `"čl. 36 Listiny"` najde rozhodnutí s vazbou na paragraf (podle soudu nebo citace v textu), ne spisové značky se stejným číslem; lze kombinovat se slovy (`"§ 2051 o. z." mlčenlivost`), ne přes `OR`; holé `"§ 2959"` najde paragraf kteréhokoli předpisu – vždy uveď předpis. **Nižší soudy** (`"OS"`, `"KS"`, `"VS"`; okresní, krajské a vrchní soudy z rozhodnuti.justice.cz, zveřejněné od 2020, asi 616 tis.): ve fulltextu je jen záhlaví (předmět řízení, hesla, téma), slova z odůvodnění nenajdeš – `"§ N o. z."` se slovy vrátí jen rozhodnutí se slovem v záhlaví; k ustanovení proto `"§ N …"` bez slov nebo `reserse_souvisejici`. Rozhodnutí bez ECLI mají ve výsledcích chybně `documentId: jud:0` – otevři je podle č. j. z výsledku (`reserse_dokument` s `"10 C 73/2020-127"`). **SDEU:** `soud: "SDEU"` vrátí jen rozhodnutí Soudního dvora a Tribunálu; bez filtru soudu je na první stránce navíc oddíl s nejlepšími rozhodnutími SDEU. **SDEU jen anglicky či francouzsky** (asi 23 tis. rozhodnutí a stanovisek, která česky nevyšla – hlavně starší věci, Tribunál a služební spory): `jazyk: "en"` nebo `"fr"` s dotazem v tom jazyce (angličtina i v jiných tvarech); výstup je označí „[text jen anglicky, české znění neexistuje]“ – cituj v originále, překlad označ jako vlastní. **Cizojazyčné a mezinárodní zdroje** jen samostatně (bez soudů ČR): `soud: "CAC"`, `"WIPO"` (spory o doménová jména .eu, oboje `"domény"`, nejsou soudní rozhodnutí), `"EUAA"` (anglické abstrakty azylových rozhodnutí soudů států, ESLP a SDEU), `"ESLP"`, `"OSN"`, `"EVSP"` (neoficiální české překlady a anotace z mezisoudy.cz, až budou nahrané); u CAC a WIPO lze `jazyk` (jazyk řízení). V předpisech jsou novely označené „[novela]“ a řadí se za měněné předpisy (u článku novely je uvedeno zařazení) – pro platné znění cituj měněný předpis, novelu jen kvůli přechodným ustanovením nebo účinnosti. | Slovo s diakritikou hledá jen tvary se stejnou diakritikou kořene (`dárek` nenajde `Darek`, `výpověď` nenajde `vypovědět`); slovo bez diakritiky hledá volněji – pro úplnost na úrovni 3 přidej i příbuzné tvary přes `OR` (`výpověď OR vypovědět`). **Paragraf v dotazu** zadávej s označením předpisu: `"§ 1752 o. z."`, `"§ 128 o. s. ř."`, `"§ 1999 zákona č. 89/2012 Sb."`, `"§ 11 zákona o zpracování osobních údajů"` (s diakritikou i bez ní; „obč. zák.“ u § nad 880 = zákon č. 89/2012 Sb., do § 880 starý zákoník č. 40/1964 Sb.). Nerozpozná-li nástroj předpis, výstup to označí ⚠ a hledá paragraf kteréhokoli předpisu – dotaz pak oprav.
| Další stránka výsledků | `reserse_hledat` – stejný dotaz s `page: 2`, `3`, … | Podle celkového počtu záznamů posuď, zda lze úplnost potvrdit (bod 9 vyčerpávající kontroly). |
| Plný text dokumentu | `reserse_dokument` – `document_id`, `offset`, `max_chars` (až 50 000), `hledat` (výraz uvnitř dokumentu) | Rozhodnutí (`jud:…`, text ze zdroje soudu; ECLI, číslo z výsledků nebo spisová značka, např. `jud:31 Cdo 2273/2022`, `jud:IV. ÚS 1635/24`; spisová značka, č. j. a ECLI fungují i bez `jud:`; má-li spisová značka více rozhodnutí, výstup je vypíše s documentId – u nižších soudů má stejnou spisovou značku často více soudů, zadávej proto ECLI nebo celé č. j. `14 C 111/2024-63`; celé texty rozhodnutí nižších soudů jsou v úložišti, i když se ve fulltextu prohledává jen záhlaví), předpis nebo jeho část (`cast:…`, `predpis:…`), předpis či rozsudek EU (`eu:<CELEX>` nebo číslo věci `eu:C-154/20`), důvodová zpráva (`dz:…`), metodika (`met:…`), akt věstníku nebo rozhodnutí ERÚ (`eru:…`), dokument regulátora (`reg:…`), předpis nebo akt ze Sbírky ÚSC (`usc:…`; s nepovinným `datum` RRRR-MM-DD **znění ke dni**: text předpisu a za ním texty jeho změn účinných do toho dne v pořadí účinnosti, s řetězcem změn, pozdějšími změnami a upozorněním na zrušení – změny nejsou zapracované do textu, pozdější má přednost; jiné `document_id` s `datum` vrací chybu). Předpisy bez konsolidovaného znění (sdělení, oznámení, usnesení, nálezy ÚS, mezinárodní smlouvy) jsou ve vyhlášeném znění, často bez paragrafů – celý text přes `predpis:…` (např. `predpis:1/2019 Sb. m. s.`). **Právní větu, hesla a téma necituj jako text rozhodnutí** – připojuje je soud nebo redakce Sbírky. Dlouhé dokumenty se vracejí po částech – pokračuj s `offset` uvedeným na konci výstupu, dokud nepřečteš vše potřebné. **Hledání v dokumentu:** nepovinný `hledat` (do 200 znaků) vrátí místo textu nejvýš 20 výskytů výrazu, každý s `offset` (začátek odstavce), nadpisem, pod kterým leží („Čl. LXXIII“, „§ 1b“), a ukázkou; slova ve všech tvarech (všechna v okně 40 slov), `"fráze"` doslova, `slovo*` podle začátku, `OR` mezi alternativami (např. `"zrušuje se"`, `"přechodná ustanovení"`, `"\"funkční celek\""`). S `offset` hledá od tohoto znaku dál; další výskyty výstup nabídne. Pak čti stejný `document_id` s nalezeným `offset` **bez** `hledat`. Funguje pro všechny druhy `document_id`. |
| Metodika správních orgánů | `reserse_metodika` – `predpis: "235/2004 §72"` nebo `"GDPR čl. 6"`, `query`, `zdroj` (`"gfr"`, `"uoou"`, `"eru"`, `"edpb"`, `"vatcom"`, `"sankce"`, `"spravni-komise"`, `"ehsv"`, `"ecb"`, `"komise-hs"`), `typ`, `jen_platne` | Pokyny, informace a příspěvky KV KDP Generálního finančního ředitelství; rozhodnutí, kontroly, metodiky a stanoviska ÚOOÚ a dokumenty EDPB; výkladová stanoviska, důležitá sdělení, metodiky a zásady cenové regulace a časté dotazy ERÚ (typy `stanovisko`, `sdeleni`, `metodika`, `zasady`, `faq`; `jen_platne` vyřadí zrušené a neaktuální pokyny GFŘ, informace a metodiku GFŘ zrušenou podle zrušovacího ustanovení – odvozeno strojově – a neplatná stanoviska ERÚ). Fulltext a/nebo dokumenty k předpisu, s platností a `documentId` (`met:…`) pro `reserse_dokument`. **Agentury EU** (databáze cizojazyčných dokumentů, texty převážně anglicky – dotaz anglicky, `documentId` `ciz:…`): `zdroj: "ela"` (Evropský orgán pro pracovní záležitosti – nehlášená práce, vysílání pracovníků), `"eu-osha"` (BOZP, část česky), `"berec"` (stanoviska a pokyny k elektronickým komunikacím, síťová neutralita), `"cis"` (pokyny CIS k rámcové směrnici o vodě 2000/60/ES); `predpis` jen celý předpis EU („směrnice 2000/60“). Metodika není závazná; zrušený pokyn necituj jako platný. K paragrafu i přes `reserse_souvisejici` s `druh: "metodika"`. Orgány EU (převážně anglicky, nezávazné): **EDPB** (`zdroj: "edpb"`; typy `pokyny`, `doporuceni`, `stanovisko-cl64`, `zavazne-rozhodnuti` podle čl. 65, `rozhodnuti-cl60` – konečná rozhodnutí dozorových úřadů v přeshraničních případech, váží jen účastníky), **Výbor pro DPH** (`zdroj: "vatcom"`, `predpis: "2006/112 čl. 135"`; pokyny jsou jen názor poradního výboru – cituj s touto výhradou), **FAQ Komise k sankcím** (`zdroj: "sankce"`, nařízení 833/2014, 269/2014) a **Správní komise** (`zdroj: "spravni-komise"`, koordinace sociálního zabezpečení, nařízení 883/2004 a 987/2009; od 10. 12. 2026 i česky rozhodnutí a doporučení Správní komise z Úředního věstníku, `typ: "rozhodnuti-sk"`, `"doporuceni"`). Anglický text cituj v originále s vlastním českým shrnutím. **Česky z Úředního věstníku** (od 10. 12. 2026, nezávazné): stanoviska **EHSV** (`zdroj: "ehsv"`) a **ECB** (`"ecb"`; `typ: "stanovisko-cr"` = stanoviska k návrhům českých zákonů, např. `predpis: "6/1993"`) – legislativní historie předpisu EU nebo zákona, a česká **shrnutí rozhodnutí Komise v hospodářské soutěži** (`"komise-hs"`; úplná rozhodnutí v `reserse_regulator`). Dokument z Úředního věstníku otevře i `reserse_dokument` s `eu:<CELEX>`. |
| Energetický regulační věstník a rozhodnutí ERÚ | `reserse_eru` – `query`, `druh` (`"cenovy_vymer"`, `"cenove_rozhodnuti"`, `"rozhodnuti"`, `"prestupky"`…), `odvetvi` (`"elektřina"`, `"plyn"`, `"teplo"`, `"POZE"`), `rok`, `cislo` (`"cenový výměr 12/2026"`, `"CR 4/2014"`, sp. zn. `"09434/2025-ERU"`), `platne_k` (RRRR-MM-DD), `page`, `limit` | Cenová rozhodnutí (do 2024) a cenové výměry (od 2025) ERÚ, rozhodnutí podle nařízení 2017/460, zprávy; pravomocná rozhodnutí ERÚ od 2011 (hlavně sankční: účastník, IČO, sp. zn., č. j., instance, právní moc). Bez `query` a filtrů přehled počtů. `platne_k` vrátí akty účinné k rozhodnému dni; konec účinnosti je jen odvozený (zrušení, nástupnický akt, zák. č. 265/2024 Sb.; ⚠ u nejistých): cenová rozhodnutí vydaná před 2025 končí nejpozději 31. 12. 2025, u starých neplatných aktů je to jen horní mez s poznámkou a ⚠ na konci výpisu; ⚠ nese i starší akt, když je k témuž dni účinný pozdější akt se stejným předmětem (např. POZE) – ověř, zda starší akt k tomu dni ještě platil. Změnový akt čti se změněným. Čísla z tabulek jsou z převodu PDF (víceřádková záhlaví bývají rozsypaná): PDF sám neotevíráš – v odpovědi u cen a čísel uveď odkaz na PDF z výstupu a výhradu, že je před použitím je třeba porovnat s PDF. Plný text `reserse_dokument` s `eru:…`. |
| Stanoviska, metodiky, rozhodnutí a věstníky dalších úřadů | `reserse_regulator` – `query`, `zdroj` (`"uohs"`, `"cnb"`, `"finarbitr"`, `"fau"`, `"celni"`, `"mf"`, `"ctu"`, `"mzd"`, `"mv"`, `"msp"`, `"cuzk"`, `"nukib"`, `"mpsv"`, `"mmr"`, `"mzp"`, `"md"`, `"msmt"`, `"mze"`, `"upv"`, `"sukl"` (Věstník SÚKL, řízení o ceně a úhradě jen s údaji bez textu), `"mpo"` (výběr stanovisek); orgány EU `"eba"`, `"esma"`, `"ecb"` (bankovní dohled), `"komise-hs"` (Komise – hospodářská soutěž a veřejná podpora), `"dma"`; i zkratkou či názvem, více čárkou), `kategorie` (`"rozhodnuti"`, `"metodika"`, `"vestnik"`, `"qa"` – otázky a odpovědi EBA a ESMA, `"pripad"` – karty případů Komise jen s údaji o řízení, bez textu; zobrazí se jen s touto kategorií nebo s `cislo`), `druh` (`"stanovisko"`, `"benchmark"`, `"instrukce"`…), `predpis` (`"143/2001 §3"`, `"134/2016"`, `"2015/849 čl. 13"`, `"směrnice 2015/2366 čl. 74"`, `"32015L2366 čl. 74"`, `"PSD2 čl. 74"`, `"GDPR čl. 6"`, `"CRR čl. 92"`, `"MiFID II čl. 24"`, `"SFEU čl. 101"`, `"nařízení 1/2003 čl. 7"`, `"DMA čl. 6"`; neznámý předpis vrací chybu), `cislo` (č. j., sp. zn., ev. č. nebo částka: `"ÚOHS-S0123/2024"`, `"S0635/2021/VZ"`, `"R0199/2021"`, `"21416/2022/161"`, `"FA/SR/PS/2337/2022"`, `"Věstník ČNB 12/2020"`, `"Finanční zpravodaj 5/2019"`, u ÚPV `"O-560501"`, `"PV 2003-2327"`, u Komise číslo případu `"AT.39563"`, `"M.9014"`, `"SA.13630"`, `"DMA.100015"`, u EBA a ESMA číslo Q&A `"2019_4669"`, `"ESMA_QA_1870"`), `od`, `do` (u ÚOHS datum vydání), `oblast` (ÚOHS a Komise: `"vz"` veřejné zakázky, `"hs"` hospodářská soutěž – dohody, zneužití dominance, spojování, `"vp"` veřejná podpora, `"vts"` významná tržní síla, `"doprava"` přístup k dopravní infrastruktuře, u Komise `"hs"` antitrust a fúze, `"vp"` veřejná podpora, `"fs"` zahraniční subvence, `"dma"`; více čárkou), `vysledek` (`"vyhoveno"`, `"castecne_vyhoveno"`, `"zamitnuto"`, `"zastaveno"`, `"odmitnuto"`, `"pokuta"`, `"napravne_opatreni"`, `"povoleno"`, `"potvrzeno"`, `"zruseno"`, `"zmeneno"`, `"smir"`, u Q&A EBA a ESMA `"zodpovezeno"` a `"zamitnuto"` (zamítnutá otázka – orgán věcně neodpověděl); více čárkou = nebo; u finančního arbitra podle výroku dokumentu, u ÚOHS podle výroku na webu), `instance` (ÚOHS: `"1"` I. stupeň, `"2"` II. stupeň – rozhodnutí předsedy o rozkladu), `page`, `limit` (nejvýš 25, vyšší se ořízne s upozorněním) | ÚOHS (sbírky rozhodnutí), ČNB (stanoviska a odpovědi, dohledová sdělení a benchmarky, pravomocná rozhodnutí, Věstník ČNB), finanční arbitr (nálezy s institucí, výsledkem a klíčovými slovy), FAÚ, Celní správa, MF (Finanční zpravodaj, Cenový věstník, stanoviska k cenám), ČTÚ (Telekomunikační a Poštovní věstník), MZd, MV (Věstník vlády pro kraje a obce), MSp (Sbírka instrukcí a sdělení), ČÚZK, NÚKIB, MPSV, MMR (portál o veřejných zakázkách), věstníky MŽP, MD, MŠMT a MZe a ÚPV (databáze správních a soudních rozhodnutí: rozhodnutí I. stupně, předsedy ÚPV o rozkladu, soudů ČR a Soudního dvora EU ve věcech ochranných známek, patentů, užitných a průmyslových vzorů); orgány EU (od 10. 12. 2026, **převážně anglicky** – hledej i anglickými výrazy): EBA (Single Rulebook Q&A s předpisem, článkem a stavem, obecné pokyny, stanoviska, doporučení), ESMA (Q&A, pokyny a doporučení, stanoviska, rozhodnutí), bankovní dohled ECB (příručky a dopisy bankám, nezávazné, ČR mimo SSM), Evropská komise – rozhodnutí v antitrustu a kartelech (všechna), fúzích (2. fáze, s podmínkami, pokuty), veřejné podpoře (formální rozhodnutí a všechny případy ČR) a zahraničních subvencích, karty všech případů z otevřených dat Komise (asi 74 tis.; podniky, členské státy, právní základ, seznam rozhodnutí) a rozhodnutí podle DMA. Bez `query`, `predpis` a `cislo` i filtrů přehled počtů, jen s filtry seznam od nejnovějšího. Výstup: úřad a řada, druh, označení, název, datum, u rozhodnutí účastník, instance, výsledek, právní moc a související rozhodnutí; u ÚOHS „vydáno …“ (datum vydání z textu), „právní moc …“, účastníci, instance, výrok, oblast a související rozhodnutí (o rozkladu); u finančního arbitra výsledek podle výroku dokumentu a zvlášť „podle webu arbitra (celé řízení): …“; `documentId` `reg:…`. S `predpis` nese dokument, který se týká hlavně jiného (často dřívějšího) předpisu a ten z dotazu jen zmiňuje, poznámku „převážně k … (předpis z dotazu jen cituje)“, např. u ZZVZ „převážně k 137/2006 Sb.“ – takové rozhodnutí označ jako rozhodnutí podle dřívějšího zákona; dokumenty MMR k zák. č. 137/2006 Sb. mají ⚠ v platnosti. Vazby na paragrafy jsou strojové (i když úplnější než dřív) – vždy přidej fulltext. Metodiky nejsou závazné, rozhodnutí jsou správní praxe; věstníky jsou zčásti po celých částkách (předpis hledej v textu částky). GFŘ a ÚOOÚ jsou dál v `reserse_metodika`, ERÚ v `reserse_eru`; EDPB a Výbor pro DPH v `reserse_metodika`, rozhodnutí ESMA k IFRS (EECS) a ECEP v `reserse_ifrs` (pokyny a Q&A ESMA k APM jsou v obou, s poznámkou). U orgánů EU výpis uvádí jazyk textu, u Q&A stav (konečná odpověď, zamítnutá, archivovaná) a u Komise podniky. K paragrafu i `reserse_souvisejici` s `druh: "regulatori"`, k článku předpisu EU stejně (`"CRR čl. 92"`, `"SFEU čl. 101"`, `"DMA čl. 3"`). |
| Místní předpisy obcí a krajů | `reserse_usc` – `query` (`"noční klid"`, `"poplatek ze psů"`), `vydavatel` (`"Brno"`, `"Dlouhá Lhota"`, `"Středočeský kraj"`, `"Krajská veterinární správa pro Jihomoravský kraj"`), `ico`, `kraj`, `druh` (`"obecně závazná vyhláška"`, `"nařízení"`, `"akt"`), `predpis` (zmocnění: `"128/2000 §10"`, `"565/1990 §14"`), `platne_k` (RRRR-MM-DD), `od`, `do` (vyhlášení), `page`, `limit` | Sbírka právních předpisů ÚSC (od 2022, s vloženými staršími předpisy): obecně závazné vyhlášky a nařízení obcí a krajů, nařízení SVS, ÚKZÚZ a AOPK ČR, zveřejňované akty (pozastavení účinnosti MV, nálezy ÚS). Vydavatel se hledá bez ohledu na velikost písmen a diakritiku; u obcí se stejným názvem rozliš IČO nebo kraj (výstup je uvádí). `platne_k` vrátí předpisy účinné k rozhodnému dni podle Sbírky; den po stavu dat nese upozornění, že pozdější předpisy v datech nejsou. Změnovou vyhlášku čti s měněnou: výstup uvádí vazby mění, ruší, změněn (všechny změnové předpisy) a zrušen, odvozené vazby s hvězdičkou; úplná znění obce do Sbírky nevkládají – **znění ke dni** složí `reserse_dokument` s `usc:…` a `datum` (základní text a změny účinné do toho dne v pořadí účinnosti; v dlouhém složeném znění hledej `hledat`). S `predpis` nejdřív předpisy s ustanovením v zákonném zmocnění; u položky je „zákonné zmocnění: …“, nebo „jen citace v úvodní větě (ne zmocnění)“. Tabulky příloh jsou řádky „a | b“ (skeny bez úprav). `limit` nad 25 se ořízne. `documentId` `usc:SPP…`, odkaz do Sbírky. K paragrafu i `reserse_souvisejici` s `druh: "usc"`. |
| IFRS (mezinárodní účetní standardy přijaté EU) | `reserse_ifrs` – `standard` (`"IFRS 16"`, `"IAS 12"`, `"IFRIC 23"`, `"SIC 29"`, `"Koncepční rámec"`, `"PS 2"`), `odstavec` (`"18"`, `"B34"`, `"5.5.17"`, rozsah `"B34–B41"`, výčet `"18, 19"`, `"A"` = definice, `"definice: doba trvání leasingu"`; u příkladů `"příklad 13"`, `"IE13"`, `"příklad II-1"`, `"Note 2"`), `obdobi` (začátek účetního období RRRR-MM-DD), `jazyk` (`"cs"`, `"en"`, `"obe"`), `query`, `zdroj` (`"eu"`, `"ifrs"`, `"esma"`, `"vse"`), `druh` (`"zaver"`, `"priklady"`, `"pokyny"`, `"standard_iasb"`, `"agendove_rozhodnuti"`, `"esma"`, `"materialy"` = PIR, TRG, shrnutí projektů a návrhy novel) | Se `standard` a `odstavec`: **závazný text přijatý EU** (EUR-Lex, česky i anglicky) ze znění pro účetní období – vybírá podle účinnosti novel z čl. 2 pozměňujících nařízení, ne podle data konsolidace; upozorní na novelu mimo konsolidaci (připojí text z pozměňujícího nařízení), na znění s dosud nepovinnou novelou, na zrušený nebo dosud neúčinný standard (IAS 1 × IFRS 18 od 2027), na neúplné znění 2022 a u odstavců se známým rozdílem na odchylku českého znění od anglického („⚠ České znění se liší …“). Dále stav přijetí v EU (EFRAG), odkazy [Refer] na Basis for Conclusions, příklady a pokyny, **agendová rozhodnutí IFRS IC** k odstavci (zdroj vazby „anotace IFRS Foundation“, „citace v textu rozhodnutí“, „odvozeno“) a **rozhodnutí ESMA (EECS)**, vše s `documentId`. `druh: "zaver"` (`"priklady"`, `"pokyny"`, `"standard_iasb"`) s odstavcem (`"BC156"`, `"BC152–BC159"`) vrátí **výňatek z licencovaného obsahu IFRS Foundation – nejvýš 3 000 znaků na volání**, bez čtení po částech; další pasáže `reserse_dokument` s `hledat` nebo `ifrs:<klíč>#<odstavec>`. `query` = fulltext ve všem IFRS (česky podle tvarů, anglicky podle kořene). K odstavci také `reserse_souvisejici` (`query: "IFRS 16 odst. 18"`, `obdobi`, `druh` `"agendove_rozhodnuti"`, `"esma"`, `"zaver"`, `"priklady"`, `"pokyny"`, `"materialy"`); agendová rozhodnutí jsou sloučená po stupních (nahoře poslední stupeň). `hledat` v dokumentech IFRS Foundation i ESMA umí `"fráze"` a `OR` mezi alternativami. Postup v kategorii 12 (IFRS). |
| Ověření připojení | `reserse_stav` | |
| Změny ve Sbírce zákonů | `reserse_sbirka` – `od`, `do` (RRRR-MM-DD, bez nich posledních 30 dní), `page`, `max_items` | Monitor Sbírky za období ve čtyřech oddílech: vyšlo ve Sbírce, nabývá účinnosti, pozbývá účinnosti, novelizované. U každé položky číslo ve Sbírce, název, data s popisky a `documentId`. Slouží k revizi skillu (viz Údržba). Když nástroj chybí nebo vrátí chybu, uveď to jako omezení (vlastní databáze nemá webové rozhraní). |

**Zásady úsporné rešerše:**

- Znáš-li přesný paragraf (viz Předem definované strategie níže), začni voláním `reserse_paragraf`, ne fulltextem. Čti ale všechny odstavce a u klíčových ustanovení i sousední paragrafy (viz Kontrola před odesláním).
- Výstupy jsou už čistý text; další zpracování HTML není potřeba.
- Stejné dotazy server krátkodobě pamatuje – opakované volání je rychlé, ale zbytečně je neopakuj.
- Každé volání stojí čas a kontext. Nerozkládej proto rešerši do zbytečných volání:
  - dlouhé dokumenty čti po větších částech (`max_chars` až 50 000); hledáš-li v nich jen určité místo (paragraf nebo článek novely, bod cenového výměru, výrok nebo pasáž rozhodnutí, oddíl důvodové zprávy bez zvláštní části, přechodná a zrušovací ustanovení), najdi ho nejdřív `reserse_dokument` s `hledat` (např. `"§ 18"`, `"přechodná ustanovení"`, `"zrušuje se"`, `"\"hrubá nedbalost\""`) a pak čti od nalezeného `offset` bez `hledat`. Plné texty, které je podle zvolené úrovně třeba přečíst celé (bod 4 vyčerpávající kontroly), čti celé,
  - `reserse_stav` volej jen jednou na začátku konverzace,
  - neopakuj stejné dotazy.
- To platí pro dohledání zdroje, nikoli pro rozsah rešerše — rozsah určuje zvolená úroveň (oddíl Úroveň rešerše) a na úrovni 3 pravidlo vyčerpávající rešerše níže, které má přednost.

**Nedostupný server:** když nástroj vrátí `CHYBA` „Server právních rešerší je dočasně nedostupný…“ (např. během nahrávání dat), **nezkoušej** volání hned opakovat a postupuj takto:
1. Řekni uživateli, že server je teď vytížený a které části rešerše zatím chybí.
2. Nabídni pokračování za chvíli, zpravidla za minutu, nebo za dobu uvedenou v hlášce.
3. Až uživatel souhlasí, navaž přesně tam, kde rešerše skončila; už stažené výsledky neopakuj.
4. Rešerši nevydávej za úplnou, dokud chybějící části nedoplníš (bod 9 vyčerpávající kontroly).

Hláška **„Denní limit objemu odpovědí pro váš účet je vyčerpán“** znamená denní strop databáze (ochrana před hromadným stahováním, počítá se za posledních 24 hodin): volání neopakuj, rešerši přeruš, sděl uživateli, které části chybí, a v Rozsahu rešerše to uveď; potřebuje-li víc pro konkrétní rešerši, ať se obrátí na správce.

Hláška „nejde o výpadek … (druh chyby: …)“ znamená chybu zpracování konkrétního dotazu: stejné volání neopakuj, zkus jiné parametry nebo jinou cestu (fulltext, jiný filtr) a uveď to jako omezení. Totéž platí, vrací-li **stejné volání** „dočasně nedostupný“ opakovaně, zatímco jiná volání fungují.

## Úroveň rešerše

Hloubku rešerše volí uživatel. Rozsah podle tohoto oddílu má přednost před obecnými pokyny k rozsahu v ostatních sekcích; pro úroveň 3 platí celá Povinná vyčerpávající kontrola níže.

| Úroveň | Co prověříš | Kdy se hodí |
|---|---|---|
| **1 – Předpis** | Platné znění relevantních ustanovení podle Kontroly před odesláním (všechny odstavce, u klíčových ustanovení i sousední paragrafy), platnost předpisu a chystané změny (Legislativní proces); u předpisů EU článek přes `reserse_eu`. Komentáře ani judikaturu neprověřuješ. | Odpověď plyne přímo ze znění: potvrzení přijetí žádosti, oznámení prodloužení lhůty, zaslání standardní NDA, zákonná lhůta. |
| **2 – Předpis a komentáře** | Úroveň 1 a navíc dostupné komentáře k relevantním ustanovením. **Ve vlastní databázi komentáře ani články zatím nejsou**: uveď to v Rozsahu rešerše a místo nich projdi metodiku správního orgánu (`reserse_metodika`, u daní GFŘ, u osobních údajů ÚOOÚ a EDPB, u energetiky ERÚ; u ostatních úřadů `reserse_regulator`) a u klíčových ustanovení důvodovou zprávu; označ je jako metodiku či důvodovou zprávu, ne jako komentář. Judikaturu nevyhledáváš; **výjimka: u předpisů EU** (GDPR, směrnice o DPH, PSD2 …) projdi rozsudky SDEU, které článek vykládají (`reserse_souvisejici` s `druh: "sdeu"`, položky „vykládá“, čti výrok) – jsou výkladem unijního předpisu a metodika úřadů je často nezná. | Běžné výkladové dotazy: dodavatelé, ochrana osobních údajů, NDA s odchylkou, daňový dotaz bez sporu. |
| **3 – Vyčerpávající** | Celá Povinná vyčerpávající kontrola judikatury a komentářů (body 1–9) a u klíčových ustanovení důvodová zpráva (viz níže). Odborné články projdi tam, kde chybí komentáře, jinak jen na požádání. | Spory, soudní doručení, kontrola správce daně, věci se spouštěčem eskalace, nová nebo sporná otázka, revize hotového dokumentu. |

**Doporučená úroveň** (v otázce ji označ):

| Typ dotazu | Doporučená úroveň |
|---|---|
| `dsr`, `nda` | 1; při odchylce od standardu (omezení práva, neobvyklá nebo široká žádost, NDA s nestandardními ujednáními) 2; žadatel ve sporu s firmou (i bývalý zaměstnanec) 3 |
| `privacy`, `hold`, `vendor`, `insurance`, `tax`, `custom`, `vz`, `finance`, `ujma` | 2 |
| `subpoena` | 3 povinně: nižší úroveň nenabízej, jen oznam, že rešerše bude vyčerpávající |
| `ifrs` | 2; 3 u významného úsudku nebo spouštěče eskalace; 1 jen u dohledání textu odstavce. Úrovně mají u `ifrs` vlastní obsah (kategorie 12, Úrovně u `ifrs`): úroveň 3 neznamená vyčerpávající judikaturu |
| `mistni` | 1 (znění vyhlášky účinné k rozhodnému dni); při výkladu nebo sporu o zákonnost vyhlášky 2 |

Když Krok 3 najde spouštěč eskalace, doporuč úroveň 3 a řekni proč. Uživatel smí zvolit nižší; pak to uveď v Rozsahu rešerše i v Kontrole eskalace. Je-li nižší úroveň už v zadání (nebo se spouštěč ukáže až během rešerše), znovu se neptej: dokonči rešerši na zadané úrovni, výstup označ „NÁVRH – POUZE PRO KONTROLU PRÁVNÍKEM“ a v Rozsahu rešerše i Kontrole eskalace uveď, že doporučená je úroveň 3, proč, a co by na ní přibylo (např. judikatura NSS k ustanovení).

**Otázka na úroveň:** polož ji po Kroku 1 a předběžné kontrole spouštěčů eskalace (Krok 3), v jedné zprávě s doplňujícími otázkami z Kroku 4. Kde je k dispozici nástroj pro otázky s volbami, použij ho. Vzor:

> Jak důkladnou rešerši chcete?
> 1 – předpis: ověřené znění a chystané změny (nejrychlejší)
> 2 – předpis a výklad (metodika správních orgánů a důvodové zprávy; komentáře ve zdroji zatím nejsou)
> 3 – vyčerpávající: navíc veškerá judikatura a důvodová zpráva (může trvat několik minut)
> Pro tento dotaz doporučuji úroveň 2. Ověření citací a kontrola eskalace proběhnou vždy.

Odpověď „ano“, „ok“ nebo „pokračuj“ potvrzuje doporučenou úroveň.

**Kdy se neptej:**
- Úroveň je v zadání: číslem, nebo slovy „jen zákon“ či „jen předpis“ (1), „s komentáři“ (2), „vyčerpávající“, „důkladná“ nebo „včetně judikatury“ (3), případně v argumentu příkazu (`/zdroj-prava nda 2`).
- Jde jen o doslovné znění předpisu bez výkladu („Vypiš § 1729 OZ“): úroveň 1.
- Jde o revizi hotového dokumentu („zreviduj“, „znovu ověř citace a závěry“): úroveň 3, pokud uživatel neuvede jinou.
- Další dotaz stejného typu ve stejné konverzaci: platí dříve zvolená úroveň. Změní-li se typ dotazu nebo objeví-li se spouštěč eskalace, zeptej se znovu.
- Nikdo nemůže odpovědět (naplánovaná nebo jiná úloha bez uživatele): úroveň 3.
- Typ `subpoena`: vždy úroveň 3.

**Na každé úrovni vždy:**
- Krok 0 a ověření každé citace podle znění (Kontrola před odesláním), platnost předpisu a Legislativní proces relevantních předpisů,
- kontrola spouštěčů eskalace (Krok 3),
- v Rozsahu a úplnosti rešerše zvolená úroveň a co se na ní neprověřovalo, např. „Judikatura neprověřena (úroveň 2).“ Rešerši na úrovni 1 nebo 2 nikdy nevydávej za vyčerpávající,
- na úrovni 1 nevyvozuj závěr, který neplyne přímo ze znění. Když odpověď vyžaduje výklad (znění je nejasné nebo jde o aplikaci na sporný skutkový stav), řekni to a doporuč úroveň 2 nebo 3,
- ve složce se systémem dokumentů ulož prameny použité na zvolené úrovni.

**Prohloubení:** po odpovědi na úrovni 1 nebo 2 nabídni jednou větou vyšší úroveň. Při prohloubení navaž na už nalezené a stažené výsledky neopakuj.

**Důvodová zpráva (úroveň 3, u úrovně 2 místo komentářů):** u klíčových ustanovení zkontroluj oddíl Důvodové zprávy (`reserse_souvisejici`, `druh: "duvodove_zpravy"`) a relevantní oddíly přečti přímo (`reserse_dokument`, `dz:<tisk>/<období>:<oddíl>`). Nadpis oddílu čísluje paragrafy podle návrhu zákona; je-li uvedeno „v návrhu § …, při projednávání přečíslováno“, cituj oba údaje. Důvodová zpráva není závazná a nepokrývá změny z pozměňovacích návrhů ani tisky před rokem 1998 – chybí-li oddíl, uveď to jako omezení. Hlásí-li výstup u tisku, že se zvláštní část v převedeném textu nenašla (důvodová zpráva má jen obecnou část nebo se nerozdělila), najdi zmínky o paragrafu v celé důvodové zprávě: `reserse_dokument` s `dz:<tisk>/<období>` a `hledat: "§ X"`, pak čti od nalezeného `offset`. Citace: „Důvodová zpráva k …, sněmovní tisk 362/6, k § 1720 návrhu“.

**Rozhodnutí úřadů (úroveň 2 a 3):** rozhodnutí ÚOHS, ERÚ, ČNB, ÚPV, nálezy finančního arbitra a podobně bývá ke klíčovému ustanovení desítky až tisíce. Postup:
1. Vazby k ustanovení (`reserse_souvisejici` s `druh: "regulatori"` nebo `"eru"`, `reserse_regulator` s `predpis`) jsou strojové a nemusí být úplné – vždy přidej fulltext podle skutkových pojmů a předmětu (např. „funkční celek“ a „helpdesk“, „phishing“ a „hrubá nedbalost“), u nálezů a rozhodnutí i podle frází z odůvodnění.
2. Předvyber podle názvu, ukázky, instance a výsledku: stejný typ skutkového stavu a účastníka, rozhodnutí podle platného zákona (rozhodnutí podle dřívějšího zákona, např. zák. č. 137/2006 Sb. u veřejných zakázek nebo zák. č. 284/2009 Sb. u platebního styku, označ), novější před staršími, potvrzená II. stupněm před nepřezkoumanými. U ÚOHS a finančního arbitra zužuj filtry `reserse_regulator`: `oblast` (ÚOHS: `"vz"`, `"hs"`, `"vp"`, `"vts"`, `"doprava"`), `instance` (`"1"`, `"2"`) a `vysledek` (např. `"pokuta"`, `"zamitnuto"`, `"zruseno"`, `"vyhoveno,castecne_vyhoveno"`) – ale ne tak, abys vynechal rozhodnutí s opačným výsledkem, která mohou odpověď zpochybnit. Výsledek ve výpisu je strojový (u ÚOHS podle výroku na webu, u arbitra podle výroku dokumentu); cituj ho podle výroku v textu.
3. **Na úrovni 2 přečti celá 3–5 nejrelevantnějších**, na úrovni 3 všechna, která po předvýběru mohou odpověď ovlivnit (u stovek výsledků nejdřív zuž výběr jako v bodě 4 vyčerpávající kontroly). U rozhodnutí I. stupně dohledej rozhodnutí o rozkladu nebo o námitkách (u ÚOHS řádek „související rozhodnutí“ ve výpisu, jinak v textu „Související rozhodnutí“ nebo č. j.; `reserse_regulator` s `cislo` – č. j. i sp. zn.) a uveď, zda I. stupeň potvrdilo. Kde rozhodnutí celé nečteš (např. rozhodnutí o rozkladu jen k ověření výsledku), najdi výrok a potřebnou pasáž `reserse_dokument` s `hledat` (např. `"zamítá"`, `"ruší"`, `"\"funkční celek\""`).
4. Ostatní vypiš jako posouzená jen podle názvu a ukázky a nabídni, že je na požádání přečteš celá.
5. Soudní rozhodnutí citovaná v rozhodnutí úřadu (NSS, krajské soudy, NS) uveď jako „podle rozhodnutí …, v databázi neověřeno“; na úrovni 2 je nevyhledávej, na úrovni 3 je ověř (`reserse_hledat` s `judikatura: true` nebo `reserse_dokument` podle spisové značky).
6. Rozhodnutí jsou ilustrace praxe, ne precedenty; sbírky rozhodnutí jsou výběr (ÚOHS a ČNB jen pravomocná, finanční arbitr bez smírně vyřešených sporů) – převaha zamítavých rozhodnutí proto nemusí odpovídat šancím.

## Povinná vyčerpávající kontrola judikatury a komentářů (úroveň 3)

> Toto je jediné závazné znění tohoto pravidla; ostatní sekce na něj odkazují.

Na **úrovni 3** (oddíl Úroveň rešerše) musíš u **každé věcné právní rešerše** vedle znění relevantního ustanovení vyhledat a projít **veškerou relevantní judikaturu dostupnou v právní databázi** a **veškeré dostupné komentáře k relevantním ustanovením**. Věcnou právní rešerší je zejména výklad práva, aplikace ustanovení na skutkový stav, návrh právní odpovědi, posouzení rizika nebo doporučení dalšího postupu.

**U typu `ifrs` tento oddíl neplatí.** Úroveň 3 u `ifrs` vymezuje kategorie 12 (Úrovně u `ifrs`); česká podotázka se tam prochází jen v hloubce podle pravidla pro české právo, ne celou vyčerpávající kontrolou.

Na úrovních 1 a 2, které uživatel zvolil nebo potvrdil, platí z tohoto postupu jen to, co uvádí oddíl Úroveň rešerše. Požadavek omezený výhradně na **ověření nebo citaci doslovného znění předpisu**, bez jeho výkladu či aplikace, je úroveň 1. U typu `subpoena` platí tento postup vždy.

**„Veškerá relevantní judikatura" znamená** všechna rozhodnutí nalezená v právní databázi, která po posouzení názvu, právní věty, metadat, vztahu k předpisu nebo plného textu mohou ovlivnit odpověď na řešenou právní otázku. Nestačí vybrat několik prvních nebo nejnovějších výsledků. Projdi výsledky podle pravidla „Kdy je průchod vyčerpávající“ níže (vazby soudu celé, fulltext do vyčerpání relevance) a odstraň duplicity; plné texty otevírej podle bodu 4.

**„Veškeré komentáře" znamená** všechny komentářové tituly dostupné v právní databázi. Ve vlastní databázi zatím nejsou: uveď to v Rozsahu rešerše a projdi místo nich metodiku správního orgánu a důvodové zprávy (oddíl Úroveň rešerše).

Postup vyčerpávající rešerše:

Ve složce se systémem dokumentů nejdřív zkontroluj, které prameny už jsou uložené (oddíl „Uložení pramenů do systému dokumentů“, bod 1). Uložené rozhodnutí znovu nestahuj, uložený předpis jen ověř.

1. Ověř aktuální znění relevantního paragrafu nebo článku: všechny odstavce, ne jen nadpis, a u klíčových ustanovení i sousední paragrafy ve stejné části předpisu. Ověř, že předpis nebyl zrušen, a zkontroluj chystané změny (`reserse_souvisejici`, `druh: "legislativni_proces"`).
2. Před vyhledáváním stanov pracovní kritéria relevance: řešená právní otázka, relevantní ustanovení, skutkové pojmy, soudy, časové období a známá synonyma. Časové období neomezuj, pokud to nevyžaduje právní otázka.
3. Pro judikaturu nejdřív projdi rozhodnutí odkazující na každé relevantní ustanovení (`reserse_souvisejici`, `druh: "judikatura"`, případně i oddíl s použitelnou starší judikaturou, pokud ho přehled uvádí) a pak spusť více účelných fulltextových dotazů (`reserse_hledat`, `judikatura: true`): podle klíčových právních pojmů, přesných frází a synonym a **u každého klíčového ustanovení i podle jeho citace s předpisem** (`"§ 2051 o. z."`, i v kombinaci s pojmy). Vazby podle soudu a podle textu nepokrývají citace bez označení předpisu, fulltext je proto povinnou součástí průchodu, ne jen doplněk. Stránky výsledků (`page`) procházej podle pravidla „Kdy je průchod vyčerpávající“ níže.
4. Sestav deduplikovaný seznam všech potenciálně relevantních rozhodnutí podle spisové značky nebo `documentId` a proveď předvýběr podle právní věty, anotace a metadat. Právní větu má jen menšina rozhodnutí; u ostatních se řiď anotací a názvem.
   - Plný text (`reserse_dokument`, u dlouhých dokumentů všechny části) otevři vždy u rozhodnutí Nejvyššího soudu a Ústavního soudu (ve správních věcech i Nejvyššího správního soudu), která po předvýběru podle právní věty nebo ukázky mohou ovlivnit odpověď. U širokých dotazů (stovky výsledků) nejdřív zuž výběr: `reserse_souvisejici` s `druh: "judikatura"`, přesnější fráze, filtry `soud`, `od`, `do`, `jen_publikovana` (postup a zápis v Rozsahu rešerše podle pravidla „Kdy je průchod vyčerpávající“ níže); co jsi přečetl celé a co jen podle právní věty, uveď v odpovědi.
   - Ostatní rozhodnutí posuď podle právní věty nebo anotace.
   - V odpovědi vypiš rozhodnutí posouzená jen podle právní věty nebo anotace a nabídni, že je na požádání přečteš celá v nové konverzaci.
   - Anotaci ani právní větu necituj jako text rozhodnutí.

   Důvod: celé texty všech rozhodnutí se do jedné konverzace nevejdou a starší části by se pak nepozorovaně zkracovaly.
5. U každého rozhodnutí zaznamenej soud, datum, spisovou značku, právní závěr, vztah k řešené otázce a zda závěr podporuje, omezuje nebo zpochybňuje navrženou odpověď.
6. Komentáře: ve vlastní databázi zatím nejsou (`reserse_souvisejici` s `druh: "komentare"` vrací „zatím nejsou“). Místo nich projdi metodiku správního orgánu (`reserse_metodika`, `reserse_souvisejici` s `druh: "metodika"`) a důvodovou zprávu ke klíčovým ustanovením; označ je jako metodiku či důvodovou zprávu, ne jako komentář.
7. U každého dokumentu metodiky a oddílu důvodové zprávy zaznamenej identifikaci (orgán, typ, označení, datum, platnost; tisk a oddíl), dotčené ustanovení, relevantní závěr a vztah k judikatuře.
8. Rešerši ukonči až po průchodu podle pravidla „Kdy je průchod vyčerpávající“ a kontrole, že další rozumná synonyma nebo vazby na související ustanovení nepřinášejí nové relevantní zdroje.
9. Pokud je zdroj nedostupný, ve vlastní databázi chybí (komentáře; u okresních, krajských a vrchních soudů z rozhodnuti.justice.cz jen rozhodnutí zveřejněná od 2020 a odůvodnění bez fulltextu – jen záhlaví), technicky nečitelný nebo je počet výsledků tak rozsáhlý, že nelze úplnost spolehlivě potvrdit, výslovně popiš omezení. Bez této informace nevydávej rešerši za vyčerpávající.

**Široké dotazy bez fráze** (`jednostranná změna ceny obchodní podmínky`) vracejí stovky až tisíce rozhodnutí a jejich první stránka nemusí být ta nejrelevantnější: nejdřív hledej podle citace paragrafu (`"§ 1752 o. z."`, `reserse_souvisejici` s `druh: "judikatura"`) a frázemi (`"změna obchodních podmínek" OR "změnu obchodních podmínek"`), široký dotaz použij jen doplňkově a v Rozsahu rešerše to uveď.

**Kdy je průchod vyčerpávající (stovky až tisíce výsledků).** U klíčových ustanovení bývá vazeb a výsledků fulltextu stovky až tisíce (§ 72 ZDPH asi 1 960 rozhodnutí, § 92 daňového řádu asi 2 080) a rozsudky NSS mívají 40–100 tisíc znaků; doslova „všechno celé“ se do konverzace nevejde. Průchod je vyčerpávající, když:

1. **Vazby soudu k ustanovení projdeš celé:** všechny stránky `reserse_souvisejici` s `druh: "judikatura"` u každého klíčového ustanovení. Výpis řadí publikovaná rozhodnutí (Sbírka, právní věta) napřed; ta posuď podle právní věty, nepublikovaná bez ukázky aspoň podle záhlaví (soud, datum, druh rozhodnutí) a otevři ta, která podle soudu, data nebo souvislosti s dalšími výsledky mohou odpověď ovlivnit.
2. **Fulltext procházíš do vyčerpání relevance:** každý dotaz stránku po stránce, dokud přináší nová relevantní rozhodnutí. Když celá stránka nové relevantní rozhodnutí nepřinese, dotaz ukonči a pokrytí ověř cílenějšími dotazy – přesná fráze z právní věty nebo odůvodnění, citace paragrafu s předpisem, skutkové pojmy (např. „mokrá podlaha“, „neidentifikovaný dodavatel“). Filtry `soud`, `od`, `do` a `jen_publikovana` slouží k cílení těchto dotazů (např. nejdřív `jen_publikovana`, pak nepublikovaná NS za poslední roky), **ne místo průchodu** vazeb a hlavních dotazů.
3. **Plné texty** čti podle bodu 4; u dlouhého rozhodnutí, jehož se otázka týká jen v části, stačí pasáž nalezená `reserse_dokument` s `hledat` (výrok, body k ustanovení) – v odpovědi uveď, že bylo čteno jen v části.
4. **V Rozsahu rešerše** uveď u každého seznamu vazeb a dotazu počet výsledků a kolik stránek jsi prošel; u fulltextu, na které stránce a proč jsi skončil, a **rozsah nepročtených stránek** (např. „`"§ 2051 o. z." moderace`: 139 výsledků, prošlo stránek 1–6 z 18, stránky 5–6 bez nového relevantního rozhodnutí, stránky 7–18 nepročteny – pokrytí ověřeno dotazy …“), co bylo přečteno celé, co jen v části a co jen podle právní věty nebo záhlaví.

Rešerše splňující body 1–4 je vyčerpávající v tomto vymezeném smyslu a tak ji označ. Nepodaří-li se projít celé ani vazby soudu (bod 1), nebo zůstanou nepročtené stránky, u nichž nelze vyloučit relevantní rozhodnutí, uveď to jako omezení podle bodu 9 a rešerši za vyčerpávající nevydávej.

## Znalostní mapa zdroje

Rozsah dat, chybějící druhy pramenů, formáty `documentId`, hodnoty `document_class`, adresy a další specifika připojené právní databáze jsou v souboru **`zdroj.md`**; komentáře ve vlastní databázi zatím nejsou. Podklady k IFRS (stupně agendových rozhodnutí, PIR a TRG, rozdíly českého a anglického znění, české právo k IFRS, tematická mapa) jsou v **`ifrs.md`**. Mapu **neobjevuj znovu za běhu** — používej ji přímo pro rychlé cílené vyhledávání. Jediná výjimka: narazíš-li na rozpor mezi mapou a tím, co nástroje skutečně vracejí, **řiď se nástroji** a rozpor nahlas uveď v odpovědi.

> ⚙ **Pro AI agenta — dostupnost**: vše, co ve vlastní databázi je, je čitelné. Chybí ale celé druhy pramenů (komentáře, články, knihy, vzory) a u okresních, krajských (civilních a trestních) a vrchních soudů jsou jen rozhodnutí zveřejněná na rozhodnuti.justice.cz od roku 2020, prohledatelná fulltextem jen v záhlaví – co se nepodařilo prověřit, vždy zaznamenej jako omezení rešerše.

### Vyhledávací syntaxe

- **Přímý přístup k paragrafu** (nejrychlejší a nejpřesnější): `reserse_paragraf` s `query: "číslo/rok §paragraf"`
  - Příklad: `89/2012 §1730` → přímá navigace na § 1730 OZ ve verzi platné k dnešnímu dni.
  - **Používej tento formát vždy, když víš přesně, který paragraf chceš.**
- **Přímý přístup k článku nařízení EU**: `reserse_eu` s `act` a `article` (např. `act: "GDPR"`, `article: "15"`).
- **Judikatura – fulltext**: `reserse_hledat` s `query: "<klíčová slova>"` a `judikatura: true`. Paragraf hledej s označením předpisu (`"§ 2051 o. z."`), ne holým `"§ 2051"`.
- **Rozhodnutí podle spisové značky**: `reserse_dokument` s `document_id: "jud:<spisová značka>"` (předpona `jud:` je nutná).
- **Přesná fráze**: uzavři do `""` (např. `"zjevně nedůvodná žádost"`).
- **Filtrování dle typu dokumentu**: parametr `document_class` (hodnoty podle zdroje uvádí `zdroj.md`).

### Předem definované vyhledávací strategie dle typu dotazu

> Tabulka je **výchozí bod, ne úplný výčet**. Ustanovení ověřuj podle celého znění (viz Kontrola před odesláním) a dohledej i další relevantní úpravu. Když ustanovení nesedí, je zrušené nebo pro dotaz chybí, najdi platnou úpravu (sousední ustanovení, komentáře, `reserse_hledat`) a v odpovědi to uveď. Sloupec **Ověřeno** uvádí, kdy byl řádek naposledy ověřen proti platnému znění. Je-li starší než 2 měsíce (revize se tedy nejméně jednou vynechala), ověřuj šířeji a zkontroluj Legislativní proces.

| Typ dotazu | Ustanovení (ověřená) | Další opora | Poznámka | Ověřeno |
|---|---|---|---|---|
| `dsr` | GDPR **čl. 12** (odst. 3: odpověď do 1 měsíce, prodloužení nejvýš o 2 měsíce oznámit do 1 měsíce i s důvody; odst. 4: zamítnutí do 1 měsíce s důvody a poučením o stížnosti a soudní ochraně; odst. 5: zjevně nedůvodné nebo nepřiměřené žádosti, nedůvodnost dokládá správce; odst. 6: doklady totožnosti jen při důvodných pochybnostech), **čl. 15–22** (práva subjektu údajů), **čl. 17 odst. 3 písm. b) a e)** (výjimky z výmazu: právní povinnost, právní nároky), **čl. 77** (stížnost u dozorového úřadu, zejména ve státě obvyklého bydliště, místa výkonu zaměstnání nebo údajného porušení; v ČR ÚOOÚ), **čl. 26 odst. 3** (u společných správců lze práva uplatnit u každého z nich), **čl. 28 odst. 3 písm. e)** (zpracovatel pomáhá správci vyřizovat žádosti); zák. č. 110/2019 Sb. **§ 11** (čl. 12–22 GDPR se použijí přiměřeně nebo se odloží, je-li to nezbytné k ochraně zájmu podle **§ 6 odst. 2**, u firmy zpravidla písm. g) ochrana práv a svobod osob nebo h) vymáhání soukromoprávních nároků; **odst. 2**: omezení bez zbytečného odkladu oznámit Úřadu); zákoník práce 262/2006 Sb. **§ 96 odst. 2** (zaměstnanec smí nahlížet do evidence pracovní doby a pořizovat si výpisy), **§ 312 odst. 3** (nahlížení do osobního spisu), **§ 316** (soukromí zaměstnance, kontrola e-mailů) | Metodiky, otázky a odpovědi, stanoviska a rozhodnutí ÚOOÚ a dokumenty EDPB (`reserse_metodika`, `zdroj: "uoou"`; pokyny, stanoviska a rozhodnutí podle čl. 60 GDPR přímo z webu EDPB `zdroj: "edpb"`, převážně anglicky); judikatura NSS + ÚS; **rozsudky SDEU k čl. 12 a 15** (`reserse_souvisejici` `"GDPR čl. 15"`, `druh: "sdeu"`, položky „vykládá“; čti výrok): C‑487/21 (pojem kopie: věrná reprodukce údajů, celé dokumenty jen je-li to nutné k pochopení), C‑579/21 (údaje zaměstnanců, kteří s údaji pracovali), C‑307/22 (první kopie bezplatně i při motivu mimo ochranu údajů), C‑526/24 (zneužívající žádost – důkazní břemeno správce); Pokyny EDPB 1/2022 (`met:uoou/edpb/pokyny-2022-01-k-pravum-subjektu-udaju-pravo-na-pristup`, bod 13 a příklad 1, body 160–164 lhůta, 168–192 omezení) a Q&A ÚOOÚ „Zaměstnavatelé“ (`met:uoou/otazky-a-odpovedi/zamestnavatele-2`) | Komentáře ve zdroji nejsou: opírej se o platné znění, metodiku ÚOOÚ a EDPB a judikaturu (NSS zatím neúplná, viz `reserse_stav`). § 5 zák. 110/2019 pro DSR necituj, upravuje právní titul zpracování. **Lhůta:** měsíc od doručení; připadne-li konec na sobotu, neděli nebo svátek, posouvá se podle EDPB (body 160–161) na nejbližší pracovní den – nařízení č. 1182/71 ve zdroji není (uveď „neověřeno“) a doporuč interní termín před koncem lhůty. **U interního dotazu** (co musíme, do kdy) dej nejdřív interní stanovisko, pak návrh dopisu žadateli. Žádost zaměstnance ve sporu kvůli sporu samotnému odmítnout nelze (C‑526/24, EDPB bod 13) | 30. 10. 2026; zákoník práce § 96, 312, 316, rozsudky SDEU a EDPB 1/2022 8. 12. 2026 |
| `privacy` | GDPR **čl. 13–14** (informace o zpracování při získání údajů od subjektu údajů a jinak), **čl. 8** a zák. č. 110/2019 Sb. **§ 7** (souhlas dítěte se službami informační společnosti od 15 let, u mladšího souhlas rodiče), zák. č. 127/2005 Sb. **§ 89 odst. 3** (cookies: předchozí prokazatelný souhlas, výjimka pro technické ukládání), GDPR **čl. 44 a násl.** (předávání do třetích zemí; konkrétní titul ověř přes `reserse_eu`), **čl. 26** a **čl. 28** (společní správci, zpracovatel); zák. č. 110/2019 Sb. **§ 5** jen při dotazu na právní titul zpracování (plnění právní povinnosti) | Metodiky, otázky a odpovědi, stanoviska a rozhodnutí ÚOOÚ a dokumenty EDPB (`reserse_metodika`, `zdroj: "uoou"` a `zdroj: "edpb"` – pokyny, stanoviska, rozhodnutí podle čl. 60 GDPR); u kybernetické bezpečnosti metodiky NÚKIB (`reserse_regulator`, `zdroj: "nukib"`); judikatura NSS + ÚS | Komentáře ve zdroji nejsou, jako u `dsr`. Věk 15 let není obecná hranice pro žádosti subjektu údajů | 30. 10. 2026; čl. 13–14 4. 11. 2026 |
| `hold` | GDPR **čl. 17 odst. 3 písm. b) a e)** (výjimka z výmazu pro právní povinnost a právní nároky); OSŘ 99/1963 Sb. **§ 129 odst. 2** (ediční povinnost uložená soudem) a **§ 53 odst. 1** (pořádková pokuta až 50 000 Kč za neuposlechnutí příkazu soudu); **§ 78** (zajištění důkazu před zahájením řízení), **§ 78a** (zajištění důkazu notářským nebo exekutorským zápisem), **§ 78b** (ve věcech duševního vlastnictví); trestní řád 141/1961 Sb. **§ 7b** (příkaz k uchování dat nejvýš na 90 dní a povinnost zabránit prozrazení, že byl vydán); zák. č. 563/1991 Sb. **§ 31** (uschovávací lhůty účetních záznamů; hold pozastavuje skartaci i po jejich uplynutí) | Komentáře k OSŘ; judikatura NS | Obecná zákonná povinnost uchovávat podklady pro hrozící spor není (viz poznámka k litigation hold v sekci Vyvolání). Chystá se nový zákon o účetnictví (sněmovní tisk 63), který by nahradil zák. č. 563/1991 Sb. | 30. 10. 2026 |
| `subpoena` | OSŘ 99/1963 Sb. **§ 128** (každý je povinen bezplatně sdělit soudu na dotaz skutečnosti významné pro řízení; odmítnout lze jen z důvodů podle § 126 odst. 1), **§ 126** (svědecká povinnost dostavit se a vypovídat; člen statutárního orgánu účastníka jen podle § 131), **§ 129 odst. 2** (ediční povinnost: „Předseda senátu může uložit tomu, kdo má listinu potřebnou k důkazu, aby ji předložil"), **§ 53 odst. 1** (pořádková pokuta), **§ 79 odst. 3** (doručení žaloby ostatním účastníkům do vlastních rukou); u třetí osoby, které soud uložil předložit listinu, také **§ 124** (šetří se jen zákonem stanovená nebo státem uznávaná povinnost mlčenlivosti – smluvní doložka mlčenlivosti povinnost nevylučuje), **§ 139 odst. 3** (kdo není účastníkem a byla mu uložena povinnost, zejména předložit listinu, má práva svědka včetně náhrady hotových výdajů; uplatnit za stejných podmínek jako svědek, tj. do 3 dnů), **§ 116 odst. 2** (vyloučení veřejnosti mj. kvůli obchodnímu tajemství), **§ 55** (předseda senátu může lhůtu, kterou určil, prodloužit), **§ 202 odst. 1 písm. e)** (odvolání není přípustné proti usnesení, jímž bylo rozhodnuto o svědečném nebo o nárocích podle § 139 odst. 3), **§ 44 odst. 2** (do spisu smí s povolením předsedy senátu nahlížet i ten, kdo má právní zájem nebo vážné důvody – předložené listiny se tak mohou dostat i k jiným osobám než účastníkům); **vztah ke GDPR:** předání osobních údajů soudu na základě uložené povinnosti je plnění právní povinnosti (GDPR **čl. 6 odst. 1 písm. c)**), jen v rozsahu, který soud požaduje (**čl. 5 odst. 1 písm. c)** minimalizace); u zvláštních kategorií údajů **čl. 9 odst. 2 písm. f)** (určení, výkon nebo obhajoba právních nároků, soudy v rámci soudních pravomocí) – použití u předání třetí osobou je výklad bez judikatury v databázi; trestní řád 141/1961 Sb. **§ 8** (povinnost vyhovět dožádání orgánů činných v trestním řízení; mlčenlivost uložená jen smlouvou odmítnutí neopravňuje; odst. 7: mlčenlivost o poskytnuté součinnosti), **§ 78** (povinnost předložit nebo vydat věc, u dat umožnit pořízení kopie); daňový řád 280/2009 Sb. **§ 57** (osoby povinné poskytnout údaje správci daně), **§ 58** (bezúplatně a jen v rozsahu nezbytném pro správu daní; jen nemůže-li je správce daně získat jinak), **§ 247 odst. 2** (pořádková pokuta do 500 000 Kč za nesplnění výzvy k nepeněžité povinnosti) | Judikatura ÚS a NS k § 128, § 129, § 139 a § 53 OSŘ (`reserse_souvisejici`, `druh: "judikatura"`, a fulltext `"§ 129 o. s. ř"`, `"ediční povinnost"`); NS **23 Cdo 3596/2020** (usnesení ze dne 31. 8. 2021: § 116 ani § 124 OSŘ ani § 504 a § 2985 OZ soudu nedovolují procesním usnesením ukládat účastníkům, jejich zástupcům ani třetím osobám povinnosti k ochraně obchodního tajemství – ani analogií; spor o ně patří do řízení ve věci samé); ÚS **IV. ÚS 1635/24** (usnesení ze dne 10. 7. 2024: pořádková pokuta 10 000 Kč vlastníkovi nemovitosti, který jako třetí osoba nesplnil povinnost podle § 128 a § 129 odst. 2 OSŘ a dovolával se mj. obchodního tajemství a soukromí; stížnost odmítnuta – zákonným podkladem zásahu jsou § 128 a § 129, nepřiměřenost by musela být konkrétně doložena); komentáře ve zdroji nejsou | Žádost orgánu činného v trestním řízení vždy eskaluj (univerzální spouštěč). **Obchodní tajemství samo výzvu soudu odmítnout neopravňuje** (§ 124 šetří jen zákonem stanovenou nebo státem uznanou mlčenlivost); ochranu lze žádat vyloučením veřejnosti (§ 116 odst. 2), vysvětlením a omezením rozsahu a žádostí o prodloužení lhůty (§ 55), zvláštní povinnost mlčenlivosti účastníkům soud uložit nemůže (23 Cdo 3596/2020). Náhrada nákladů podle § 139 odst. 3 jen v rozsahu práv svědka (odst. 1: hotové výdaje a ušlý výdělek; odměnu za práci s vyhledáním listin zákon neuvádí), odvolání proti rozhodnutí o ní není přípustné (§ 202 odst. 1 písm. e)); zákon neříká, od kdy u předložení listiny běží tři dny k uplatnění – bezpečné je uplatnit náhradu spolu s předložením. Chystá se ochrana obchodního tajemství ve spisu (sněmovní tisk 286/10, nové § 44–44e OSŘ) | 30. 10. 2026; daňový řád 4. 11. 2026; § 44, § 139 a § 202 OSŘ, čl. 5, 6 a 9 GDPR, 23 Cdo 3596/2020 a IV. ÚS 1635/24 8. 12. 2026 |
| `nda` | OZ 89/2012 Sb. **§ 1728** (odst. 1: svoboda jednání a odpovědnost za jednání bez úmyslu smlouvu uzavřít; odst. 2: informační povinnost při jednání o smlouvě), **§ 1729** (nepoctivé ukončení jednání o smlouvě), **§ 1730 odst. 2** (důvěrný údaj nebo sdělení získané při jednání o smlouvě: nezneužít a bez zákonného důvodu neprozradit, jinak vydat obohacení), **§ 504** (obchodní tajemství — definice), **§ 2985** (porušení obchodního tajemství jako nekalá soutěž), **§ 2988** (nároky z nekalé soutěže: zdržení se, odstranění závadného stavu, přiměřené zadostiučinění, náhrada škody, vydání obohacení), **§ 2048** a **§ 2050** (smluvní pokuta nezávisí na škodě a vylučuje náhradu škody ze stejného porušení), **§ 2051** (nepřiměřeně vysokou pokutu může soud na návrh dlužníka snížit s přihlédnutím k hodnotě a významu zajišťované povinnosti až do výše škody vzniklé do rozhodnutí; náhradu později vzniklé škody lze požadovat jen do výše pokuty), **§ 1999 odst. 2** (závazek zdržet se určité činnosti, který z povahy není časově omezen, nelze vypovědět podle odst. 1 – výpověď tři měsíce předem ke konci čtvrtletí), **§ 2975** (konkurenční doložka: bez vymezení území, okruhu činnosti nebo osob se k ní nepřihlíží; nejvýš 5 let, jinak platí 5 let; nadměrnou může soud omezit, zrušit nebo prohlásit za neplatnou) | Důvodová zpráva k OZ (sněmovní tisk 362/6, oddíl k § 1720 návrhu = § 1730 OZ); judikatura NS (vazby k § 2051 jsou neúplné – fulltext `"§ 2051 o. z" OR "§ 2051 občanského zákoníku"`, `"povinnost mlčenlivosti" smluvní pokuta`); velký senát NS **31 Cdo 2273/2022** (rozsudek ze dne 11. 1. 2023, 76/2023 Sb. rozh. obč.; pokuta za porušení závazku mlčenlivosti: soud posuzuje přiměřenost konkrétního nároku, ne ujednání, a přihlédne i k okolnostem při porušení a po něm, mají-li v porušení původ a byly-li předvídatelné; velký senát odmítl přebírat judikaturu k § 301 obch. zák., která přiměřenost vázala jen k době sjednání); ÚS **I. ÚS 990/23** (nález ze dne 27. 9. 2023: neodůvodní-li soud závěr o přiměřenosti, ač ji účastník kvalifikovaně zpochybnil, poruší čl. 36 odst. 1 Listiny); komentáře ve zdroji nejsou | **§ 1730 nemá nadpis** (redakční „Záznamy“ ve zdroji není): odst. 1 jsou záznamy z jednání, odst. 2 mlčenlivost o důvěrných údajích z jednání. **§ 2985** chrání jen obchodní tajemství podle § 504 využitelné v soutěži, a to proti sdělení, zpřístupnění a využití; ostatní důvěrné informace chrání jen smlouva (při jednání o smlouvě i § 1730 odst. 2). **Chystaná změna: sněmovní tisk 286/10** (vládní návrh o ochraně obchodního tajemství, k 3. 12. 2026 ve 2. čtení, navržená účinnost 1. 1. 2027): mění § 2976 a § 2985 OZ, nově § 2990a a násl. (porušení obchodního tajemství včetně neoprávněného získání), v OSŘ § 44–44e; dokud není přijat, cituj platné znění; po přijetí řádek revidovat. **Pokuta a doba trvání v NDA:** výši posuzuj podle § 2051 a 31 Cdo 2273/2022 (přiměřenost se posuzuje až u uplatněného nároku, předem ji nelze spolehlivě vyloučit); u mlčenlivosti na dobu neurčitou jsou § 1999 odst. 2 (výpověď vyloučena) a analogie § 2975 jen argumenty bez judikatury v databázi – uváděj je jako výklad, ne ustálený závěr | 30. 10. 2026; § 1999, § 2048, § 2051, § 2975, 31 Cdo 2273/2022 a I. ÚS 990/23 8. 12. 2026 |
| `vendor` | OZ podle typu smlouvy: **§ 2079** (kupní smlouva), **§ 2586** (smlouva o dílo); obecně: **§ 2913** (náhrada škody za porušení smlouvy; zprostí jen mimořádná nepředvídatelná a nepřekonatelná překážka), **§ 2898** (k předem sjednanému vyloučení nebo omezení náhrady újmy způsobené úmyslně nebo z hrubé nedbalosti se nepřihlíží), **§ 2048** a **§ 2050** (smluvní pokuta), **§ 2002** (odstoupení pro podstatné porušení smlouvy), **§ 564** (změna smlouvy v jiné formě, pokud to ujednání stran nevylučuje), **§ 1751** (obchodní podmínky; odchylná ujednání ve smlouvě mají přednost), **§ 1970** (úrok z prodlení), **§ 1914** (bezvadné plnění), **§ 2099** (vady věci u kupní smlouvy), **§ 2615** (vady díla), **§ 619** a **§ 629** (promlčení: tři roky ode dne, kdy právo mohlo být uplatněno poprvé); **jednostranná změna obchodních podmínek** (zvýšení ceny podle VOP): **§ 1752** (odst. 1: změna VOP u smluv s opakovaným plněním jen, je-li to ujednáno, s předem určeným způsobem oznámení, právem změny odmítnout a smlouvu vypovědět ve výpovědní době dostatečné k obstarání plnění jinde; výpověď bez sankce), **§ 1753** (překvapivá ujednání), **§ 1740 odst. 1** (mlčení samo není přijetím), **§ 1744** (přijetí jednáním, např. zaplacením vyšší faktury bez výhrady), **§ 1998–1999** (výpověď závazku na dobu neurčitou: ke konci kalendářního čtvrtletí s nejméně tříměsíční výpovědní dobou), **§ 1765–1766** (podstatná změna okolností), **§ 3028 odst. 3** (smlouvy uzavřené před 1. 1. 2014) | Komentáře k OZ; knihy o obchodních smlouvách; judikatura NS; správní praxe podle oboru (`reserse_regulator`): ÚOHS u veřejných zakázek, hospodářské soutěže a významné tržní síly vůči dodavatelům potravin (zák. č. 134/2016, 143/2001, 395/2009 Sb.), ČNB a finanční arbitr u finančních služeb, ČTÚ u elektronických komunikací a pošty, portál o veřejných zakázkách (`zdroj: "mmr"`); ke změně VOP NS **23 Cdo 1098/2012** (63/2013 Sb. rozh. obč.), **23 Cdo 1580/2018** (129/2019 Sb. rozh. obč.), 23 Cdo 2610/2020 (`reserse_dokument` `jud:<spisová značka>`) | Vždy nejprve prostuduj existující smlouvu. Odpověď dodavateli může smlouvu sama změnit, pokud smlouva jinou formu změny nevylučuje (§ 564); u žádosti o dodatek uveď, že změna vyžaduje podepsaný dodatek. **Je-li firma veřejným nebo sektorovým zadavatelem** (§ 4 zák. č. 134/2016 Sb.) a jde o pořízení dodávek, služeb nebo stavebních prací, použij i strategii `vz`: smlouvu je nejdřív třeba zadat podle ZZVZ a její změny omezuje ZZVZ. U zvýšení ceny podle VOP nejdřív zjisti znění článku o změně podmínek (splňuje § 1752 odst. 1?) a zda firma zvýšenou cenu už neplatila bez výhrady (§ 1744). Dotaz firmy jako **odběratele** vůči vlastnímu dodavateli (i energie) patří také sem | 30. 10. 2026; § 619, 629, 1751, 1914, 1970, 2099, 2615 4. 11. 2026; § 1740, 1744, 1752, 1753, 1765, 1766, 1998, 1999, 3028 a 23 Cdo 1098/2012, 23 Cdo 1580/2018 8. 12. 2026 |
| `insurance` | OZ **§ 2758** (pojistná smlouva), **§ 2796** (odst. 1: pojistnou událost oznámit bez zbytečného odkladu, pravdivě vysvětlit vznik a rozsah následků, práva třetích osob a vícenásobné pojištění, předložit doklady), **§ 2797** (šetření; pojistitel v textové podobě zdůvodní výši plnění nebo důvod zamítnutí; náhrada nákladů šetření při vědomě nepravdivém oznámení nebo porušení povinnosti), **§ 2798** (splatnost do 15 dnů od skončení šetření; po 3 měsících sdělení důvodů a na žádost záloha), **§ 2800** (snížení plnění, mělo-li porušení povinností podstatný vliv na pojistnou událost nebo výši plnění); **pojištění odpovědnosti:** **§ 2861** (pojistitel nahradí za pojištěného poškozenému škodu nebo jinou újmu; poškozený má právo na plnění přímo proti pojistiteli, jen bylo-li to ujednáno nebo stanoví-li to jiný zákon – odst. 2), **§ 2862** (pojištěný oznámí bez zbytečného odkladu škodnou událost a uplatnění nároku poškozeným a vyjádří se k povinnosti nahradit a k výši; oznámí i zahájení řízení, v řízení postupuje podle pokynů pojistitele, náklady řízení hradí pojistitel); rámec § 2758–2872 | Judikatura NS k pojistnému právu; odborné články | **§ 2795 je „Nepoužitelnost ustanovení o zvýšení pojistného rizika"**, nikoli oznámení pojistné události. Nárok třetí osoby na náhradu újmy (úraz, škoda) posuzuj i podle strategie `ujma` | 30. 10. 2026; § 2796, § 2861 a § 2862 8. 12. 2026 |
| `tax` | Daňový řád 280/2009 Sb.: **§ 92** (odst. 3: daňový subjekt prokazuje všechny skutečnosti, které je povinen uvádět v daňovém tvrzení a dalších podáních; odst. 5: co prokazuje správce daně, mj. písm. f) převažující účel získat daňovou výhodu v rozporu se smyslem a účelem předpisu), **§ 148** (lhůta pro stanovení daně 3 roky od uplynutí lhůty pro řádné daňové tvrzení; prodloužení o 1 rok podle odst. 2, nový běh od zahájení daňové kontroly podle odst. 3, stavění podle odst. 4, nejvýš 10 let podle odst. 5), **§ 85** (předmět a rozsah daňové kontroly), **§ 89** (výzva k odstranění pochybností, lhůta nejméně 15 dnů), **§ 251** (penále 20 % z doměřené daně nebo sníženého odpočtu a 1 % ze snížené ztráty; z daně tvrzené v přípustném dodatečném daňovém přiznání nevzniká); zák. č. 586/1992 Sb. **§ 24 odst. 1** (výdaje vynaložené na dosažení, zajištění a udržení zdanitelných příjmů se odečtou ve výši prokázané poplatníkem; dříve uplatněné výdaje znovu uplatnit nelze; odst. 2 vyjmenovává další výdaje), **§ 25** (demonstrativní výčet neuznatelných výdajů); zák. č. 235/2004 Sb. **§ 72** (odst. 1: nárok na odpočet u přijatého plnění použitého v rámci ekonomické činnosti pro plnění tam uvedená; odst. 5: vzniká okamžikem, kdy nastaly skutečnosti zakládající povinnost daň přiznat; odst. 6: u reprezentace nárok není; odst. 9: částečný odpočet podle § 75 a 76; **od 1. 1. 2027 zák. č. 180/2026 Sb. (§ 32 bod 9) ruší odst. 3, 4 a 10** (daň na vstupu u vybraného osobního automobilu, jeho definice) **a odst. 5–9 přečíslovává na 3–7** (odst. 5 → 3, 6 → 4, 8 → 6, 9 → 7; obsah přečíslovaných odstavců beze změny); bod 11 ruší **§ 77a**; podle přechodného ustanovení **§ 33 bod 1 zák. č. 180/2026 Sb.** se na daňové povinnosti vzniklé před 1. 1. 2027 a související práva a povinnosti použije dosavadní znění (body 3–7 upravují vybrané osobní automobily) – u nich cituj stará čísla ve znění k rozhodnému dni (`datum`), u povinností od 1. 1. 2027 nová), **§ 73** (odst. 1: daňový doklad, u neúplného dokladu lze nárok prokázat jinak podle odst. 5; odst. 2: uplatnění nejdříve za období, v němž jsou podmínky splněny; odst. 3: nejpozději do konce druhého kalendářního roku po roce, v němž nárok vznikl); **reprezentace a dárky:** zák. č. 235/2004 Sb. **§ 13 odst. 7 písm. c)** (za dodání zboží se nepovažuje dárek v rámci ekonomické činnosti s pořizovací cenou bez daně do 500 Kč a obchodní vzorky bez úplaty), **§ 72 odst. 6** (od 1. 1. 2027 odst. 4: u plnění použitého pro reprezentaci, které nelze uznat za daňový výdaj, nárok na odpočet není, s výjimkou plnění podle § 13 odst. 7 písm. c)); zák. č. 586/1992 Sb. **§ 25 odst. 1 písm. t)** (výdaje na reprezentaci – zejména pohoštění, občerstvení a dar – nejsou daňovým výdajem; za dar se nepovažuje reklamní nebo propagační předmět se jménem či ochrannou známkou poskytovatele nebo názvem propagovaného zboží či služby do 500 Kč bez DPH, který není předmětem spotřební daně; od 1. 1. 2027 „s výjimkou tichého vína“); **podvod na DPH a odepření odpočtu:** zák. č. 235/2004 Sb. **§ 109** (odst. 1: plátce ručí za nedoplatek daně z přijatého plnění, pokud v okamžiku vzniku povinnosti přiznat daň věděl nebo vědět měl a mohl, že daň nebude úmyslně uhrazena; odst. 2: domněnka vědomosti – poskytovatel zveřejněn jako nespolehlivý plátce, plnění mezi osobami podle § 36a odst. 3, úplata bez ekonomického opodstatnění zcela zjevně odchylná od ceny obvyklé, placená na jiný než zveřejněný účet, virtuálním aktivem nebo v hotovosti nad zákonný limit), **§ 109a** (zvláštní způsob zajištění daně: příjemce uhradí daň za poskytovatele jeho správci daně), **§ 92e** (přenesení daňové povinnosti při stavebních nebo montážních pracích podle kódů CZ-CPA 41–43 a při poskytnutí pracovníků pro ně; u stavebních subdodávek vždy ověř, zda se režim použil); ručení podle § 109 a odepření odpočtu jsou odlišné instituty s odlišnými podmínkami (NSS 5 Afs 60/2017, právní věta III). Odepření odpočtu pro účast na podvodu ZDPH výslovně neupravuje, plyne z judikatury SDEU: **Optigen** (C‑354/03, `eu:62003CJ0354`, výrok: podvod v jiném článku řetězce nárok na odpočet nedotkne, nevěděl-li o něm plátce a nemohl-li vědět), **Kittel a Recolta Recycling** (C‑439/04 a C‑440/04, `eu:62004CJ0439`, výrok: odpočet se odepře, je-li s přihlédnutím k objektivním skutečnostem prokázáno, že plátce věděl nebo měl vědět, že se účastní plnění zasaženého podvodem), **Mahagében a Dávid** (C‑80/11 a C‑142/11, `eu:62011CJ0080`, výrok: vědomost musí z objektivních okolností prokázat správce daně; odepřít jen proto, že plátce dodavatele neprověřil, nelze, nemá-li indicie nesrovnalostí či podvodu), **Italmoda** (C‑131/13, `eu:62013CJ0131`, výrok: odepřít se musí i bez výslovné vnitrostátní úpravy a i při podvodu spáchaném v jiném členském státě), **Kemwater ProChemie** (C‑154/20, `eu:62020CJ0154`, výrok: nebyl-li skutečný dodavatel identifikován a plátce neprokáže, že dodavatel byl osobou povinnou k dani, odpočet se odepře bez prokazování podvodu, ledaže údaje k ověření nejsou k dispozici); rozšířený senát NSS **1 Afs 334/2017-208** (rozsudek ze dne 23. 3. 2022, č. 4336/2022 Sb. NSS, Kemwater ProChemie: postavení dodavatele jako plátce je hmotněprávní podmínkou odpočtu, důkazní břemeno nese plátce, ledaže potřebné údaje má správce daně; documentId `jud:ECLI:CZ:NSS:2022:1.Afs.334.2017.208` – pod spisovou značkou jsou i předkládací usnesení); NSS **5 Afs 60/2017-60** (č. 3705/2018 Sb. NSS: nutná skutková a příčinná souvislost mezi neodvedením daně a odpočtem, ne „kterýkoli“ účastník řetězce); **důkazní břemeno** podle § 92 odst. 3 a 5 daňového řádu: hmotněprávní podmínky nároku (plnění od plátce, doklad, použití) prokazuje plátce, vědomou účast na podvodu z objektivních okolností správce daně. **Opravné prostředky:** odvolání do 30 dnů od doručení rozhodnutí (§ 109 odst. 4 DŘ), u správce daně, který rozhodl (odst. 3), **bez odkladného účinku** (odst. 5); odvolací orgán není návrhy vázán (§ 114 odst. 2) a provádí-li dokazování nebo mění-li právní názor v neprospěch odvolatele, seznámí ho s tím a dá lhůtu nejvýš 15 dnů (§ 115 odst. 2–4); doměřená daň je splatná do 15 dnů od právní moci dodatečného platebního výměru (§ 143 odst. 5); žaloba ke krajskému soudu do 2 měsíců od doručení rozhodnutí o odvolání, zmeškání nelze prominout (§ 72 odst. 1 a 4 s. ř. s.), bez odkladného účinku, soud ho na návrh přizná při nepoměrně větší újmě, nebrání-li důležitý veřejný zájem (§ 73 odst. 1 a 2 s. ř. s.) | Metodika GFŘ k ustanovení (`reserse_metodika`, `jen_platne: true`; pokyny, informace, příspěvky KV KDP); u DPH pokyny Výboru pro DPH k článku směrnice 2006/112/ES (`reserse_metodika`, `zdroj: "vatcom"`, `predpis: "2006/112 čl. …"`, anglicky, nezávazné); Finanční zpravodaj MF (pokyny řady D před rokem 2009, sdělení ke smlouvám o zamezení dvojímu zdanění; `reserse_regulator`, `zdroj: "mf"`, `cislo: "Finanční zpravodaj 5/2019"`), metodické informace Celní správy (spotřební daně, `zdroj: "celni"`), Cenový věstník a stanoviska MF k cenám (`zdroj: "mf"`); judikatura NSS a ÚS, u DPH i SDEU (rozsudky SDEU jen podle CELEX přes `reserse_dokument` s `eu:6…` – fulltext judikatury je neprohledává; usnesení mají v CELEX `CO` místo `CJ`, např. `eu:62019CO0610`); k podvodům na DPH vazby NSS k § 72 ZDPH (asi 1 960 rozhodnutí – postup podle pravidla „Kdy je průchod vyčerpávající“) a fulltext s `soud: "NSS"` (`"vědět měl a mohl"`, `"podvod na DPH"`, `"neidentifikovaný dodavatel"`); metodika GFŘ k podvodům podle zkoušky 7. 12. 2026 prakticky chybí (jen informace k ručení z roku 2013); komentáře ve zdroji zatím nejsou | **Podvod na DPH:** nejdřív zjisti, na kterém důvodu správce daně odepření postavil (zpráva o daňové kontrole) – účast na podvodu (vědomost prokazuje správce daně, Kittel, Mahagében) a neprokázaný dodavatel (břemeno plátce, Kemwater) jsou odlišné důvody s odlišným rozložením břemene; ověř i režim podle § 92e a souběh s ručením podle § 109. Lhůta k odvolání 30 dnů běží od doručení. `tax` je široký typ: nejdřív urči daň, zdaňovací období a předpis. Uvedená ustanovení jsou společný rámec, konkrétní úpravu dohledej (`reserse_paragraf`, `reserse_hledat`). Daňové zákony se novelizují často (12. 11. 2026: 10 návrhů novel ZDP, 5 ZDPH, 4 daňového řádu), Legislativní proces kontroluj vždy. Nad § 24 a § 25 ZDP je společný nadpis skupiny; obsah ověřuj podle znění odstavců. U metodiky k rozhodnému období uveď dokument platný v tom období i aktuální, liší-li se (např. informace GFŘ nahrazená aktualizací) | 12. 11. 2026; § 13 a § 72 ZDPH (i k 1. 1. 2027), § 25 odst. 1 písm. t) ZDP (i k 1. 1. 2027) a § 32–33 zák. č. 180/2026 Sb. 7. 12. 2026; podvod na DPH a opravné prostředky (§ 92e, § 109, § 109a ZDPH, § 92, § 109, § 114, § 115, § 143 DŘ, § 72 a § 73 s. ř. s., rozsudky SDEU, 1 Afs 334/2017-208, 5 Afs 60/2017-60) 8. 12. 2026 |
| `custom` | Zjisti od uživatele relevantní zákon a paragraf; u veřejných zakázek strategie `vz`, u platebních a finančních služeb `finance`, u újmy na zdraví a náhrady škody `ujma` | `reserse_hledat` s `document_class`; správní praxe úřadu, který věc dozoruje (`reserse_regulator` se `zdroj`, k paragrafu `reserse_souvisejici` s `druh: "regulatori"`): ÚOHS (soutěž, veřejné zakázky), ČNB a finanční arbitr (finanční trh, spory se spotřebiteli), ČTÚ, MZd, ČÚZK; u hospodářské soutěže a veřejné podpory s dopadem na obchod mezi státy EU i Evropská komise (`zdroj: "komise-hs"`, `predpis: "SFEU čl. 101"`, `"SFEU čl. 102"`, `"SFEU čl. 107"`, `"nařízení 1/2003 čl. 7"`, `"nařízení 139/2004 čl. 8"`; podle podniku nebo případu `cislo: "AT.39563"`, karty případů `kategorie: "pripad"` – např. veřejná podpora pro český podnik: query s názvem podniku a `"Czechia"`), u digitálních platforem `zdroj: "dma"` (`predpis: "DMA čl. 6"`); u ochranných známek, patentů, užitných a průmyslových vzorů rozhodnutí ÚPV, předsedy ÚPV o rozkladu a soudů (`zdroj: "upv"`, `predpis` např. `"441/2003 §4"`, `"441/2003 §7"`, `"527/1990 §3"`, `"478/1992 §1"`, `"207/2000 §2"`; zák. č. 441/2003 Sb. platí od 1. 4. 2004, dřív zák. č. 137/1995 Sb.) | Při nejistotě požádej uživatele o upřesnění | — |
| `mistni` (místní předpisy obce nebo kraje: noční klid, veřejný pořádek, místní poplatky, požární řád, odpady, tržní řád, reklama, akce na veřejném prostranství) | Zák. č. 128/2000 Sb. **§ 10** (obec ukládá povinnosti v samostatné působnosti obecně závaznou vyhláškou, písm. a) veřejný pořádek, b) sportovní a kulturní podniky, c) čistota a veřejná zeleň, d) stanoví-li tak zvláštní zákon), **§ 84 odst. 2 písm. h)** (zastupitelstvo vydává obecně závazné vyhlášky), **§ 12** (vyhlášení a účinnost podle zákona o Sbírce právních předpisů ÚSC); zák. č. 565/1990 Sb. **§ 14** (odst. 1: obec zavádí poplatek obecně závaznou vyhláškou; odst. 2: povinně sazba, lhůta ohlášení a splatnost; odst. 3: osvobození, úlevy aj.), **§ 4** (poplatek za užívání veřejného prostranství: předmět – mj. zařízení pro prodej a služby, reklamní zařízení, kulturní, sportovní a reklamní akce; sazba až 10 Kč za m² a den, u prodejních a reklamních zařízení a atrakcí až desetinásobek); u nočního klidu zák. č. 251/2016 Sb. **§ 5 odst. 7** (do 31. 12. 2021 odst. 6 – starší vyhlášky a Sbírka citují odst. 6). **Nařízení obce** (přenesená působnost): zák. č. 128/2000 Sb. **§ 11 odst. 1** (jen na základě zákonného zmocnění a v jeho mezích), **§ 102 odst. 2 písm. d)** (vydává rada obce, kde rada není, zastupitelstvo – odst. 4); zmocnění např. zák. č. 455/1991 Sb. **§ 18** (tržní řád: místa pro prodej zboží a poskytování služeb mimo provozovnu – tržiště; odst. 4 zákaz některých forem prodeje mimo provozovnu v obci nebo její části), zák. č. 40/1995 Sb. **§ 2 odst. 1 písm. d) a odst. 5** (zákaz reklamy na veřejně přístupných místech mimo provozovnu jinak než reklamním zařízením: nařízení stanoví místa, dobu, druhy komunikačních médií a akce, na které se zákaz nevztahuje). **Zábor komunikace:** zák. č. 13/1997 Sb. **§ 25** (zvláštní užívání vyžaduje povolení silničního správního úřadu se souhlasem vlastníka komunikace, případně policie; odst. 6 písm. c) mj. reklamní zařízení, stánky a prodejní zařízení, písm. d) akce, které mohou ohrozit bezpečnost nebo plynulost provozu; od 1. 1. 2027 se § 25 mění) – zaplacení poplatku podle § 4 zák. č. 565/1990 Sb. povolení nenahrazuje; **alkohol na akci:** zák. č. 65/2017 Sb. **§ 11 odst. 1 a odst. 2 písm. e)** (zákaz prodeje a podávání alkoholu ve stánku kromě stánku s občerstvením a příležitostného prodeje), **§ 14 odst. 1** (příležitostný prodej, výslovně ochutnávka vína), **§ 11 odst. 5** a **§ 17** (obec omezí vyhláškou); **sankce:** zák. č. 251/2016 Sb. **§ 4 odst. 1–3** (porušení nařízení nebo OZV, pokuta do 100 000 Kč pro fyzické i právnické osoby) | Vyhlášky dané obce účinné k rozhodnému dni (`reserse_usc` s `vydavatel` nebo `ico` a `platne_k`, fulltext `query`); vyhlášky podle zmocnění (`reserse_usc` s `predpis`, k paragrafu `reserse_souvisejici` s `druh: "usc"`, u konkrétní obce s `vydavatel` nebo `ico` a `platne_k`, např. `query: "565/1990 §14"`, `druh: "usc"`, `vydavatel: "Brno"`; výpis rozlišuje „zákonné zmocnění“ a „jen citace v úvodní větě“); rozhodnutí MV o pozastavení účinnosti a nálezy ÚS (`druh: "akt"`); Věstník vlády pro orgány krajů a obcí (`reserse_regulator`, `zdroj: "mv"`); nařízení obce (`reserse_usc` s `druh: "nařízení"` a `vydavatel`, fulltext „tržní řád“, „reklama“); na úrovni 2 důvodové zprávy ke zmocňovacím zákonům (`reserse_souvisejici` s `druh: "duvodove_zpravy"`, např. k § 5 zák. č. 251/2016 Sb.) – metodika MV k místním předpisům v databázi není; **Statut** statutárního města (příslušnost magistrátu a městských částí jako silničního správního úřadu a správce poplatku: `reserse_usc` s `vydavatel` a `query: "statut"`, pak `hledat`) | Vždy urči obec (u stejných názvů IČO nebo kraj), místo (ulice, městská část) a rozhodný den. U akce na veřejném prostranství projdi vyhlášky (veřejný pořádek, noční klid, alkohol, poplatky) **i nařízení** (tržní řád, reklama) a zábor. Sbírka ÚSC vychází od 1. 1. 2022; starší vyhláška, která do ní nebyla vložena, ve zdroji chybí – uveď to jako omezení. Stav platnosti je podle Sbírky ke dni stažení. **Platné znění vyhlášky s mnoha změnami:** úplná znění obce nevydávají. Použij `reserse_dokument` s `usc:<základní vyhláška>` a `datum` (rozhodný den): vrátí základní text a za ním změny účinné do toho dne v pořadí účinnosti s řetězcem změn (pozdější změny a zrušení uvede zvlášť); v dlouhém složeném znění hledej `hledat` (např. `"příloha"`, `"čl. 3"`, název ulice) a u nahrazovaných příloh použij poslední změnu. Řetězec změn je z vazeb Sbírky (odvozené s hvězdičkou), přesto ho ověř: v nejnovější změně zkontroluj úvod („ve znění …“); pro kontrolu i `reserse_usc` s `vydavatel` (příp. `platne_k`) a `query` s číslem základní vyhlášky (např. `"11/2017"`). Co nejde ověřit, uveď jako omezení. **Budoucí den** (akce, poplatek od 1. 1.): `platne_k` zná jen předpisy vyhlášené do stažení dat (`reserse_stav`), pozdější v datech nejsou (výstup na to u data po stavu dat upozorní) – uveď stav dat a doporuč ověření ve Sbírce před akcí. **Statutární města:** vydavatelem ve Sbírce je město (`vydavatel: "Brno"`), ne městská část nebo obvod (`"Brno-střed"` vrátí chybu); městská část bývá v předpisech správcem poplatku, adresátem ohlášení nebo územím v příloze – hledej ji v textu (`query`). **Velmi dlouhé složené znění** (tržní řády velkých měst s desítkami změn): (1) `hledat` ulici nebo lokalitu v základním textu, (2) `hledat` označení části, jak ho citují změny (např. `"hlavě C"`, `"článku 7"`), (3) výskyt uvádí, ze které změny pochází; nejpozdější změna má přednost; nejvýš 20 výskytů na volání, pokračuj s `offset`. Tržní řády rozlišují tržiště, tržní místa, **předsunutá prodejní místa** (stánek přímo před provozovnou, hledej `"předsunut*"`) a restaurační zahrádky. Když `reserse_souvisejici` `"565/1990 §4"` s `druh: "usc"` nic nenajde, Sbírka vede zmocnění poplatkové vyhlášky jen k § 14: použij `reserse_usc` s `predpis: "565/1990 §14"` nebo fulltext „poplatek za užívání veřejného prostranství“. Akty MV a ÚS (`druh: "akt"`) hledej s `query` = název obce (vydavatelem je MV nebo ÚS) | 6. 12. 2026; § 4 zák. č. 565/1990 Sb., § 11 a § 102 zák. č. 128/2000 Sb., § 18 zák. č. 455/1991 Sb., § 2 zák. č. 40/1995 Sb., § 25 zák. č. 13/1997 Sb., § 5 zák. č. 251/2016 Sb. 7. 12. 2026; zák. č. 65/2017 Sb. § 11, 14, 17 a § 4 zák. č. 251/2016 Sb. 8. 12. 2026 |
| `aml` (doplňková strategie k `custom` a `vendor`: opatření proti legalizaci výnosů, sankce) | Zák. č. 253/2008 Sb. (AML zákon) podle otázky (`reserse_paragraf`, `reserse_hledat`); směrnice (EU) 2015/849 (`reserse_eu`) | Metodické pokyny, stanoviska a rozhodnutí o přestupcích FAÚ (`reserse_regulator`, `zdroj: "fau"`), stanoviska a dohledová sdělení ČNB (`zdroj: "cnb"`); k paragrafu `reserse_souvisejici` s `druh: "regulatori"` | Rozhodnutí FAÚ jsou ilustrace praxe; metodické pokyny FAÚ nejsou závazné. Ustanovení AML zákona ověřuj podle platného znění a Legislativního procesu (časté novely) | — |
| `energie` (doplňková strategie k `vendor`, `tax` a `custom`: ceny energií, změna dodavatele a výpověď smlouvy, licence, sankce ERÚ) | Energetický zákon 458/2000 Sb.: **§ 3 odst. 3** (podnikat v energetických odvětvích lze jen na základě licence ERÚ; kdy se licence vyžaduje vždy, např. výroba elektřiny ve výrobně nad 100 kW propojené se soustavou), **§ 4** (druhy a doba licencí), **§ 11a odst. 4** (jednostrannou změnu ceny nebo podmínek dodávky elektřiny či plynu oznámit spotřebiteli a podnikající fyzické osobě nejpozději 30. den před účinností, s poučením o právu změnu odmítnout a vypovědět), **odst. 5** (neoznámená změna nevyvolá účinky, ledaže se jí zákazník dovolá), **odst. 6** (výpověď bez postihu kdykoli do 10. dne před účinností změny), **odst. 7** (právo výpovědi nevzniká, je-li důvodem změny zvýšení regulované složky ceny, daní nebo poplatků nebo změna právního předpisu), **§ 11c odst. 1–3** (spotřebitel u smlouvy na dobu určitou s automatickým prodloužením: výpověď bez postihu do 20. dne před uplynutím, oznámení dodavatele 30 dnů předem, jinak smlouva na dobu neurčitou), **§ 11c odst. 4** (smlouvu na dobu neurčitou lze vypovědět s výpovědní dobou 3 měsíce od prvního dne měsíce po doručení výpovědi; k delší výpovědní době pro spotřebitele nebo zákazníka, který smlouvu uzavírá adhezním způsobem, se nepřihlíží), **§ 11cc** (spotřebiteli a podnikající fyzické osobě nelze sjednat smluvní pokutu za povinnost odebírat po určitou dobu, ledaže jde o smlouvu s pevnou cenou – pak nejvýš 40 % součinu ceny bez daní a průměrné denní spotřeby za každý den; zákaz náhrady škody vedle pokuty, jiného zajištění a odstupného mimo pevnou cenu – odst. 1, 2, 3, 7, 8), **§ 28 odst. 1 písm. e)** (zákazník má právo na bezplatnou volbu a změnu dodavatele elektřiny nebo agregátora), **§ 17 odst. 6 písm. d)** (ERÚ rozhoduje o regulaci cen), **§ 17 odst. 7** (spory, které rozhoduje ERÚ; u sporů o splnění povinností ze smluv podle písm. b) jen se souhlasem všech účastníků), **§ 19a** (regulace cen podle metodiky cenové regulace; **odst. 2** cena související služby v elektroenergetice = cena přenosu nebo distribuce včetně ceny za systémové služby, za provoz nesíťové infrastruktury a složky na podporu podporovaných zdrojů, od 1. 1. 2027 i ceny za kapacitní mechanismus), **§ 91a odst. 1 písm. a)** (přestupek podnikání bez licence) a **odst. 9** (pokuta do 15 000 000 Kč, u vyjmenovaných přestupků do 50 000 000 Kč nebo 1 000 000 Kč), **§ 91d** (přestupky podle zákona projednává ERÚ); zák. o cenách 526/1990 Sb. **§ 3 odst. 3** (cenový výměr ve formě opatření obecné povahy), **§ 18e odst. 1** (ERÚ reguluje ceny v energetice); vyhl. č. 408/2015 Sb., o Pravidlech trhu s elektřinou: **§ 33** (oznámení o změně dodavatele podává operátorovi trhu nový dodavatel nejdříve 3 měsíce a nejpozději v 10.00 hodin desátého pracovního dne před dnem zahájení dodávky), **§ 36** (stávající dodavatel může do 18.00 hodin pátého pracovního dne požádat o ukončení procesu změny, nezanikne-li k datu změny závazek ze smlouvy s ním nebo projeví-li zákazník písemně vůli proces ukončit; nový dodavatel pak změnu potvrdí, jen zanikne-li závazek nebo má-li sjednanou změnu bez ohledu na něj); **§ 11a odst. 10** (právo na obsah smlouvy do 15 dnů), **§ 11a odst. 6 věta druhá** (lhůta k výpovědi zachována odesláním); **§ 17 odst. 7 písm. e)** (ERÚ rozhoduje spory na návrh spotřebitele nebo podnikající fyzické osoby); **§ 91 odst. 5 písm. f)** a **odst. 17 písm. b)** (přestupek dodavatele: vyúčtování vyšší ceny než sjednané či změněné podle § 11a odst. 4; pokuta do 50 mil. Kč nebo 1 % obratu); u právnické osoby jako odběratele **§ 1752 OZ** (Rada ERÚ ho používá i u cen) | Cenové výměry a cenová rozhodnutí účinné k rozhodnému dni (`reserse_eru` s `platne_k` a `odvetvi`; ⚠ u aktu, k jehož dni je účinný i pozdější akt se stejným předmětem, nebo u konce účinnosti odvozeného jen jako horní mez); konkrétní bod, sazbu nebo zrušovací ustanovení v dlouhém výměru najde `reserse_dokument` s `hledat` (např. `"zrušuje se"`, `"distribuce"`, `"účinnosti dnem"`), pak čti od nalezeného `offset`; výkladová stanoviska, metodiky a FAQ ERÚ (`reserse_metodika`, `zdroj: "eru"`); pravomocná rozhodnutí ERÚ (`reserse_eru`, `druh: "rozhodnuti"` nebo `"prestupky"`, k paragrafu `reserse_souvisejici` s `druh: "eru"`); judikatura NSS (soudní přezkum rozhodnutí ERÚ); složka POZE placená zákazníkem je v cenovém výměru k regulovaným cenám (např. CV 11/2026 bod 5.1.2) – `odvetvi: "POZE"` vrací výměry podpory výrobcům | Regulované ceny jsou v cenových výměrech (od 2025) a cenových rozhodnutích (do 2024), ne v zákoně: vždy urči rozhodný den a odvětví. Změnový akt platí spolu se změněným. Konec účinnosti eviduje databáze jen odvozeně (zrušení, nástupnický akt, přechodné ustanovení zák. č. 265/2024 Sb. – cenová rozhodnutí vydaná před 2025 nejpozději 31. 12. 2025); u nejistých (⚠) ověř na webu ERÚ. Rozhodnutí ERÚ jsou ilustrace správní praxe, ne precedenty; z rozhodnutí sporů ERÚ zveřejňuje jen vybraná se zásadním významem (`reserse_eru` s `druh: "zasadni_vyznam"`, hlavně 2020–2022). Vyhlášky ERÚ jsou ve Sbírce zákonů (`reserse_paragraf`). **Druh zákazníka rozhoduje:** ochrana podle § 11a odst. 4–6 a § 11cc platí jen pro spotřebitele a podnikající fyzickou osobu (u elektřiny odebírající z hladiny nízkého napětí, u plynu s roční spotřebou do 630 MWh – § 11a odst. 1), § 11c odst. 1–3 jen pro spotřebitele; právnické osobě zůstává hlavně § 11c odst. 4 věta druhá (adhezní smlouva), § 28 odst. 1 písm. e) a občanský zákoník – vždy zjisti právní formu zákazníka, hladinu napětí a typ smlouvy (doba určitá/neurčitá, pevná nebo dynamická cena). **Struktura regulované ceny:** u elektřiny z hladiny NN čti oba cenové výměry účinné k rozhodnému dni – výměr pro odběratele ze sítí nízkého napětí a výměr s cenami za související službu a ostatními regulovanými cenami (k 1. 1. 2027 CV 12/2026 a CV 11/2026); `platne_k` vrací i výměry, které odběratele netýkají (cena za činnost povinně vykupujícího, záruky původu). Ceny z tabulek uváděj s odkazem na PDF a výhradou převodu (tabulka nástrojů). Stanoviska a FAQ ERÚ mohou citovat dřívější číslování odstavců (např. § 11a) – ověř podle znění k datu stanoviska. **Rozhodný den po stavu dat ERÚ** (`reserse_stav`): pozdější cenové výměry a jejich změny v datech nejsou – uveď stav dat a doporuč ověření ve Věstníku. Odkaz na PDF aktu je na stránce věstníku, na kterou vede odkaz ve výstupu. Starší výkladová stanoviska ERÚ (1/2022, 2/2022) a FAQ citují § 11a podle číslování před zák. č. 87/2025 Sb. (odst. 2–4 = dnešní odst. 4–6) | 5. 12. 2026; § 11a odst. 7, § 11c, § 11cc, § 19a odst. 2 (i k 1. 1. 2027), § 28 odst. 1 písm. e) EZ a § 33 a 36 vyhl. č. 408/2015 Sb. 7. 12. 2026; § 11a odst. 6 a 10, § 17 odst. 7 písm. e), § 91 odst. 5 písm. f) a odst. 17 EZ (k 1. 3. 2027) 8. 12. 2026 |
| `vz` (veřejné zakázky: zda a jak zakázku zadat, předpokládaná hodnota a dělení na části, režimy a limity, dozor ÚOHS, sankce; u veřejného zadavatele i dotazy k smlouvám s dodavateli) | Zák. č. 134/2016 Sb., o zadávání veřejných zakázek (ZZVZ): **§ 2 odst. 1** (zadáním se rozumí uzavření úplatné smlouvy), **§ 4** (odst. 1 veřejný zadavatel – stát, ČNB, státní příspěvková organizace, územní samosprávný celek a jeho příspěvková organizace, písm. e) jiná právnická osoba založená k uspokojování potřeb veřejného zájmu bez průmyslové nebo obchodní povahy, kterou veřejný zadavatel převážně financuje nebo ovládá; odst. 2 dotovaný zadavatel – na nadlimitní nebo podlimitní zakázku použije více než 200 000 000 Kč nebo více než 50 % z veřejných rozpočtů; odst. 3 sektorový zadavatel podle § 151), **§ 16** (předpokládaná hodnota bez DPH, všechna plnění ze smlouvy včetně vyhrazených změn; **odst. 5** stanoví se k zahájení zadávacího řízení, jinak k zadání zakázky; odst. 6 podklady), **§ 17** (provozní jednotky), **§ 18** (zakázka rozdělená na části: součet všech částí, které tvoří jeden funkční celek a jsou zadávány v časové souvislosti, a každá část postupem podle celkové hodnoty; odst. 3 výjimka pro části do 20 % souhrnné hodnoty, z nichž každá je pod částkou podle nařízení vlády), **§ 19** (pravidelně pořizované a trvající dodávky a služby), **§ 20** a **§ 21** (dodávky a služby: úplata za celou dobu smlouvy do 48 měsíců, u delší nebo neurčité doby za 48 měsíců), **§ 25–27** (nadlimitní, podlimitní, malého rozsahu: dodávky a služby do 3 000 000 Kč včetně, stavební práce do 9 000 000 Kč včetně), **§ 31** (zakázku malého rozsahu lze zadat mimo zadávací řízení, ale se zásadami § 6 odst. 1–3), **§ 35** (rozdělit zakázku na části lze, jen pokud se tím neobejdou povinnosti ze zákona) a **§ 101** (části v nadlimitním řízení), **§ 158 odst. 1** (sektorová zakázka pod nadlimitním limitem mimo zadávací řízení), **§ 248** (dozor ÚOHS; odst. 2 ne nad zakázkami malého rozsahu a sektorovými podle § 158 odst. 1, ledaže zadavatel zahájil řízení dobrovolně), **§ 254** (návrh na uložení zákazu plnění smlouvy, mj. uzavřené bez uveřejnění; do 30 dnů od uveřejnění oznámení o uzavření smlouvy, nejpozději do 6 měsíců od jejího uzavření), **§ 264** (zákaz plnění; smlouva je pak neplatná od počátku; výjimky z důvodů veřejného zájmu odst. 3 a 4), **§ 268** (přestupek zadavatele – odst. 1 písm. a) porušení pravidel, které ovlivní nebo může ovlivnit výběr dodavatele, a zadání zakázky; pokuta do 10 % ceny zakázky, nelze-li ji zjistit do 20 000 000 Kč; odst. 5 pokračování v přestupku), **§ 270** (promlčecí doba 5 let, odpovědnost zaniká nejpozději 10 let od spáchání; projednává ÚOHS); nařízení vlády č. 172/2016 Sb. (limity pro nadlimitní zakázky na dodávky a služby: 3 491 000 Kč pro zadavatele podle § 4 odst. 1 písm. a)–c), 5 386 000 Kč podle písm. d) a e) a § 4 odst. 2, sektorové 10 773 000 Kč; stavební práce 134 764 000 Kč; **§ 5** část podle § 18 odst. 3 pod 1 995 000 Kč u dodávek a služeb, 24 938 000 Kč u stavebních prací – znění účinné od 1. 1. 2026, limity se novelami mění, ověř znění k rozhodnému dni) | Rozhodnutí ÚOHS a předsedy ÚOHS o rozkladu (`reserse_regulator`, `zdroj: "uohs"`, `kategorie: "rozhodnuti"`): hlavně fulltext podle předmětu a pojmů („funkční celek“, „časová souvislost“, „obcházení“) s `oblast: "vz"` (bez ní výsledky míchají i hospodářskou soutěž), podle potřeby `instance: "2"` (rozhodnutí předsedy o rozkladu) a `vysledek` (např. `"pokuta"`, `"zruseno"`); `predpis: "134/2016 §18"` doplňkově (vazby jsou strojové – § 18 asi 218 dokumentů –, rozhodnutí podle dřívějšího zák. č. 137/2006 Sb. nesou poznámku „převážně k 137/2006 Sb.“); sp. zn. i č. j. v `cislo` (`"S0635/2021/VZ"`, `"R0199/2021"`); výrok a pasáže v dlouhých rozhodnutích najde `reserse_dokument` s `hledat` (`"\"funkční celek\""`); metodiky a vzory MMR (`zdroj: "mmr"`, portál o veřejných zakázkách – dokumenty k zák. č. 137/2006 Sb. mají ⚠ v platnosti, u ostatních ověř datum a předpis); důvodová zpráva k ZZVZ (sněmovní tisk 637/7); judikatura NSS a krajských soudů ve správním soudnictví (úroveň 3) | Nejdřív urči postavení zadavatele (veřejný podle § 4 odst. 1, dotovaný, sektorový) a druh zakázky – závěr na tom stojí, převzaté předpoklady uveď. Rozhodný den viz oddíl Rozhodný den a znění k datu. **Od 1. 1. 2027 mění zák. č. 215/2026 Sb. § 18 odst. 2** (funkční celek „v jedné konkrétní věci nebo v jednom případu“) a § 19 (nový odst. 3: dodávky nebo služby stejného druhu); důvodová zpráva k této změně v databázi není – výklad nového znění označ jako neověřený. ÚOHS nedozoruje zakázky malého rozsahu (§ 248 odst. 2). Rozhodnutí ÚOHS cituj podle oddílu Citace (datum vydání z textu, rozhodnutí o rozkladu) | 7. 12. 2026 (ZZVZ ve znění od 3. 4. 2025, § 18 a § 19 i k 1. 1. 2027; NV č. 172/2016 Sb. ve znění od 1. 1. 2026) |
| `finance` (finanční a platební služby: neautorizované a nesprávně provedené platby, zneužití platebního prostředku, spory spotřebitele s bankou nebo jinou finanční institucí, finanční arbitr; pojištění viz `insurance`, AML viz `aml`) | Zák. č. 370/2017 Sb., o platebním styku (ZPS): **§ 156** (platební transakce je autorizována, dal-li k ní plátce souhlas), **§ 165** (uživatel používá platební prostředek podle rámcové smlouvy a přijme přiměřená opatření na ochranu osobních bezpečnostních prvků – písm. a); bez zbytečného odkladu oznámí ztrátu, odcizení, zneužití nebo neoprávněné použití – písm. b)), **§ 181** (u neautorizované transakce poskytovatel plátce neprodleně, nejpozději do konce následujícího pracovního dne po zjištění nebo oznámení, uvede účet do původního stavu nebo vrátí částku; odst. 3 lhůta neběží při podezření z podvodu oznámeném orgánu dohledu; odst. 4 neplatí, nese-li ztrátu plátce), **§ 182** (plátce nese ztrátu do 50 eur u ztraceného, odcizeného nebo zneužitého prostředku – odst. 1 písm. a), v plném rozsahu při podvodu nebo úmyslném či hrubě nedbalém porušení § 165 – písm. b); odst. 2 a 3 výjimky, nejednal-li podvodně: ztrátu nemohl zjistit, způsobil ji poskytovatel, vznikla po oznámení, chyběly prostředky k oznámení, poskytovatel nepožadoval silné ověření podle § 223 odst. 1 nebo 6), **§ 183–186** (nesprávně provedená transakce, vyhledání; § 186 nesprávný jedinečný identifikátor – transakce je provedena správně podle identifikátoru, poskytovatel jen vyvine úsilí o vrácení), **§ 187** (tvrdí-li uživatel, že transakci neautorizoval, doloží poskytovatel, že byla ověřena, správně zaznamenána, zaúčtována a neovlivněna poruchou, jinak je neautorizovaná; odst. 3 nárok na náhradu škody a vydání bezdůvodného obohacení nevyloučen), **§ 188** (oznámení bez zbytečného odkladu, nejpozději do 13 měsíců od odepsání; při opožděném oznámení a námitce poskytovatele se právo nepřizná – odst. 4), **§ 223** (silné ověření; odst. 2 u plateb přes internet jednorázové prvky propojené s částkou a příjemcem); směrnice (EU) 2015/2366 (PSD2): **čl. 72** (důkazní břemeno; odst. 2 samotné použití platebního prostředku nemusí stačit k prokázání autorizace, podvodu ani hrubé nedbalosti, poskytovatel předloží podpůrné doklady), **čl. 73**, **čl. 74** (odpovědnost plátce; odst. 2 bez silného ověření jen při podvodu); zák. č. 229/2002 Sb., o finančním arbitrovi (ZFA): **§ 1 odst. 1** (spory spotřebitele s poskytovatelem platebních služeb, úvěru, investičních služeb, životního pojištění aj.), **§ 8** (řízení na návrh; podání má na promlčení a prekluzi účinky žaloby), **§ 9** (návrh je nepřípustný, rozhodl-li nebo rozhoduje-li ve věci soud, arbitr nebo rozhodce), **§ 10 odst. 1** (náležitosti návrhu, mj. doklad o neúspěšné výzvě instituce k nápravě), **§ 15** (nález), **§ 16** (námitky do 15 dnů od doručení; rozhodnutí o námitkách je konečné), **§ 17** (nález v právní moci je soudně vykonatelný) | Nálezy a rozhodnutí o námitkách finančního arbitra (`reserse_regulator`, `zdroj: "finarbitr"`; hlavně fulltext podle skutku – vazby na paragrafy a články PSD2 jsou strojové, `predpis: "370/2017 §182"` nebo `"PSD2 čl. 74"` jen doplňkově; `vysledek` podle výroku dokumentu, např. `"vyhoveno,castecne_vyhoveno"` nebo `"zamitnuto"` – projdi obě strany; výsledek celého řízení podle webu arbitra je ve výpisu zvlášť; `cislo: "FA/SR/PS/2337/2022"`; v dlouhém nálezu najde výrok nebo úvahu o hrubé nedbalosti `reserse_dokument` s `hledat`); dohledová sdělení, benchmarky a stanoviska ČNB (`zdroj: "cnb"`, např. dohledové sdělení č. 1/2020 k silnému ověření a smluvní dokumentaci); PSD2 přes `reserse_eu` s `act: "PSD2"` (= směrnice 2015/2366, CELEX 32015L2366), k článku i `reserse_souvisejici` s `query: "PSD2 čl. 72"`; judikatura NS, ÚS a SDEU (úroveň 3); **u bankovní regulace, kapitálového trhu a investičních služeb** (kapitálové požadavky, úvěrové riziko, outsourcing, řízení a odměňování, MiFID II, EMIR, MiCA, PSD2 z pohledu poskytovatele) Q&A a pokyny EBA a ESMA (`reserse_regulator` se `zdroj: "eba"` nebo `"esma"`, `kategorie: "qa"` pro Q&A, `predpis: "CRR čl. 92"`, `"PSD2 čl. 97"`, `"MiFID II čl. 24"`, `"EMIR"`; vždy i fulltext **anglicky**, `vysledek: "zodpovezeno"` vynechá zamítnuté otázky), u bank v SSM dohledová očekávání ECB (`zdroj: "ecb"`; pro české banky jen nepřímo) | **Nejdřív rozliš autorizovanou a neautorizovanou platbu** (§ 156): platbu, kterou klient sám potvrdil, byť pod vlivem podvodníka, posuzuje finanční arbitr jako autorizovanou a režim § 181–182 se nepoužije (nález FA/SR/PS/2337/2022); u neautorizované rozhoduje hrubá nedbalost a důkazní břemeno poskytovatele (§ 182, § 187, čl. 72 PSD2). Lhůtu 13 měsíců (§ 188) uveď vždy. **Finanční arbitr je orgán mimosoudního řešení spotřebitelských sporů, ne regulátor:** nález rozhoduje spor a po právní moci je soudně vykonatelný (§ 17 ZFA) – v odpovědi ho uváděj jako rozhodovací praxi arbitra (oddíl Formátu výstupu), ne jako správní praxi nebo stanovisko úřadu; arbitr rozhoduje jen spory se spotřebitelem (§ 1). ČNB je orgán dohledu (sdělení a stanoviska jsou nezávazný výklad). **Q&A EBA a ESMA nejsou závazné** (výklad orgánu ke dni odpovědi; archivované odpovídají dřívějšímu znění předpisu), **pokyny EBA a ESMA** jsou „comply or explain“ (čl. 16 nařízení 1093/2010 a 1095/2010; zda je ČNB dodržuje, oznamuje ve Věstníku ČNB) – v odpovědi je uváděj v oddílu Metodika správních orgánů s anglickým citátem a vlastním překladem označeným jako překlad. Dotaz zaměstnance v soukromé věci viz Krok 3 | 7. 12. 2026 (ZPS ve znění od 1. 10. 2025, beze změny i k 1. 1. 2027; ZFA ve znění od 15. 2. 2025; PSD2 v konsolidovaném znění k 17. 1. 2025) |
| `ujma` (újma na zdraví a odpovědnost za škodu: úraz zákazníka, návštěvníka nebo dodavatele na provozovně, pracovní úraz, nároky poškozeného a osob blízkých, souběh s pojištěním odpovědnosti; samotné oznámení pojistné události viz `insurance`) | OZ 89/2012 Sb.: **§ 2900** (prevence: každý si má počínat tak, aby nedošlo k nedůvodné újmě na svobodě, životě, zdraví nebo vlastnictví jiného), **§ 2901** (povinnost zakročit má, kdo vytvořil nebezpečnou situaci nebo nad ní má kontrolu), **§ 2910** (kdo zaviněným porušením zákonné povinnosti zasáhne do absolutního práva, nahradí, co tím způsobil; i porušením § 2900), **§ 2924** (provozovatel závodu nebo jiného zařízení k výdělečné činnosti nahradí škodu z provozu bez ohledu na zavinění; zprostí se, prokáže-li, že vynaložil veškerou péči, kterou lze rozumně požadovat), **§ 2918** (spoluzpůsobení poškozeného: povinnost k náhradě se poměrně sníží, zanedbatelný podíl se nedělí), **§ 2956** (při újmě na přirozeném právu člověka nahradí škůdce škodu i nemajetkovou újmu včetně duševních útrap), **§ 2958** (při ublížení na zdraví peněžitá náhrada vyvažující plně vytrpěné bolesti a další nemajetkové újmy, při překážce lepší budoucnosti i ztížení společenského uplatnění; nelze-li tak určit, podle zásad slušnosti), **§ 2959** (při usmrcení nebo **zvlášť závažném** ublížení na zdraví duševní útrapy manžela, rodiče, dítěte nebo jiné osoby blízké), **§ 2960** (účelné náklady péče o zdraví, o osobu a domácnost poškozeného tomu, kdo je vynaložil, na žádost záloha), **§ 2962** (ztráta na výdělku po dobu pracovní neschopnosti: rozdíl mezi průměrným výdělkem a dávkami), **§ 2971** (nemajetková újma každému, kdo ji důvodně pociťuje jako osobní neštěstí, jen při zvláštních okolnostech – zejména porušení důležité povinnosti z hrubé nedbalosti nebo úmysl ze zavrženíhodné pohnutky); promlčení: **§ 620 odst. 1** (počátek subjektivní lhůty: vědomost o škodě či újmě a o osobě povinné), **§ 636 odst. 3** (u újmy na zdraví neplatí objektivní lhůta 10 a 15 let), subjektivní lhůta § 629 (viz `vendor`); zákoník práce 262/2006 Sb.: **§ 269** (zaměstnavatel nahradí škodu i nemajetkovou újmu z pracovního úrazu vzniklou při plnění pracovních úkolů nebo v přímé souvislosti s ním, i když dodržel předpisy BOZP – odst. 4), **§ 270** (zproštění zcela, je-li jedinou příčinou zaviněné porušení předpisů nebo pokynů BOZP zaměstnancem, s nimiž byl seznámen a jejichž dodržování se kontrolovalo, nebo opilost; zčásti i lehkomyslné jednání – zaměstnavatel pak nese aspoň třetinu; obecnou prevenční povinností se zaměstnavatel bránit nemůže – odst. 4); pojištění odpovědnosti OZ **§ 2861** a **§ 2862** a oznámení **§ 2796** (viz `insurance`) | Metodika NS k náhradě nemajetkové újmy na zdraví (stanovisko **Cpjn 14/2014** ze dne 12. 3. 2014, 63/2014 Sb. rozh. obč., `jud:Cpjn 14/2014`: nezávazná pomůcka k § 2958 – bodové hodnocení bolesti a ztížení společenského uplatnění podle medicínské systematiky; hodnotu bodu a výchozí částky ověř v textu Metodiky a navazující judikatuře NS); ÚS **Pl. ÚS 27/23** (nález ze dne 13. 3. 2024, 101/2024 Sb.: návrh na zrušení věty druhé § 2958 zamítnut, zásady slušnosti jsou součástí § 2958, Metodika je nezávazná pomůcka a soud musí přihlížet k okolnostem případu; nález má documentId `jud:ECLI:CZ:US:2024:Pl.US.27.23.4`, pod spisovou značkou jsou i procesní usnesení); NS **21 Cdo 2736/2020** (rozsudek ze dne 28. 4. 2021: odpovědnost zaměstnavatele za pracovní úraz podle zákoníku práce nevylučuje povinnost jiného subjektu nahradit újmu z téže události podle OZ; poškozený si vybere, plněním jednoho zaniká v rozsahu plnění povinnost druhého); NS **25 Cdo 64/2021** (rozsudek ze dne 15. 7. 2021, 35/2022 Sb. rozh. obč.: nemajetkovou újmu osob blízkých lze přiznat jen podle § 2959 a § 2971, ne podle obecných § 2910 a § 2956); NS **25 Cdo 227/2024** (rozsudek ze dne 22. 8. 2024, pád v prodejně: odpovědnost podle § 2924 je objektivní, ne absolutní; liberace se posuzuje podle toho, jak si provozovatel skutečně počínal, samotný vznik škody ji nevylučuje, přepjaté požadavky na něj klást nelze); vazby k § 2910, § 2924 a § 2959 jsou u NS neúplné – fulltext s citací (`"§ 2924 o. z"`, `"§ 2959 o. z" OR "§ 2959 občanského zákoníku"`) a podle skutku (`"mokrá podlaha"`, „uklouzla“, „prodejna“); rozhodnutí okresních a krajských soudů (od 2020) k výši náhrady jen jako ilustrace – fulltext jen v záhlaví, k paragrafu `reserse_souvisejici` se `soud: "KS,OS"`; komentáře ve zdroji nejsou | **Nejdřív urči vztah poškozeného k firmě a druh činnosti:** vlastní zaměstnanec při plnění pracovních úkolů (§ 269 a násl. ZP), nebo zákazník, návštěvník či zaměstnanec jiného zaměstnavatele (OZ – § 2924 u škody z provozu, jinak § 2910 s § 2900); na tom stojí důkazní břemeno i liberace. Zaměstnanec jiného zaměstnavatele zraněný u nás může žádat kteréhokoli odpovědného (21 Cdo 2736/2020). Výši bolestného a ztížení společenského uplatnění určuje znalecké hodnocení podle Metodiky a úvaha soudu podle zásad slušnosti – před posudkem se k výši nevyjadřuj. Nárok poškozeného obvykle řeší pojistitel odpovědnosti: oznámení podle § 2862 a pojistných podmínek, v řízení postup podle pokynů pojistitele; odpovědnost ani výši poškozenému bez souhlasu pojistitele neuznávej (pojistné podmínky to zpravidla vyžadují – ověř v nich). Náhrada osobám blízkým (§ 2959) jen při usmrcení nebo zvlášť závažném ublížení na zdraví – výklad tohoto pojmu ověř v judikatuře NS | 8. 12. 2026 (OZ ve znění od 1. 1. 2026 a ZP ve znění od 1. 11. 2026, citovaná ustanovení beze změny i k 1. 1. 2027) |
| `ifrs` (metodický dotaz k IFRS přijatým EU) | Text standardu podle tématu (`reserse_ifrs` se `standard`, `odstavec` a `obdobi`; vstupní odstavce podle tematické mapy v `ifrs.md`, oddíl 5). **IAS 8 odst. 10–12** jen když žádný IFRS situaci výslovně neupravuje (pak i spouštěč eskalace); **IAS 8 odst. 30–31** jen u novely přijaté, ale pro období dosud neúčinné; **odst. 41 a násl.** jen u opravy chyby; nařízení (ES) č. 1606/2002 a zákon o účetnictví **§ 19a**, **§ 23a** jen u otázky, kdo musí nebo smí IFRS použít (jinak stačí předpoklad v hlavičce odpovědi) | Basis for Conclusions, příklady a pokyny ([Refer]), agendová rozhodnutí IFRS IC (poslední stupeň se stavem), TRG a PIR ke standardu, rozhodnutí ESMA (EECS) a ECEP letošní i loňský, stav přijetí v EU (EFRAG) | Znění vybírá nástroj podle **začátku účetního období** a účinnosti novel; obsah IFRS Foundation jen jako výňatek (3 000 znaků), parafrázovat; rozdíly CS × EN, české právo a tematická mapa v `ifrs.md` | 9. 12. 2026 (IAS 8 odst. 10–12, 30, 41 ve zněních 2025-07-30 a 2026-03-08) |

Doporučené zdroje k jednotlivým typům dotazů uvádí `zdroj.md` (oddíl „Doporučené zdroje podle typu dotazu“).

**Rozsah vyhledávání**: Na úrovni 3 není počet dotazů na judikaturu ani komentáře předem omezen. Použij tolik cílených dotazů a projdi tolik výsledkových stránek, kolik je nutné k vyčerpání relevantních zdrojů. Zbytečně neopakuj totožné dotazy a průběžně deduplikuj výsledky; plné texty rozhodnutí otevírej podle bodu 4 vyčerpávající kontroly. Na úrovni 1 stačí `reserse_paragraf` (u předpisů EU `reserse_eu`) a Legislativní proces, na úrovni 2 přibudou komentáře (oddíl Úroveň rešerše).

## Vyvolání

```
/zdroj-prava [typ-dotazu] [úroveň]
```

V Claude Code má příkaz předponu pluginu: `/zdroj-prava:zdroj-prava [typ-dotazu] [úroveň]`. Úroveň rešerše 1–3 (oddíl Úroveň rešerše) je nepovinná, např. `/zdroj-prava:zdroj-prava nda 2`; bez ní se skill zeptá.

Běžné typy dotazů:

- `dsr` nebo `data-subject-request` — žádosti subjektu údajů o přístup / výmaz / opravu
- `hold` nebo `discovery-hold` — oznámení litigation hold (zachování dokumentů pro účely sporu)
- `vendor` nebo `vendor-question` — právní dotazy dodavatelů
- `nda` nebo `nda-request` — žádosti o podpis smlouvy o mlčenlivosti (NDA) od obchodních týmů
- `privacy` nebo `privacy-inquiry` — dotazy týkající se ochrany osobních údajů
- `subpoena` — odpovědi na předvolání nebo soudní doručení
- `insurance` — oznámení pojistné události
- `tax` nebo `tax-question` — daňové dotazy (daň z příjmů, DPH, daňový řád a další daně)
- dotazy k energetice (ceny energií, licence, sankce ERÚ) zařaď podle povahy (`vendor`, `tax`, `custom`) a použij doplňkovou strategii `energie` z tabulky strategií; obdobně u opatření proti praní peněz doplňkovou strategii `aml`
- `mistni` — místní předpisy obce nebo kraje (obecně závazné vyhlášky a nařízení: noční klid, veřejný pořádek, místní poplatky, požární řád, tržní řád, reklama)
- `vz` — veřejné zakázky (zda a jak zakázku zadat, dělení na části, limity, dozor ÚOHS a sankce)
- `finance` — finanční a platební služby (neautorizované platby, zneužití karty nebo bankovnictví, spory s bankou, finanční arbitr)
- `ujma` — újma na zdraví a odpovědnost za škodu (úraz na provozovně, pracovní úraz, bolestné a ztížení společenského uplatnění, nároky osob blízkých, souběh s pojištěním odpovědnosti)
- `ifrs` — metodický dotaz k aplikaci IFRS přijatých EU (jak účtovat, oceňovat, vykazovat a zveřejňovat; dopad novely, přijetí v EU); ne české účetní předpisy (vyhláška 500/2002 Sb., ČÚS) – ty jako `custom`; výstup podle osnovy kategorie 12, ne podle obecného Formátu výstupu
- `custom` — použití vlastní šablony

Pokud není zadán žádný typ dotazu, zeptej se uživatele, jaký typ odpovědi potřebuje, a zobraz dostupné kategorie.

> **Poznámka k „litigation hold" v ČR:** Termín *„litigation hold"* je etablovaný operační koncept přejatý z amerického civilního řízení (Federal Rules of Civil Procedure, Rule 37(e)), kde má **formální zákonný základ** a porušení vede k sankcím za spoliation of evidence. **V českém právu není obecná zákonná povinnost uchovávat podklady pro hrozící spor.** Povinnost zachovat nebo předložit podklady vzniká až:
>
> - (a) uložením soudu: ediční povinnost podle **§ 129 odst. 2 OSŘ**, vymahatelná pořádkovou pokutou podle § 53 odst. 1 OSŘ,
> - (b) zajištěním důkazu před zahájením řízení (§ 78–78b OSŘ),
> - (c) v trestním řízení příkazem k uchování dat (§ 7b trestního řádu) nebo výzvou k předložení či vydání věci (§ 78 trestního řádu),
> - (d) ze zákonných uschovávacích lhůt (např. § 31 zákona o účetnictví).
>
> Zničení podkladů po vzniku sporu může soud zohlednit při hodnocení důkazů. Hold je proto hlavně řízení procesního rizika a projev advokátní opatrnosti. Skill používá termín „litigation hold" pro operační jednoduchost, ale při komunikaci s českým protějškem nebo soudem doporuč přesnější označení (např. *„povinnost zachovat dokumenty pro účely případného sporu"*). Typicky se aplikuje, když přijde předžalobní výzva, regulatorní šetření, nebo je důvodné podezření na zahájení řízení.

## Citace právní opory z právní databáze

Vlastní právní databáze připojená přes konektor Zdroj práva je **jediným autorizovaným zdrojem** právních citací pro tento skill. Cíl: aby každá citace zákona, paragrafu nebo rozhodnutí ve výsledné odpovědi byla **přesná, aktuální a dohledatelná** přímo v právní databázi (URL z výstupu nástroje) — žádná halucinovaná citace.

**Co právní databáze dodá do odpovědi:**

- **Přesná zákonná ustanovení** — plné znění relevantních paragrafů a článků v platném znění ke dni odpovědi (např. GDPR čl. 15–22 pro DSR, § 1728–1730 OZ (zejména § 1730 odst. 2) pro předsmluvní odpovědnost a důvěrné údaje u NDA, § 129 odst. 2 OSŘ pro ediční povinnost).
- **Znění k rozhodnému dni** — `reserse_paragraf` s parametrem `datum` (RRRR-MM-DD) vrátí znění účinné k rozhodnému dni, minulé i budoucí (např. ke dni uzavření smlouvy, vzniku daňové povinnosti nebo účinnosti schválené novely). Postup podle oddílu Rozhodný den a znění k datu níže.
- **Judikatura** — rozhodnutí NS, NSS, ÚS a dalších soudů.
- **Odborné komentáře** — ve vlastní databázi zatím nejsou (`reserse_souvisejici` s `druh: "komentare"` vrací „zatím nejsou“); na úrovni 2 a 3 je nahrazuje metodika správních orgánů a důvodové zprávy (oddíl Úroveň rešerše).
- **Metodika správních orgánů** — pokyny, informace a příspěvky KV KDP (GFŘ), rozhodnutí, metodiky a stanoviska ÚOOÚ, výkladová stanoviska, metodiky a časté dotazy ERÚ (`reserse_metodika`). Výklad správního orgánu, ne pramen práva: v odpovědi ho uveď jako postoj orgánu, u pokynů GFŘ a stanovisek ERÚ ověř platnost, u KV KDP cituj jen „Stanovisko GFŘ“.
- **Správní praxe regulátorů** — stanoviska, metodiky a odpovědi na dotazy, rozhodnutí a věstníky ÚOHS, ČNB, FAÚ, Celní správy, MF (Finanční zpravodaj, Cenový věstník), ČTÚ, MZd, MV, MSp, ČÚZK, NÚKIB, MPSV, portálu o veřejných zakázkách, věstníků ministerstev a rozhodnutí ÚPV a soudů ve věcech průmyslového vlastnictví (`reserse_regulator`). Metodiky a stanoviska jsou názor úřadu, rozhodnutí ilustrace praxe – ne pramen práva; v odpovědi je uveď v oddílu Metodika správních orgánů. Kolik rozhodnutí číst celých, viz oddíl Úroveň rešerše (Rozhodnutí úřadů).
- **Praxe orgánů EU** — Q&A, pokyny a stanoviska EBA a ESMA, dohledové příručky ECB, rozhodnutí Komise v hospodářské soutěži, veřejné podpoře, fúzích a podle DMA a karty případů Komise (`reserse_regulator`, zdroje `eba`, `esma`, `ecb`, `komise-hs`, `dma`; převážně anglicky). Q&A a příručky jsou nezávazný výklad, pokyny EBA a ESMA „comply or explain“; rozhodnutí Komise závazná pro adresáta, jinak ilustrace výkladu čl. 101, 102 a 107 SFEU (výklad podává SDEU).
- **Rozhodovací praxe finančního arbitra** — nálezy a rozhodnutí o námitkách (`reserse_regulator`, `zdroj: "finarbitr"`). Arbitr je orgán mimosoudního řešení spotřebitelských sporů, ne regulátor: nález rozhoduje konkrétní spor a je soudně vykonatelný (§ 17 zák. č. 229/2002 Sb.); v odpovědi ho uveď zvlášť (Formát výstupu), ne jako správní praxi.
- **Místní předpisy** — obecně závazné vyhlášky a nařízení obcí a krajů a nařízení SVS, ÚKZÚZ a AOPK ČR ze Sbírky právních předpisů ÚSC, účinné k rozhodnému dni (`reserse_usc` s `vydavatel` a `platne_k`). Jsou to právní předpisy: cituj je v Právní opoře s vydavatelem, číslem a odkazem do Sbírky.
- **Regulace ERÚ** — cenové výměry a cenová rozhodnutí z Energetického regulačního věstníku účinné k rozhodnému dni a pravomocná rozhodnutí ERÚ (`reserse_eru`). Cenový výměr je opatření obecné povahy (§ 3 odst. 3 zák. o cenách) – cituj ho v Právní opoře s označením, číslem věstníku a bodem; rozhodnutí ERÚ jako správní praxi.
- **Chystané změny** — návrhy novel přes `reserse_souvisejici` (`druh: "legislativni_proces"`). Seznam uvádí novely celého předpisu; zda mění právě citované ustanovení, ověř v textu návrhu.

Šablony obsahují placeholder `{{legal_basis}}` nebo `{{citation}}`, který doplň ověřenou citací ve formátu:

- Zákon: *„§ X zák. č. Y/ZZZZ Sb., o …, ve znění pozdějších předpisů"*; k jinému než dnešnímu dni *„§ X zák. č. Y/ZZZZ Sb., o …, ve znění účinném k DD. MM. RRRR"* (případně „ve znění zák. č. …“ podle poslední novely před rozhodným dnem)
- Nařízení EU: *„čl. X nařízení Evropského parlamentu a Rady (EU) 2016/679 (GDPR)"*
- Judikatura: *„rozsudek NS ze dne DD. MM. RRRR, sp. zn. XX Cdo YYYY/ZZZZ"* (příp. ECLI); publikované rozhodnutí s číslem Sbírky z výstupu nástroje (*„…, 76/2023 Sb. rozh. obč."*, *„rozsudek rozšířeného senátu NSS ze dne 23. 3. 2022, čj. 1 Afs 334/2017-208, č. 4336/2022 Sb. NSS"*, *„nález ÚS ze dne 13. 3. 2024, sp. zn. Pl. ÚS 27/23 (101/2024 Sb.)"*)
- Soudní dvůr EU: *„rozsudek Soudního dvora ze dne 6. 7. 2006, Kittel a Recolta Recycling, C‑439/04 a C‑440/04, EU:C:2006:446, bod …"* (název a ECLI z výstupu `reserse_dokument` s `eu:…`)
- ERÚ: *„cenový výměr ERÚ č. 12/2026 (Energetický regulační věstník 14/2026), bod (1.1)"*, *„rozhodnutí ERÚ č. j. 09434-16/2025-ERU, právní moc DD. MM. RRRR"* (podrobně `zdroj.md`)
- Regulátoři: *„rozhodnutí ÚOHS ze dne DD. MM. RRRR, č. j. ÚOHS-…, sp. zn. ÚOHS-S…, ve spojení s rozhodnutím předsedy ÚOHS o rozkladu ze dne …, č. j. …, právní moc DD. MM. RRRR"* (datum vydání: výpis ho u ÚOHS uvádí jako „vydáno …“ z textu rozhodnutí, právní moc zvlášť – před citací ho přesto ověř v textu; rozhodnutí o rozkladu připoj vždy, když existuje), *„stanovisko ČNB RS2026-02 (Správa majetku srovnatelná s obhospodařováním) ze dne …"*, *„rozhodnutí ÚPV ze dne …, č. j. O-…/…/ÚPV, sp. zn. O-…"*, *„Pokyn GFŘ D-… (Finanční zpravodaj 5/2019)"* (podrobně `zdroj.md`)
- Finanční arbitr: *„nález finančního arbitra ze dne 27. 6. 2024, č. j. FA/SR/PS/2337/2022 – 61, sp. zn. FA/SR/PS/2337/2022"*, *„rozhodnutí finančního arbitra o námitkách ze dne …, č. j. FA/SR/PS/…"*; starší nálezy (zhruba do 2018) podle evidenčního čísla: *„nález ze dne …, ev. č. FA/…/RRRR, sp. zn. FA/PS/…"* (podrobně `zdroj.md`)
- Místní předpis: *„obecně závazná vyhláška obce Drslavice č. 1/2023, o nočním klidu (Sbírka právních předpisů ÚSC, https://sbirkapp.gov.cz/detail/…)"*
- Komentář: *„Příjmení, I., Příjmení, I. a kol. Název. Komentář. X. vydání. Místo: Nakladatel, rok, komentář k § XXX"* (komentáře ve vlastní databázi zatím nejsou; formát citace metodiky a důvodové zprávy uvádí `zdroj.md`)

**Rozsah rešerše**: určuje zvolená úroveň (oddíl „Úroveň rešerše“). Pro úroveň 3 platí znění v sekci „Povinná vyčerpávající kontrola judikatury a komentářů (úroveň 3)“ výše.

### Rozhodný den a znění k datu (`datum`)

Bez `datum` vrací `reserse_paragraf` znění účinné dnes. Na otázku, která se týká jiného dne, ale může dopadat jiné znění. Rozhodný den proto urči u každého dotazu (Krok 4) a `datum` použij, kdykoli se liší od dneška:

| Situace | Rozhodný den (`datum`) |
|---|---|
| Skutkový děj v minulosti (uzavření smlouvy, vznik škody, porušení povinnosti, doručení, výpověď) | den děje. Které znění se na vztah použije, určují přechodná ustanovení novel (u některých vztahů se dál řídí předpisem účinným při jejich vzniku) – ověř je |
| Daně | den rozhodný pro daň: u DPH den uskutečnění plnění nebo vzniku nároku na odpočet, u daně z příjmů zdaňovací období – které znění se na ně použije, určují přechodná ustanovení novely (často se dosavadní znění použije ještě za období započaté před účinností novely); u daňového řádu den úkonu nebo běhu lhůty |
| Posouzení minulého jednání (přestupek, správní delikt, sankce, porušení povinnosti) | den jednání. Odpovědnost za přestupek se posuzuje podle zákona účinného v době spáchání, podle pozdějšího jen je-li pro pachatele příznivější (§ 2 odst. 1 zák. č. 250/2016 Sb., čl. 40 odst. 6 Listiny): ověř znění k oběma dnům |
| Budoucí znění (příprava smlouvy, procesu nebo formuláře na změnu; upozornění „Pozor: ve znění účinném od … se … mění“) | den účinnosti novely z upozornění nebo z Legislativního procesu |
| Lhůta nebo stav, který trvá přes změnu předpisu | den počátku i dnešek (nebo konec lhůty); cituj obě znění a přechodné ustanovení |
| Veřejné zakázky (`vz`) | zahájení zadávacího řízení, u zakázky zadané mimo zadávací řízení její zadání – k tomuto okamžiku se stanoví předpokládaná hodnota (§ 16 odst. 5 ZZVZ) a použijí limity nařízení vlády č. 172/2016 Sb. (znění k témuž dni); u přestupku zadavatele den spáchání, tj. zadání zakázky = uzavření smlouvy (§ 2 odst. 1, § 268 odst. 1 písm. a) ZZVZ) |
| Místní předpis k budoucímu dni (akce, poplatek od 1. 1., výjimky z nočního klidu) | den akce nebo počátek období v `platne_k` (`reserse_usc`); data jsou ke dni stažení Sbírky – předpisy vyhlášené později chybí: uveď stav dat a doporuč ověřit Sbírku před akcí |

**Postup:**
1. Urči rozhodný den. Když ho zadání neuvádí a odpověď na něm závisí, zeptej se (Krok 4). Když ho určit nejde, cituj dnešní znění a v Rozsahu rešerše uveď, že znění k rozhodnému dni neověřeno.
2. `reserse_souvisejici` s `druh: "novely"` u klíčového ustanovení: novely s datem účinnosti a `documentId`. Novela účinná mezi rozhodným dnem a dneškem znamená, že znění k rozhodnému dni se od dnešního liší (seznam vychází z konsolidačních vazeb e-Sbírky, mění-li se jen jiná část předpisu, ustanovení v něm není).
3. `reserse_paragraf` s `datum` = rozhodný den. Zkontroluj řádek „znění účinné od … do …“: rozhodný den musí do rozmezí patřit. Hláška „K … předpis ještě není účinný; uvádím první známé znění“ nebo „K … žádné účinné znění není; uvádím poslední znění“ znamená, že znění k tomu dni databáze nemá: citaci k rozhodnému dni označ jako NEOVĚŘENO.
4. Liší-li se znění k rozhodnému dni od dnešního, najdi přechodná ustanovení novely (`reserse_dokument` s `documentId` novely z kroku 2, text „Přechodná ustanovení“ nebo „Přechodné ustanovení“) a podle nich urči, které znění se použije. Důvodová zpráva novely (`druh: "duvodove_zpravy"`) vysvětlí záměr.
5. Ve výstupu uveď rozhodný den, použité znění a novely mezi rozhodným dnem a dneškem (viz Formát výstupu).

**Omezení:** `datum` mění jen znění předpisů ČR v `reserse_paragraf`. Předpisy bez konsolidovaného znění (vyhlášená znění) mají jedno znění. U předpisů EU použij `reserse_eu` s `datum` (konsolidované znění k rozhodnému dni; před prvním českým konsolidovaným zněním nebo u předpisu bez konsolidovaných znění jen nejbližší znění s upozorněním – citaci označ NEOVĚŘENO). Judikatura, metodika a regulátoři se podle data nefiltrují: u metodiky ověř, k jakému znění se vyjadřuje, u judikatury, podle jakého znění soud rozhodoval. Znění starší než první konsolidované znění v e-Sbírce databáze nemá.

**Kontrola před odesláním**: u každé citace ověř podle **znění**, že rozhodující věta odstavce podporuje to, k čemu ustanovení v textu používáš. **Nadpis nestačí:** nadpisy, zejména redakční v hranatých závorkách, často pokrývají jen část obsahu. Tak vznikly chyby u § 1730 a § 2797 OZ, § 128 OSŘ a § 11 zák. č. 110/2019 Sb.
- Čti všechny odstavce a u klíčových ustanovení i sousední paragrafy ve stejné části předpisu.
- Ověř, že předpis nebyl zrušen. Nástroj u zrušeného předpisu upozorní („⚠ ZRUŠENÝ PŘEDPIS“), starší verze ne.
- Je-li rozhodný den jiný než dnešek, ověř znění k němu (`datum`) a novely mezi rozhodným dnem a dneškem (oddíl Rozhodný den a znění k datu). U citace uveď, ke kterému dni znění platí.
- Zkontroluj chystané změny (Legislativní proces) a uveď je v odpovědi.

Nedodá-li právní databáze ověření, označ citaci jako **„NEOVĚŘENO — vyžaduje kontrolu právníkem"**.

> ⚙ **Pro AI agenta — konkrétní postup**:
> 1. **Předpis / paragraf**: `reserse_paragraf` s `query: "{číslo/rok} §{paragraf}"`, u jiného rozhodného dne než dneška i s `datum` (oddíl Rozhodný den a znění k datu); článek předpisu EU přes `reserse_eu`.
> 2. **Výklad (úroveň 2 a 3)**: komentáře ve vlastní databázi zatím nejsou – u každého relevantního ustanovení projdi metodiku (`reserse_metodika` nebo `reserse_souvisejici` s `druh: "metodika"`, u daní GFŘ, u osobních údajů ÚOOÚ a EDPB, u energetiky ERÚ) a důvodovou zprávu (`druh: "duvodove_zpravy"`, oddíly přes `reserse_dokument`). Chybějící komentáře uveď jako omezení.
> 3. **Judikatura (úroveň 3) — povinně veškerá relevantní**: `reserse_souvisejici` s `druh: "judikatura"` (rozhodnutí odkazující na ustanovení) a `reserse_hledat` s `judikatura: true` – dotazy podle právních pojmů, přesných frází a synonym. Projdi všechny stránky výsledků (`page`), deduplikuj podle spisové značky nebo `documentId` a plné texty otevírej podle bodu 4 vyčerpávající kontroly: vždy u NS, ÚS (ve správních věcech i NSS) a u rozhodnutí citovaných v komentáři, ostatní posuď podle právní věty nebo anotace.
> 4. Neomezuj rešerši na prvních 5 nebo 10 výsledků. Parametr `limit` používej pouze pro technické dávkování.
> 5. **Chystané změny**: u klíčových ustanovení `reserse_souvisejici` s `druh: "legislativni_proces"`. Seznam uvádí novely celého předpisu, dotčená ustanovení ověř v textu návrhu.
> 6. **Podle úrovně**: na úrovni 2 judikaturu nevyhledávej; rozhodnutí citovaná v metodice, důvodové zprávě nebo rozhodnutí úřadu (ÚOHS, ERÚ, ČNB, nález finančního arbitra) vypiš s označením „podle metodiky / důvodové zprávy / rozhodnutí …, v databázi neověřeno“; na úrovni 2 i 3 u klíčových ustanovení zkontroluj důvodovou zprávu. Rozhodnutí úřadů předvybírej a čti podle oddílu Úroveň rešerše (na úrovni 2 celá 3–5 nejrelevantnějších).

## Uložení pramenů do systému dokumentů

Platí jen tam, kde máš přístup k souborům (Claude Code, Cowork) a v kořeni pracovní složky jsou složky `00_INBOX/` a `90_SYSTEM/` (systém dokumentů z pluginu system-dokumentu). Jinak tento oddíl přeskoč, chování skillu se nemění.

Nic z toho nevyžaduje přihlašovací údaje ani přihlášení: prameny se čtou jen přes konektor (přihlášení do databáze spravuje jeho server) a ukládají se do místní složky.

**1. Před stažením hledej v systému.** Než pramen stáhneš, podívej se do `50_REJSTRIKY/PRAMENY.md` a `50_REJSTRIKY/KATALOG.md` a hledej spisovou značku nebo číslo předpisu s ustanovením. documentId je v kartách v poli `zdroj_id` (hledání v `30_KARTY/`).
- **Rozhodnutí**, které v systému je, znovu nestahuj: čti `20_TEXT/Dxxxx.md` a cituj jeho ID.
- **Předpis**, který v systému je, jen ověř: zavolej `reserse_paragraf` (u EU `reserse_eu`) a porovnej znění s uloženým. Shoduje-li se, použij uložené ID. Liší-li se nebo je předpis zrušený, ulož nové znění jako nový pramen s `nahrazuje: <ID staršího znění>`.
- **Výpisek z komentáře**, který v systému je, použij. Nový stahuj, jen když potřebuješ jinou pasáž.

**2. Po rešerši ulož každý použitý pramen** jako samostatný soubor `.md` do `00_INBOX/`. Ukládají se jen prameny, které jsi v konverzaci skutečně četl a v odpovědi cituješ:
- **rozhodnutí**: plný text rozhodnutí ze zdroje soudu, u dlouhých všechny části. Text přepiš přesně podle výstupu nástroje, nic nezkracuj ani neparafrázuj. Vynech jen řádky konektoru (`URL:`, seznam částí, „Znaky … z …“, „Pokračování: …“). Anotace, právní věty a publikace databáze nejsou textem rozhodnutí (`zdroj.md` uvádí, jak je zdroj označuje);
- **předpis**: znění paragrafu nebo článku z `reserse_paragraf` nebo `reserse_eu`, se všemi odstavci;
- **komentář**: jen krátký výpisek k řešené otázce (nejvýš několik vět) s bibliografickou citací a odkazem, nikdy celý text (licence);
- rozhodnutí posouzená jen podle právní věty nebo anotace se neukládají; v odpovědi je dál vypiš jako dosud.

Název souboru bez diakritiky a mezer:
- `RRRR-MM-DD_judikatura_SOUD_sp-zn.md` (datum rozhodnutí), např. `2025-06-18_judikatura_NS_23-Cdo-1234-2025.md`,
- `RRRR-MM-DD_predpis_ZAKON_paragraf.md` (den, ke kterému je znění účinné), např. `2026-11-11_predpis_89-2012_par1729.md`,
- `RRRR-00-00_komentar_AUTOR_ZAKON_paragraf.md` (rok vydání komentáře, příjmení prvního autora), např. `2025-00-00_komentar_Hulmak_89-2012_par1729.md`.

Hlavička souboru. Názvy polí jsou pole karty systému dokumentů, nepřekládej je ani neměň:

```
---
typ: judikatura
nazev: Rozsudek Nejvyššího soudu ze dne 18. 6. 2025, sp. zn. 23 Cdo 1234/2025
soud: NS
sp_zn: 23 Cdo 1234/2025
datum: 2025-06-18
zdroj: <původní zdroj pramene: e-Sbírka, NALUS, Sbírka NS, vyhledávač NSS, EUR-Lex, ÚOOÚ, Finanční správa, PSP>
zdroj_id: <documentId z výstupu nástroje>
url: <URL z výstupu nástroje>
stazeno: <dnešní datum RRRR-MM-DD>
pouzito_v: [<kód věci nebo ID dokumentu, ke kterému rešerše patří>]
k_cemu: <k jaké otázce byl pramen použit>
---
<plný text rozhodnutí>
```

- **Předpis:** `typ: predpis`, místo `soud` a `sp_zn` pole `zdroj_predpisu` (např. `zákon č. 89/2012 Sb.`, `nařízení (EU) 2016/679`) a `paragraf` (např. `§ 1729`, `čl. 15`). `datum` je den počátku účinnosti znění, když ho výstup uvádí; jinak dnešní datum, tedy znění účinné ke dni stažení.
- **Výpisek z komentáře:** `typ: komentar`.
  - `nazev`: úplná bibliografická citace komentáře (vzor v sekci Citace a v `zdroj.md`), včetně „komentář k § …“.
  - `autor`: autor nebo první z autorského kolektivu, jak se cituje, např. `Hulmák, M. a kol.`
  - `zdroj_predpisu` a `paragraf`: komentované ustanovení.
  - `datum`: rok vydání ve tvaru `RRRR-00-00`.
  - `zdroj_id`: documentId pasáže komentáře.
- **Soud** uváděj zkratkou (`NS`, `NSS`, `ÚS`, `SDEU`, `KS Ostrava` …), spisovou značku přesně podle rozhodnutí.
- **`pouzito_v`:** kód věci najdeš v `CLAUDE.md` složky (oddíl Kódy věcí) nebo se zeptej uživatele. Když rešerše k žádné věci nepatří, nech `pouzito_v` prázdné.

**3. Zpracuj inbox** skillem `zpracuj-inbox` (plugin system-dokumentu). Skill přidělí ID, z hlavičky předvyplní kartu, doplní shrnutí a obnoví katalog a rejstřík `PRAMENY.md`. U pramenů, které už v systému byly a znovu je cituješ, doplň do jejich karty `pouzito_v`. Když skill `zpracuj-inbox` není k dispozici, soubory nech v `00_INBOX/`, řekni uživateli, ať inbox zpracuje, a prameny cituj zatím bez ID.

**4. Cituj přes ID.** V odpovědi uveď u každého uloženého pramene vedle běžné citace jeho ID: rozhodnutí `(D0123, bod 15)`, předpis `(D0124, § 1729 odst. 1)`, výpisek z komentáře `(D0125)`. ID patří i k položkám v sekcích Právní opora, Přehled relevantní judikatury a Přehled odborných komentářů.

## Workflow

### Krok 1: Určení typu dotazu

Přijměte typ dotazu od uživatele. Pokud je typ nejednoznačný, zobrazte dostupné kategorie a požádejte o upřesnění.

### Krok 2: Načtení šablony

Vyhledejte schválené šablony ve složce `sablony/` tohoto skillu – veřejná verze žádné nemá (formát a pojmenování viz `sablony/README.md`). Šablonu, kterou uživatel přiloží do konverzace, použijte jen jako podklad a upozorněte, že nejde o schválenou šablonu.

**Pokud jsou šablony nakonfigurované:**

- Načtěte odpovídající šablonu pro daný typ dotazu
- Identifikujte požadované proměnné (jméno příjemce, data, konkrétní detaily)

**Typ `ifrs`** šablony nemá: odpověď má vlastní osnovu (kategorie 12, Formát výstupu pro `ifrs`). Upozornění na neschválenou šablonu u něj nepiš a tvorbu šablony nenabízej.

**Pokud žádné šablony nejsou nakonfigurované:**

- Informujte uživatele, že pro tento typ dotazu nebyly nalezeny žádné šablony
- Nabídněte pomoc s vytvořením šablony (viz Průvodce tvorbou šablon níže)
- Poskytněte rozumnou výchozí strukturu odpovědi podle typu dotazu

### Krok 3: Kontrola spouštěčů eskalace

Před vygenerováním jakékoliv odpovědi posuďte, zda tato situace nemá charakteristiky, které by NEMĚLY být řešeny šablonovou odpovědí.

#### Univerzální spouštěče eskalace (platí pro všechny kategorie)

- Věc se týká potenciálního sporu nebo regulatorního šetření
- Dotaz pochází od regulátora, státního orgánu nebo orgánu činného v trestním řízení
- Odpověď by mohla vytvořit závazný právní závazek nebo vzdání se práva
- Věc se týká potenciální trestní odpovědnosti
- Jde o mediálně sledovaný případ nebo je to pravděpodobné
- Situace je bezprecedentní (tým ji dosud neřešil)
- Dotčeno je více jurisdikcí s rozpornými požadavky
- Věc se týká vrcholového vedení nebo členů orgánů společnosti
- **K řešené otázce nelze ve vlastní databázi najít výkladovou oporu** – znění je nejasné nebo sporné a k ustanovení není judikatura, metodika ani důvodová zpráva (chybějící komentáře samy o sobě eskalaci nezakládají) — bez ověřené opory hrozí chybná odpověď.

#### Spouštěče eskalace pro žádosti subjektu údajů

- Žádost se týká údajů nezletilé osoby nebo je podána jménem nezletilé osoby
- Žádost pochází od dozorového úřadu (nikoli od fyzické osoby)
- Žádost se týká údajů, na které se vztahuje litigation hold
- Žadatelem je současný nebo bývalý zaměstnanec s aktivním sporem nebo personální záležitostí
- Rozsah žádosti je neobvykle široký nebo působí jako „fishing expedition"
- Žádost se týká údajů zpracovávaných v jurisdikci se specifickými požadavky
- Žádost se týká zvláštních kategorií osobních údajů (zdraví, biometrické, genetické)
- Odpověď by omezila nebo odložila právo subjektu údajů podle § 11 zák. č. 110/2019 Sb. (omezení je nutné bez zbytečného odkladu oznámit ÚOOÚ)
- Firma je u zpracování jen zpracovatelem nebo společným správcem (čl. 26 a 28 GDPR)

#### Spouštěče eskalace pro litigation hold

- Věc se týká potenciální trestní odpovědnosti
- Rozsah zachování dokumentů je nejasný, sporný nebo potenciálně příliš široký
- Jsou pochybnosti o tom, zda určité údaje spadají do rozsahu
- Existují předchozí holdy pro stejnou nebo související věc
- Hold může významně ovlivnit probíhající obchodní operace
- Hold je v rozporu s regulatorními požadavky na výmaz (posuď výjimku podle čl. 17 odst. 3 písm. e) GDPR)
- Custodian (osoba odpovědná za zachování dokumentů) vznáší námitky proti rozsahu
- Hold vychází z příkazu k uchování dat podle § 7b trestního řádu: okruh informovaných osob omez na nezbytné minimum, vydání příkazu se nesmí prozradit

#### Spouštěče eskalace pro dotazy dodavatelů

- Dotaz se týká sporu nebo potenciálního porušení
- Dodavatel hrozí soudním sporem nebo ukončením smlouvy
- Dotaz se týká regulatorního souladu (nejen smluvních podmínek)
- Odpověď by mohla vytvořit závazný závazek nebo vzdání se práva
- Odpověď by mohla ovlivnit probíhající vyjednávání

#### Spouštěče eskalace pro žádosti o podpis NDA

- Protistranou je konkurent
- NDA se týká utajovaných informací státního orgánu
- Obchodní kontext naznačuje, že NDA má souviset s potenciální M&A transakcí
- Žádost se týká neobvyklého předmětu (trénovací data pro AI, biometrické údaje apod.)
- NDA obsahuje smluvní pokutu nebo omezuje náhradu škody (§ 2048, § 2050 a § 2898 OZ)

#### Spouštěče eskalace pro předvolání / soudní doručení

- **VŽDY vyžaduje kontrolu právníkem** (šablony slouží pouze jako výchozí bod)
- Identifikovány otázky advokátní mlčenlivosti či jiného privilegia
- Dotčena jsou data třetích stran
- Přeshraniční předávání dokumentů
- Nepřiměřená lhůta

#### Spouštěče eskalace pro oznámení pojistné události

- Pojistitel krátí nebo odmítá plnění nebo uplatňuje výhradu práv (§ 2797 odst. 1, § 2800 OZ)
- Oznámení je opožděné nebo neúplné (§ 2796 odst. 1, § 2800 odst. 2 OZ)
- Jde o nárok třetí osoby nebo o souběh pojištění téhož rizika

#### Spouštěče eskalace pro daňové dotazy

- Probíhá daňová kontrola (§ 85 a násl. daňového řádu), postup k odstranění pochybností (§ 89 daňového řádu) nebo jiné řízení se správcem daně, nebo hrozí doměření daně, penále (§ 251 daňového řádu) či pokuta
- Je podezření na zkrácení daně nebo jiný daňový trestný čin (zároveň univerzální spouštěč trestní odpovědnosti)
- Dotaz má zahraniční prvek: mezinárodní zdanění, smlouva o zamezení dvojího zdanění, stálá provozovna, převodní ceny mezi spojenými osobami
- Jde o žádost o závazné posouzení nebo jiné závazné stanovisko správce daně
- Jde o daňovou optimalizaci nebo strukturu, jejímž převažujícím účelem může být daňová výhoda v rozporu se smyslem a účelem předpisu (§ 92 odst. 5 písm. f) daňového řádu)
- Odpověď je podkladem pro opravu minulých daňových tvrzení (dodatečné daňové přiznání) nebo se týká významné částky či více zdaňovacích období
- Správce daně odepřel nebo zpochybňuje odpočet DPH pro účast na podvodu nebo pro neprokázaného dodavatele, nebo uplatňuje ručení podle § 109 ZDPH (běží 30denní lhůta k odvolání bez odkladného účinku, § 109 odst. 4 a 5 daňového řádu)

#### Spouštěče eskalace pro veřejné zakázky

- Probíhá nebo hrozí šetření či řízení ÚOHS, podnět konkurenta, námitky nebo návrh na přezkoumání úkonů zadavatele
- Smlouva už je uzavřená nebo se plní (riziko zákazu plnění a neplatnosti podle § 254 a § 264 ZZVZ, přestupku podle § 268)
- Postavení zadavatele je nejasné (veřejný, dotovaný, nebo sektorový zadavatel; relevantní činnost)
- Zakázka je hrazena z dotace, zejména z fondů EU (podmínky poskytovatele, riziko finanční opravy)
- Jde o dělení zakázky nebo výjimku ze zákona, kterou ÚOHS v podobných věcech posoudil jako obcházení
- Dotaz se týká změny uzavřené smlouvy na veřejnou zakázku

#### Spouštěče eskalace pro finanční a platební služby

- Spor s bankou nebo jinou finanční institucí o vyšší částku nebo hrozí řízení u finančního arbitra či soudu
- Je podezření na trestný čin (podvod, phishing) nebo jde o součinnost s policií (zároveň univerzální spouštěč)
- Běží nebo končí lhůta (13 měsíců podle § 188 ZPS, 15 dnů na námitky proti nálezu arbitra)
- Firma je sama poskytovatelem platebních nebo finančních služeb, nebo jde o její dohledovou povinnost vůči ČNB
- Klient není spotřebitel (finanční arbitr nerozhoduje) nebo jde o přeshraniční platbu

#### Spouštěče eskalace pro újmu na zdraví a odpovědnost za škodu

- Poškozený uplatnil nárok písemně nebo přes advokáta, hrozí žaloba, nebo probíhá trestní či přestupkové řízení (zároveň univerzální spouštěč)
- Těžká újma, trvalé následky nebo úmrtí; nároky osob blízkých (§ 2959, § 2971 OZ)
- Pracovní úraz vlastního zaměstnance (odpovědnost podle § 269 a násl. zákoníku práce bez ohledu na dodržení předpisů BOZP)
- Pojistitel odpovědnosti plnění odmítá nebo krátí, nárok přesahuje limit pojistného plnění, nebo pojištění chybí
- Poškozeným je nezletilý nebo zaměstnanec jiného zaměstnavatele (souběh odpovědnosti)
- Odpověď by uznala odpovědnost nebo výši náhrady (uznání dluhu, vzdání se práva)

#### Spouštěče eskalace pro IFRS (`ifrs`)

Spouštěč posuzuj podle fakt dotazu, ne podle tématu: nastává, jen když na takovém úsudku závěr skutečně stojí.

- Významný úsudek s materiálním dopadem (očekávané úvěrové ztráty, ocenění v úrovni 3, alokace kupní ceny, test znehodnocení, IFRS 17, zajišťovací účetnictví, doba trvání významných leasingů)
- Standard situaci výslovně neupravuje a závěr stojí na hierarchii IAS 8 odst. 10–12
- Zdroje si odporují (agendové rozhodnutí × rozšířená praxe, české × anglické znění, ESMA × praxe) nebo závěr stojí na rozhodnutí předaném IASB či probíhajícím projektu, jehož stav databáze nezná
- Specifika EU: standard nebo novela v EU nepřijatá, předčasná aplikace, výjimka pro roční kohorty IFRS 17 (čl. 2 nařízení), evropská výjimka (carve-out) v IAS 39
- Vykazující jednotka je regulovaná instituce (banka, pojišťovna, fond) – platí i předpisy ČNB
- Oprava chyby minulých období (IAS 8 odst. 41 a násl.) s možnými právními důsledky
- Závěr závisí na výkladu českého práva (vymahatelnost smlouvy a sankce podle IFRS 16 B34, právo na započtení podle IAS 32 odst. 42)
- Dotaz je mimo rozsah (výrok auditora, nezávislost, daňová optimalizace, čistě české účetnictví): neanalyzuj, odpověz oznámením „Mimo rozsah“

U `ifrs` se postup „Když je detekován spouštěč eskalace“ níže uplatní takto: analýzu dej celou (je to metodický podklad, ne šablonová odpověď), nad ni nadpis „NÁVRH – K POSOUZENÍ SPECIALISTOU NA IFRS NEBO AUDITOREM“ a v Kontrole eskalace uveď, co a proč má kdo posoudit. Když spouštěč nenastal, napiš do Kontroly eskalace jednu větu bez obecných doporučení konzultace. Výslovný dotaz na české právo sám spouštěčem není; je jím, jen když na výkladu českého práva stojí závěr.

#### Dotaz zaměstnance v soukromé věci

Ptá-li se zaměstnanec na vlastní soukromou věc (spor se svou bankou, pronajímatelem, dodavatelem energie apod.), firma ho nezastupuje. Odpověď formuluj jako obecnou orientaci (jaká práva a lhůty zákon dává, kam se obrátit – např. finanční arbitr, ERÚ, ČOI, advokát, poradna), ne jako právní radu ani zastupování, a uveď to v úvodu odpovědi. Spouštěčem eskalace je, když věc směřuje proti firmě, jejímu obchodnímu partnerovi nebo jinému zaměstnanci (střet zájmů), nebo když zaměstnanec žádá o sepsání podání či jednání jeho jménem.

**Když je detekován spouštěč eskalace:**

1. **Zastavte**: Negenerujte šablonovou odpověď
2. **Upozorněte**: Informujte uživatele, že byl detekován spouštěč eskalace
3. **Vysvětlete**: Popište, který spouštěč byl detekován a proč je důležitý
4. **Doporučte**: Navrhněte vhodnou cestu eskalace (senior interní právník, externí právník, konkrétní člen týmu)
5. **Nabídněte**: Poskytněte návrh ke kontrole právníkem (jasně označený jako „NÁVRH -- POUZE PRO KONTROLU PRÁVNÍKEM") namísto finální odpovědi
6. **Prohlubte**: Doporučte úroveň rešerše 3 (oddíl Úroveň rešerše); zvolí-li uživatel nižší, uveďte to v Rozsahu rešerše i v Kontrole eskalace

### Krok 4: Sběr konkrétních detailů

Chybějící údaje a úroveň rešerše (oddíl Úroveň rešerše) zjistěte jednou zprávou a s rešerší začněte až po odpovědi. Když uživatel úroveň i potřebné údaje uvedl, pokračujte rovnou.

U každého typu dotazu patří mezi údaje i **rozhodný den** (den skutkového děje, uzavření smlouvy, spáchání, zdaňovací období nebo den, od kterého má odpověď platit), pokud ho zadání neuvádí a odpověď na něm závisí (oddíl Rozhodný den a znění k datu).

**Žádost subjektu údajů:**

- Jméno a kontaktní údaje žadatele
- Typ žádosti (přístup, výmaz, oprava, přenositelnost, námitka proti zpracování)
- O jaké údaje se jedná
- Aplikovatelná právní úprava (GDPR, zák. č. 110/2019 Sb., jiné)
- Lhůta pro odpověď

**Litigation hold:**

- Název věci a spisová značka
- Custodians (kdo musí dokumenty zachovat)
- Rozsah zachování (časové rozpětí, typy dat, systémy)
- Kontakt na externího právníka
- Datum účinnosti

**Dotaz dodavatele:**

- Název dodavatele
- Referenční smlouva (pokud existuje)
- Konkrétní dotaz, který je řešen
- Relevantní smluvní ustanovení

**Žádost o podpis NDA:**

- Žádající obchodní tým a kontakt
- Název protistrany
- Účel NDA
- Vzájemné nebo jednostranné
- Jakékoliv zvláštní požadavky
- Smluvní pokuta (výše, za každé porušení, nebo strop) a doba trvání mlčenlivosti

**Předvolání, výzva soudu nebo úřadu, soudní doručení:**

- Kdo písemnost vydal (soud, orgán činný v trestním řízení, správce daně, jiný úřad), spisová značka a druh řízení (civilní, trestní, daňové, správní)
- Postavení firmy: účastník řízení, svědek, nebo třetí osoba, které soud uložil sdělit skutečnosti nebo předložit listinu (§ 128, § 129 odst. 2 OSŘ)
- Datum doručení a stanovená lhůta; zda už byla uložena nebo pohrůžena pořádková pokuta
- Přesný rozsah požadovaných informací nebo listin, období a forma předání
- Zda požadované podklady obsahují obchodní tajemství, osobní údaje (i zvláštní kategorie), údaje třetích osob nebo korespondenci s advokátem
- Náklady na splnění (hotové výdaje) a dosavadní komunikace se soudem nebo úřadem

**Oznámení pojistné události:**

- Číslo pojistné smlouvy a pojistitel
- Datum pojistné události a datum, kdy se o ní firma dozvěděla
- Popis události a rozsah následků
- Práva třetích osob (nárok poškozeného)
- Jiná pojištění téhož rizika
- Doklady k události
- Postup a lhůty podle pojistných podmínek

**Daňový dotaz:**

- Druh daně a zdaňovací období (rozhodný den pro znění předpisu)
- Kdo je poplatník nebo plátce a jeho postavení (plátce DPH, daňový rezident, spojené osoby)
- Popis transakce nebo situace, částky a data (uskutečnění plnění, doručení dokladu, platba)
- Doklady (faktury, smlouvy, účetní záznamy)
- Komunikace se správcem daně (výzva, daňová kontrola) a běžící lhůty
- Zahraniční prvek (nerezident, plnění z jiného členského státu nebo do třetí země)
- U odepřeného odpočtu DPH: důvod odepření podle zprávy o daňové kontrole nebo platebního výměru (účast na podvodu, nebo neprokázaný dodavatel), datum doručení výměru, dodavatelé a jak byli prověřeni, zda šlo o stavební nebo montážní práce (§ 92e ZDPH) a jak se platilo (zveřejněný účet, hotovost)

**Veřejná zakázka:**

- Postavení zadavatele (veřejný podle § 4 odst. 1 ZZVZ, dotovaný, sektorový a zda jde o relevantní činnost)
- Předmět (dodávky, služby, stavební práce), předpokládaná hodnota bez DPH a doba plnění
- Související plnění pořizovaná ve stejné době (funkční celek)
- Plánované zahájení zadávacího řízení nebo zadání (rozhodný den, § 16 odst. 5)
- Zdroj financování (vlastní, dotace, fondy EU)
- Už uzavřené smlouvy, probíhající řízení, námitky nebo podnět u ÚOHS

**Finanční a platební služby:**

- Kdo je klientem (spotřebitel, podnikatel, firma) a s jakou institucí je spor
- Druh služby a platebního prostředku (karta, internetové bankovnictví, aplikace, převod)
- Datum a částka transakce, datum odepsání z účtu (lhůta 13 měsíců)
- Jak byla platba potvrzena a kým (text SMS nebo notifikace, co aplikace zobrazila) – autorizovaná, nebo neautorizovaná
- Kdy a jak klient zneužití oznámil, reklamace a odpověď instituce
- Zda jde o soukromou věc zaměstnance (Krok 3)

**Újma na zdraví a odpovědnost za škodu:**

- Datum, místo a průběh události (rozhodný den, počátek promlčení)
- Kdo je poškozený: vlastní zaměstnanec při práci, zaměstnanec jiného zaměstnavatele, zákazník, návštěvník, dodavatel; nezletilý
- Zranění a následky (pracovní neschopnost, trvalé následky), uplatněné nároky a jejich výše, nároky osob blízkých
- Co firma na místě dělala a čím to doloží (úklid a jeho záznamy, značení, pokyny a školení BOZP, kamerový záznam, svědci, záznam o úrazu)
- Pojištění odpovědnosti (pojistitel, číslo smlouvy, limit, zda a kdy byla událost oznámena) a pokyny pojistitele
- Probíhající řízení (policie, inspekce práce, soud) a dosavadní komunikace s poškozeným

**Energetika** (strategie `energie`):

- Kdo je zákazníkem: spotřebitel, podnikající fyzická osoba, nebo právnická osoba; hladina napětí (NN, VN) a distributor, u plynu roční spotřeba
- Typ smlouvy: doba určitá nebo neurčitá, automatické prodloužení, pevná nebo dynamická cena, adhezní nebo individuálně sjednaná
- Rozhodný den (od kdy má odpověď platit, např. 1. 1. nového roku pro regulované ceny)

**Místní předpisy:**

- Obec nebo kraj (u stejných názvů IČO nebo kraj), místo (ulice, městská část) a datum nebo období akce
- Co se na místě děje (prodej, ochutnávka, reklama, ozvučení, alkohol, stánek, zábor komunikace)

**IFRS (`ifrs`):**

- Účetní období a jeho **začátek** (rozhoduje o znění EU; u hospodářského roku i novely účinné mezi 1. lednem a začátkem období); chybí-li, předpokládej období od 1. 1. letošního roku a předpoklad uveď
- Účetní jednotka: emitent s cennými papíry na **regulovaném trhu** (povinně IFRS; na BCPP Prime a Standard Market, ne START a Free Market), nebo dobrovolně; dceřiná společnost v konsolidaci podle IFRS; regulovaná instituce (banka, pojišťovna, fond)
- **Samostatná (individuální), nebo konsolidovaná závěrka**; roční, nebo mezitímní (IAS 34)
- Fakta podle tématu, na kterých závěr stojí (seznam v `ifrs.md`, oddíl 6), např. u softwaru licence on-premise × SaaS, rozsah úprav na míru a kdo jiný je umí; u leasingu výpovědní práva obou stran a **ekonomická sankce** (investice do předmětu nájmu, odnímatelnost, náklady stěhování); u nejistého daňového postupu rozdělení pravděpodobností výsledků, ne jedno číslo
- Co uživatel myslí slovem „komentář“: v českém znění IFRS je to příloha účetní závěrky (notes), ne zpráva vedení (`ifrs.md`, oddíl 3)
- Předčasné použití novely nebo nového standardu (IFRS 18) a záměr ho použít

Na chybějící fakta se zeptej jednou souhrnně; když uživatel neodpoví nebo nemůže, odpověz ve variantách „pokud…, pak…“.

### Krok 5: Vygenerování odpovědi

U `ifrs` se šablona nenaplňuje: odpověď vzniká podle kategorie 12 (bod 11) a Formátu výstupu pro `ifrs`; z výčtu níže pro ni platí ověření každé citace v databázi a popis rozsahu rešerše.

Naplňte šablonu získanými detaily. Zajistěte, že odpověď:

- Používá odpovídající tón (profesionální, srozumitelný, nikoliv přehnaně právnický pro obchodní publikum)
- Obsahuje všechny požadované právní náležitosti pro daný typ odpovědi
- Odkazuje na konkrétní data, lhůty a povinnosti
- Poskytuje jasné další kroky pro příjemce
- Obsahuje příslušná upozornění nebo výhrady
- **Každou právní citaci má ověřenou v právní databázi** (znění všech odstavců, které tvrzení podporují, ne jen nadpis; platnost předpisu; spisová značka rozhodnutí)
- Rozsah odpovídá zvolené úrovni rešerše: na úrovni 3 byla u každého věcného právního závěru prověřena veškerá relevantní judikatura dostupná v právní databázi (plné texty podle bodu 4 vyčerpávající kontroly) a veškeré dostupné odborné komentáře k relevantním ustanovením; na úrovni 2 všechny dostupné komentáře; na úrovni 1 neobsahuje závěr, který neplyne přímo ze znění předpisu
- Obsahuje popis rozsahu rešerše včetně zvolené úrovně a toho, co se na ní neprověřovalo, použitých kritérií relevance a případných omezení úplnosti
- Ve složce se systémem dokumentů jsou použité prameny uložené a citované přes ID (oddíl „Uložení pramenů do systému dokumentů“)

Předložte návrh odpovědi uživateli ke kontrole před odesláním.

#### Pokyny pro přizpůsobení

**Povinné přizpůsobení** -- Každá šablonová odpověď MUSÍ být přizpůsobena o:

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

### Krok 6: Tvorba šablony (pokud šablona neexistuje)

Pokud chce uživatel vytvořit novou šablonu, projděte s ním Průvodce tvorbou šablon (viz níže) a předložte hotovou šablonu ke kontrole. Hotovou šablonu si uživatel uloží sám (veřejná verze pluginu vlastní šablony nepřijímá) a při dalším dotazu ji přiloží do konverzace.

## Kategorie odpovědí

### 1. Žádosti subjektu údajů (DSR)

**Podkategorie**:

- Potvrzení přijetí
- Žádost o ověření totožnosti
- Odpověď o vyřízení (přístup, výmaz, oprava)
- Částečné zamítnutí s odůvodněním
- Úplné zamítnutí s odůvodněním
- Oznámení o prodloužení lhůty

**Klíčové prvky šablony**:

- Odkaz na aplikovatelnou právní úpravu (GDPR čl. 15–22, zák. č. 110/2019 Sb.)
- Konkrétní lhůta pro odpověď (dle GDPR čl. 12 odst. 3 jeden měsíc od přijetí žádosti; prodloužení nejvýš o 2 měsíce je nutné oznámit do 1 měsíce i s důvody)
- Ověření totožnosti jen při důvodných pochybnostech a v nezbytném rozsahu (čl. 12 odst. 6)
- Práva subjektu údajů, včetně práva podat stížnost u dozorového úřadu (čl. 77 GDPR), zejména ve státě obvyklého bydliště, místa výkonu zaměstnání nebo údajného porušení; v ČR je to ÚOOÚ
- Při zamítnutí, i částečném: důvody a poučení o možnosti stížnosti a soudní ochrany do 1 měsíce od přijetí žádosti (čl. 12 odst. 4); u výmazu konkrétní výjimka podle čl. 17 odst. 3 (zejména písm. b nebo e)
- Opakovanou nebo zjevně nepřiměřenou žádost posoudí právník podle čl. 12 odst. 5; nedůvodnost dokládá správce
- Kontaktní údaje pro navazující komunikaci

**Vzorová struktura šablony**:

```
Předmět: Vaše žádost o [přístup k / výmaz / opravu] osobních údajů -- č.j. {{request_id}}

Vážený pane / Vážená paní {{requester_name}},

potvrzujeme přijetí Vaší žádosti ze dne {{request_date}} o [přístup k / výmaz / opravu] Vašich osobních údajů podle [aplikovatelné právní úpravy].

[Potvrzení přijetí / žádost o ověření totožnosti / detaily o vyřízení / důvody zamítnutí]

Věcnou odpověď Vám poskytneme nejpozději do {{response_deadline}}.

[Kontaktní údaje]
[Informace o právech subjektu údajů]

S pozdravem
```

### 2. Litigation hold (zachování dokumentů pro účely sporu)

**Podkategorie**:

- Úvodní oznámení holdu pro custodians
- Připomínka holdu / pravidelné potvrzení
- Úprava holdu (změna rozsahu)
- Uvolnění holdu

**Klíčové prvky šablony**:

- Název věci a spisová značka
- Jasné povinnosti ohledně zachování dokumentů
- Rozsah zachování (časové rozpětí, typy dat, systémy, typy komunikace)
- Zákaz ničení důkazů (spoliation)
- Kontakt pro dotazy
- Požadavek na potvrzení přijetí

**Vzorová struktura šablony**:

```
Předmět: OZNÁMENÍ O POVINNOSTI ZACHOVAT DOKUMENTY -- {{matter_name}} -- Vyžadováno jednání

DŮVĚRNÉ -- PŘEDMĚT ADVOKÁTNÍHO TAJEMSTVÍ
KOMUNIKACE ADVOKÁT--KLIENT

Vážený pane / Vážená paní {{custodian_name}},

toto oznámení obdržíte proto, že můžete disponovat dokumenty, komunikací nebo údaji relevantními pro výše uvedenou věc.

POVINNOST ZACHOVAT DOKUMENTY:
S okamžitou účinností jste povinen / povinna zachovat veškeré dokumenty a elektronicky uložené informace (ESI) týkající se:
- Předmět: {{hold_scope}}
- Časové rozpětí: od {{start_date}} do současnosti
- Typy dokumentů: {{document_types}}

NEMAŽTE, NENIČTE, NEUPRAVUJTE ani nevyhazujte žádné potenciálně relevantní materiály.

[Konkrétní pokyny pro systémy, e-mail, chat, lokální soubory]

Potvrďte prosím přijetí tohoto oznámení nejpozději do {{acknowledgment_deadline}}.

V případě dotazů kontaktujte {{legal_contact}}.
```

### 3. Dotazy k ochraně osobních údajů

**Podkategorie**:

- Odpovědi na dotazy o cookies / trackování
- Dotazy k podmínkám ochrany osobních údajů
- Dotazy k praktikám sdílení dat
- Dotazy týkající se údajů dětí
- Dotazy na přeshraniční předávání

**Klíčové prvky šablony**:

- Odkaz na zásady ochrany osobních údajů organizace
- Konkrétní odpovědi vycházející ze současných postupů
- Odkazy na relevantní dokumentaci k ochraně osobních údajů
- Kontaktní údaje na tým ochrany osobních údajů / DPO

### 4. Právní dotazy dodavatelů

**Podkategorie**:

- Odpověď na dotaz o stavu smlouvy
- Odpověď na žádost o dodatek
- Žádosti o potvrzení souladu s předpisy
- Odpovědi na žádosti o audit
- Žádosti o potvrzení o pojištění

**Klíčové prvky šablony**:

- Odkaz na aplikovatelnou smlouvu
- Konkrétní odpověď na dotaz dodavatele
- Jakékoliv nutné výhrady nebo omezení
- Další kroky a časový rámec

### 5. Žádosti o podpis NDA

**Podkategorie**:

- Zaslání standardní NDA organizace
- Akceptace NDA protistrany (s připomínkami)
- Zamítnutí žádosti o NDA s odůvodněním
- Obnovení nebo prodloužení NDA

**Klíčové prvky šablony**:

- Účel NDA
- Shrnutí standardních podmínek
- Pokyny pro podpis
- Očekávaný časový rámec

### 6. Předvolání / soudní doručení

**Podkategorie**:

- Potvrzení přijetí
- Námitka
- Žádost o prodloužení
- Průvodní dopis k poskytnutí součinnosti

**Klíčové prvky šablony**:

- Spisová značka a jurisdikce
- Konkrétní námitky (pokud existují)
- Potvrzení zachování dokumentů
- Lhůta pro splnění
- Odkaz na seznam privilegovaných dokumentů (pokud aplikovatelné)

**Kritická poznámka**: Odpovědi na předvolání téměř vždy vyžadují individuální kontrolu právníkem. Šablony slouží jako výchozí rámec, nikoli jako finální odpověď.

### 7. Oznámení pojistné události

**Podkategorie**:

- Úvodní oznámení o pojistné události
- Doplňující informace
- Odpověď na výhradu práv (reservation of rights)

**Klíčové prvky šablony**:

- Číslo pojistné smlouvy a období pojistného krytí
- Popis věci nebo události
- Časový přehled událostí
- Požadované potvrzení pojistného krytí
- Pravdivé vysvětlení vzniku a rozsahu následků, práva třetích osob a jiná pojištění téhož rizika (§ 2796 odst. 1 OZ)
- Seznam předložených dokladů
- Postup a lhůty podle pojistných podmínek

**Právní opora**: § 2758 a násl. OZ (pojistná smlouva); oznámení pojistné události podle § 2796 OZ; šetření a textové zdůvodnění výše nebo zamítnutí plnění podle § 2797 OZ, které je oporou i pro odpověď na výhradu práv; splatnost podle § 2798 OZ; snížení plnění při porušení povinností podle § 2800 OZ.

### 8. Daňové dotazy

**Podkategorie**:

- Odpověď na interní daňový dotaz (uplatnění výdajů, odpočet DPH, zdanění plnění)
- Podklad k opravě daňového tvrzení (dodatečné daňové přiznání)
- Odpověď na výzvu správce daně (např. výzva k odstranění pochybností)
- Posouzení lhůt (lhůta pro stanovení daně, lhůta pro uplatnění odpočtu)

**Klíčové prvky šablony**:

- Druh daně, zdaňovací období a dotčený předpis
- Skutkový stav a předpoklady, ze kterých odpověď vychází
- Závěr s ověřenou citací a lhůtami
- Rizika: doměření daně, penále, úroky a pokuty
- Doporučení dalšího postupu, případně konzultace s daňovým poradcem

**Právní opora**: daňový řád (dokazování § 92, lhůta pro stanovení daně § 148, daňová kontrola § 85 a násl., výzva k odstranění pochybností § 89, penále § 251); daňové výdaje podle § 24 a § 25 zák. č. 586/1992 Sb.; odpočet DPH podle § 72 a § 73 zák. č. 235/2004 Sb. Konkrétní úpravu podle druhu daně ověř vždy v platném znění.

**Kritická poznámka**: Odpověď na výzvu správce daně a vše v probíhající daňové kontrole spadá pod spouštěče eskalace. Šablona slouží jen jako výchozí rámec.

### 9. Veřejné zakázky

**Podkategorie**: interní posouzení, zda a jak zakázku zadat (režim, dělení na části); odpověď dodavateli nebo útvaru k zadávání; podklad k vyjádření pro ÚOHS (vždy eskalace).

**Klíčové prvky**: postavení zadavatele a předpoklady, ze kterých odpověď vychází; předpokládaná hodnota a režim k rozhodnému dni (limit podle nařízení vlády); závěr k dělení na části (§ 18 a § 35 ZZVZ) s praxí ÚOHS; rizika (přestupek, zákaz plnění, dotace); doporučený postup a dokumentace.

### 10. Finanční a platební služby

**Podkategorie**: orientace pro zaměstnance nebo klienta k neautorizované platbě; reklamace nebo výzva instituci k nápravě; podklad k návrhu finančnímu arbitrovi.

**Klíčové prvky**: autorizovaná, nebo neautorizovaná platba (§ 156 ZPS); rozdělení ztráty (§ 182) a důkazní břemeno (§ 187, čl. 72 PSD2); lhůty (§ 188 ZPS, § 16 ZFA); praxe finančního arbitra jako rozhodovací praxe ve sporech; další kroky (oznámení, reklamace, arbitr nebo soud).

### 11. Újma na zdraví a odpovědnost za škodu

**Podkategorie**: interní posouzení odpovědnosti a výše nároku; odpověď poškozenému (potvrzení přijetí nároku, předání pojistiteli); podklad pro pojistitele odpovědnosti; posouzení pracovního úrazu.

**Klíčové prvky**: vztah poškozeného k firmě a právní základ (§ 2924, § 2910 s § 2900 OZ, nebo § 269 ZP; souběh); liberace a spoluzpůsobení (§ 2924 věta druhá, § 2918 OZ, § 270 ZP); náhrady (§ 2958 a Metodika NS, § 2960, § 2962, osoby blízké § 2959 a § 2971); oznámení pojistiteli (§ 2862 OZ); promlčení; žádné uznání odpovědnosti ani výše bez pojistitele.

Pro typy `vz`, `finance`, `mistni` a `ujma` schválené šablony zatím nejsou: použij výchozí strukturu z Formátu výstupu a upozorni, že nejde o schválenou šablonu. Typ `ifrs` šablonu nemá a má vlastní osnovu (Formát výstupu pro `ifrs`).

### 12. IFRS – metodický dotaz k aplikaci mezinárodních účetních standardů (`ifrs`)

Prameny k IFRS (text EU, výklad IASB, agendová rozhodnutí, ESMA) ber jen z `reserse_ifrs` a souvisejících nástrojů, ne z webu. Odpověď je **metodický podklad, ne výrok auditora** ani závazné stanovisko; u oblastí s významným úsudkem ji má posoudit specialista na IFRS nebo auditor. Podklady (stupně agendových rozhodnutí, PIR a TRG, rozdíly CS × EN, české právo, tematická mapa, fakta podle tématu) jsou v `ifrs.md`. Výstup má **jen** osnovu Formátu výstupu pro `ifrs` (oddíl Formát výstupu); obecný formát s oddíly Komu, Předmět, Právní opora, judikatura, metodika a komentáře se u `ifrs` nepoužije.

**Úrovně u `ifrs`** (mají přednost před obecným oddílem Úroveň rešerše a Povinnou vyčerpávající kontrolou):
- **1 – text:** znění pro období (bod 2) a text odstavců (bod 3); jen u dohledání textu odstavce, bez výkladu.
- **2 – výchozí:** body 1–11; agendová rozhodnutí k odstavcům, na kterých stojí závěr (u variant každá varianta), Basis for Conclusions k nim, ESMA fulltextem a ECEP letošní i loňský.
- **3 – úplná pro IFRS** (významný úsudek, spouštěč eskalace, revize): navíc povinně **všechna agendová rozhodnutí** k dotčeným odstavcům i ke standardu (u IFRIC a SIC i k podkladovému standardu), Basis for Conclusions, příklady a pokyny k dotčeným odstavcům, **všechna rozhodnutí ESMA (EECS)** ke standardu a **ECEP letošní i loňský**, **TRG a PIR** ke standardu a návrhy novel. Vyčerpávající judikatura k IFRS nepatří; české právo jen podle bodu 10.

Otázku na úroveň (Krok 4) formuluj u `ifrs` podle tohoto vymezení: „1 – text odstavce ve znění pro období; 2 – text, výklad IASB, agendová rozhodnutí a ESMA (doporučeno); 3 – navíc všechna agendová rozhodnutí a rozhodnutí ESMA ke standardu, TRG, PIR a návrhy (bez judikatury)“.

1. **Rozbor dotazu.** Zařaď otázku a podle ní rozsah i délku: mimo rozsah (čistě české účetnictví, daně bez vazby na IFRS, výrok auditora, nezávislost – jen oznámení „Mimo rozsah“, asi 400 slov), jednoduchá (jedno pravidlo bez úsudku, asi 1 500 slov), standardní (1 500–2 500), úsudková nebo vícedílná (nejvýš 3 000). Urči druh otázky (uznání, oceňování, prezentace, zveřejnění, přechod, hierarchie IAS 8, přijetí v EU), standardy (tematická mapa v `ifrs.md`, oddíl 5), začátek účetního období, účetní jednotku a fakta (Krok 4). Pojmy převeď na termíny českého znění EU i anglické termíny IFRS (`ifrs.md`, oddíl 3: „doba trvání leasingu“, „vynětí“, „mimosmluvní závazek“). „Komentář“ v českém znění IFRS = příloha (notes): u dotazu „co uvést v komentáři“ si ujasni, zda jde o přílohu, nebo o zprávu vedení.
2. **Znění pro období (vždy).** `reserse_ifrs` bez `standard` s `obdobi` → znění EU pro období, novely s účinností a stav přijetí v EU podle EFRAG (nepřijaté standardy nelze v závěrce podle IFRS přijatých EU použít; nanejvýš jako vodítko podle IAS 8). `obdobi` zadávej vždy, i u `reserse_souvisejici` (bez něj oba nástroje berou začátek letošního roku a hlavička to uvede); text odstavců ber z `reserse_ifrs`. Hlášky výstupu se `standard`: **„⚠ MIMO KONSOLIDACI“** = povinná novela je jen v pozměňujícím nařízení (nástroj připojí jeho text k odstavci); **„Znění obsahuje novelu, která pro toto období ještě není povinná“** = bez předčasné aplikace cituj text před novelou (`obdobi` dřívější); **„Přijato v EU, účinné až později“** = zvaž předčasnou aplikaci a zveřejnění podle IAS 8 odst. 30–31; **„ve znění … není“** = standard pro období zrušen (IAS 1 od 2027) nebo dosud neúčinný (IFRS 18 pro 2026). Hlášku „Přijato v EU, účinné až později“ vydává i přehled bez `standard` (řádek u každé přijaté, dosud neúčinné novely: vkládá, ruší, mění – „celkem N standardů“ = měněné standardy bez vloženého a zrušeného, v přehledu i v seznamu novel stejně); výstup se `standard` ji upřesní na požadované odstavce. Údaje o znění a novelách uveď v hlavičce odpovědi.
   **Výčet měněných standardů ověř, když na něm závěr stojí.** Než napíšeš, že novela mění standard nebo odstavec, ověř **čl. 1 pozměňujícího nařízení** a nadpisy přílohy („Mění se odstavce …“): `reserse_dokument` s `ifrs:eu/<CELEX>/cs/NARIZENI` a `hledat: "Článek 1"`, příloha s `hledat` čísla standardu. Výčet podle čl. 1 už nástroj bere sám (např. nařízení (EU) 2026/2694 o IFRS 19 vkládá IFRS 19 a mění IFRS 1, 5, 13, 17, 18, IAS 32, 34 a IFRIC 14 – ne IFRS 16 – a u IFRS 18 pro období 2027 vrátí k odst. C2 „⚠ MIMO KONSOLIDACI – novela 2026/2694 mění odst. C2, C5“ s textem z pozměňujícího nařízení); ověření v čl. 1 a v nadpisech přílohy je pojistka, když na tom závěr stojí.
3. **Text standardu (váha 1, závazný).** `reserse_ifrs` se `standard`, `odstavec` (rozsahy, výčty) a `obdobi`; čti i okolní odstavce, aplikační pokyny (příloha B), definice (příloha A) a přechodná ustanovení; hledání pojmu `query` se `standard` a `zdroj: "eu"`. Cituj z textu EU, ne z ifrs.org (edice IASB obsahují i změny, které EU nepřijala). Česky i anglicky cituj tam, kde závěr závisí na formulaci, a **vždy u odstavců se známým rozdílem CS × EN** (`ifrs.md`, oddíl 3: např. IFRS 16 B34, IFRS 15 odst. 26 písm. e), IAS 12 odst. 35, 47, IAS 32 odst. 42, IFRS 18 odst. 24, 41, 53, C4, IAS 8 odst. 30, IAS 34 odst. 10): čti `jazyk: "obe"` a rozdíl uveď. Nástroj u odstavců z tabulky přidá řádek „⚠ České znění se liší od anglického (…)“ – u jiných odstavců ne, jejich rozdíly hledej porovnáním obou znění sám. Definice (příloha A): `odstavec: "A"` (celá příloha) nebo `"definice: doba trvání leasingu"` (jedna definice, pojem v jazyce znění). U každé citace ověř, že číslo odstavce odpovídá tématu. Nadpis u odstavce je nejbližší předchozí nadpis, ne nutně téma odstavce.
4. **Hierarchie IAS 8 (váha 2)** – odst. 10–12 čti a cituj **jen** když žádný IFRS situaci výslovně neupravuje; pak jde i o spouštěč eskalace. Jinak je nevolej.
5. **Výklad IASB (váha 3)** – Basis for Conclusions, Illustrative Examples, Implementation Guidance nejsou součástí standardu: z oddílu „Související“ výstupu vezmi odkazy [Refer] a výňatek načti `reserse_ifrs` s `druh: "zaver"` (`"priklady"`, `"pokyny"`) a `odstavec` (např. `"BC152–BC159"`), nebo `reserse_dokument` s `ifrs:<klíč>#BC156` či s `hledat`. Edice se vybírá podle období (Required = účinné pro rok 2026, od období 2027 Issued). Příklad zadej číslem: `odstavec: "příklad 13"`, `"IE13"` (v dokumentu bez odstavce IE13 vrátí příklad 13) nebo kotvou `#Example-13`; u IFRS 18 příklady s římskou částí `"příklad II-1"` (`#Example-II-1`) a vzorové body přílohy `"Note 2"` (`#Note-2`). Odstavce v oddílech s blokem odkazů pod nadpisem (IFRS 18 C1–C7, 117–125) mají [Refer] z bloku oddílu; chybí-li [Refer] (např. IFRS 18 C8) nebo u výčtu příkladů documentId s kotvou, hledej v dokumentu příkladů či BC `hledat` číslem příkladu („Example 11“) nebo pojmem. TRG (IFRS 15, IFRS 17) a zprávy PIR jsou nezávazný výklad a signál praxe (`ifrs.md`, oddíl 2).
6. **Agendová rozhodnutí IFRS IC (váha 4) – povinně.** `reserse_souvisejici` s `query: "<standard> odst. <odstavec>"` a `druh: "agendove_rozhodnuti"` u odstavců, na kterých stojí závěr – u variant **u každé varianty** (např. IFRS 15 odst. 35 písm. c) a 37 → Right to payment 2018); `reserse_ifrs` s `druh: "agendove_rozhodnuti"` (všechna ke standardu); fulltext `reserse_ifrs` s `query` (anglické pojmy, název rozhodnutí jako frázi v uvozovkách – fulltext v názvech nemusí najít volná slova) a `zdroj: "ifrs"`. **U interpretací (IFRIC, SIC) hledej i rozhodnutí k podkladovému standardu** (IFRIC 23 → IAS 12 a IAS 37, IFRIC 21 → IAS 37). Rozlišuj zdroj vazby: „anotace IFRS Foundation“, „citace v textu rozhodnutí“, „odvozeno“. **Stav:** výstup stupně téhož rozhodnutí slučuje (předběžné `tad-`, ke schválení IASB `adiasb-`, konečné `ad-`, aktualizace `upd-` – `ifrs.md`, oddíl 1): nahoře poslední stupeň se stavem, pod ním řádek „stupně: …“; **cituj poslední stupeň se stavem**, dřívější nanejvýš jako historii. Fulltextem podle názvu doplň rozhodnutí, která odstavec necitují; aktualizace pro IFRS 18 jsou u původních standardů. Rozhodnutí přečti (výňatek s `hledat`) a uveď jeho datum; novější než období → zmiň „dostatečný čas“ na zapracování. Předběžná rozhodnutí a návrhy IASB uváděj jen jako signál. V Rozsahu uveď prověřená vydání IFRIC Update (databáze má vydání do listopadu 2026).
7. **Projekty IASB a PIR.** Ke každému dotčenému standardu `reserse_ifrs` se `standard` a `druh: "materialy"` (seznam PIR, TRG, shrnutí projektů a návrhů novel; s `odstavec` jen materiály, které odstavec citují) a fulltext `query` `"post-implementation review"`, `"exposure draft"` (případně `"Transition Resource Group"`) se `standard` a `zdroj: "ifrs"`. Uzavřený PIR cituj podle zprávy (feedback statement) – např. PIR IFRS 16 uzavřen zprávou 11/2026. **IASB Update (leden 2025 – listopad 2026) a pracovní plán IASB (k 10. 12. 2026) jsou v databázi:** u rozhodnutí předaných IASB (`adiasb-`) výstup uvádí, co IASB rozhodla (datum jednání, potvrzení / odklad / novela, odkaz na položku IASB Update), a stav z plánu; seznam `druh: "materialy"` začíná projekty plánu ke standardu. Cituj s datem; kde výsledek chybí („bez výsledku v IASB Update“, jen plán) a u stavu po těchto datech napiš, že konečný stav databáze nezná, a „stav ověřte na ifrs.org (IASB Update, pracovní plán)“; závěr o tom, co platí, na nich nestav. Příklad: Presentation of Taxes or Other Charges … Applying IAS 12 (IFRS 18) – IASB 19. 5. 2026 rozhodnutí odložila, 7/2026 navrhuje novelu IFRS 18, plán: Exposure Draft 12/2026 – otevřená otázka (`ifrs.md`, oddíl 1).
8. **ESMA (váha 5) – povinně u emitentů.** `reserse_souvisejici` s `druh: "esma"` k odstavci, `reserse_ifrs` s `druh: "esma"` ke standardu (rozhodnutí EECS, ECEP, prohlášení) a **vždy i fulltext** `zdroj: "esma"` s věcnými anglickými pojmy – seznam ke standardu uvádí dokumenty, které standard citují, a aktuální ECEP, ale vazby na odstavce jsou strojové z citací (dokument, který odstavec necituje číslem – např. ECEP k IAS 8 odst. 30 –, v seznamu k odstavci chybí). **ECEP letošní a loňský čti vždy** (`reserse_dokument` s `hledat` pojmy dotazu; ECEP 2026 `ifrs:esma/ecep/2026-ESMA32-2064178921-9738`, ECEP 2025 `ifrs:esma/ecep/2025-ESMA32-2064178921-9254`; pozdější ročníky najdi `druh: "esma"`). U alternativních ukazatelů a měřítek výkonnosti definovaných vedením (IFRS 18 odst. 117–125) i Pokyny ESMA k APM (česky i anglicky) a Q&A ESMA k APM (2775 k IFRS 18 a MPM, 1884): fulltext `zdroj: "esma"` s `"alternativní ukazatele výkonnosti"` nebo `"alternative performance measures"`, text `reserse_dokument`. Texty ESMA jsou bez omezení (`reserse_dokument` s `ifrs:eecs/…`).
9. **Praxe (váha 6)** – EY International GAAP ani publikace Big 4 databáze nemá. Uveď to v Rozsahu; u otázek „kde vykázat“ nebo „jakou metodu zvolit“ i v Závěru. Když standard otázku výslovně neřeší a zdroje ukazují rozdílnou praxi (agendové rozhodnutí bez řešení, předání IASB, projekt IASB), neprohlašuj jednu variantu za jedinou správnou: uveď varianty, z čeho každá vychází, že zvolenou je třeba používat konzistentně jako účetní pravidlo (IAS 8 odst. 13) a že volbu posoudí auditor. Jako náhradu praxe použij rozhodnutí ESMA a dozorců (např. horizont prognózy u odložené daňové pohledávky).
10. **České právo** jen když na něm závěr stojí nebo se na ně uživatel ptá; kontrolní seznam v `ifrs.md`, oddíl 4 (B34 – OZ § 2220 odst. 1 a 2, § 2225 odst. 2, § 2231 × § 2312, 2314, 2315; IAS 32 odst. 42 – započtení a insolvence; IAS 12 – § 21 a § 34 ZDP; IFRIC 23 – § 251, 251a, 252 daňového řádu, NSS 4 Afs 210/2014-57). **Hloubka (na úrovni 2 i 3):** platné znění dotčených ustanovení k rozhodnému dni, budoucí znění a Legislativní proces (`reserse_paragraf`, `reserse_souvisejici`); judikatura **jen vrcholná** (ÚS, NS, NSS, přednostně publikovaná – `jen_publikovana`) a jen tehdy, když je výklad argumentem úsudku podle IFRS. Úplný průchod judikatury podle Povinné vyčerpávající kontroly se nedělá; v Rozsahu uveď počet rozhodnutí k ustanovení a že prošlo jen cílené hledání. Stojí-li na výkladu českého práva závěr podle IFRS, je to spouštěč eskalace: výklad označ k ověření právníkem nebo daňovým poradcem a doporuč samostatnou rešerši typu `vendor`, `tax` nebo `custom`.
11. **Odpověď** podle Formátu výstupu pro `ifrs`. Limity: celkem **nejvýš asi 3 000 slov** bez oddílu Citace (u jednoduché otázky asi 1 500, u standardní 1 500–2 500), **Závěr nejvýš 5 vět nebo číslované body po jedné podotázce (1–2 věty), do asi 150 slov**, **Rozsah a omezení do asi 150 slov** (seznam prověřených zdrojů, ne postup), **6–8 citovaných položek** (ostatní ověřené odstavce jen vyjmenuj čísly). Oddíly bez podstatného nálezu zkrať na 1–2 věty; agendové rozhodnutí rozeber jednou (v Odůvodnění). Odpověď nezmiňuje kroky skillu, nástroje ani `documentId` v textu (documentId patří jen do Rozsahu, je-li potřeba). Citace: česky *„IFRS 16 odst. B34“*, anglicky *„IFRS 16.B34“* (para. B34); znění a odkaz na EUR-Lex jednou na začátku oddílu Citace: *„nařízení (EU) 2023/1803, konsolidované znění ke dni 30. 7. 2025; období od 1. 1. 2026“*; odrážka citace má tvar `- **IFRS 16 odst. B34** (IFRS 16.B34) – CS: „…“ (EN: „…“)`. **Obsah IFRS Foundation (BC, příklady, agendová rozhodnutí, TRG, PIR) parafrázuj** a odkazuj na odstavec a edici (*„IFRS 16 BC156 (Basis for Conclusions, edice 2026 Required)“*); doslovně nanejvýš jednu krátkou frázi (do ~15 slov) v celé odpovědi. Agendové rozhodnutí: *„IFRIC Update, listopad 2019, agendové rozhodnutí ‚Lease Term and Useful Life of Leasehold Improvements‘ (IFRS 16 a IAS 16)“*, u nekonečného stupně se stavem (*„předáno IASB 3/2026, konečný stav neověřen“*). ESMA: *„ESMA, rozhodnutí EECS/0121-03 (výtah ze dne …)“*, doslovně jen krátký úryvek. Text EU smíš citovat doslovně (reprodukce v rámci EHP povolena). Parafrázi požadavku drž blízko textu; nezaměňuj možnost za povinnost. **Kontrola citací před odesláním:** každý doslovný citát (CS i EN) zkopíruj z výstupu nástroje získaného v této rešerši, **nikdy z paměti**, a před odesláním ho znovu porovnej se zdrojovým výstupem (číslo odstavce, písmeno, znění pro období, jazyk); citát, který ve výstupu nenajdeš, znovu načti `reserse_ifrs`, nebo ho nahraď parafrází s odkazem.

## Metodika správy šablon

### Organizace šablon

Šablony jsou organizovány podle kategorií ve složce `sablony/` pluginu. Veřejná verze žádné nemá; podle této metodiky si uživatel připraví vlastní šablonu a přiloží ji do konverzace. Každá šablona by měla obsahovat:

1. **Kategorie**: Typ dotazu, který šablona řeší
2. **Název šablony**: Popisný identifikátor
3. **Případ použití**: Kdy je tato šablona vhodná
4. **Spouštěče eskalace**: Kdy by tato šablona NEMĚLA být použita
5. **Požadované proměnné**: Informace, které musí být pro každé použití přizpůsobeny
6. **Tělo šablony**: Text odpovědi se zástupnými symboly proměnných
7. **Navazující kroky**: Standardní kroky po odeslání odpovědi
8. **Datum poslední revize**: Kdy byla šablona naposledy ověřena z hlediska správnosti

### Životní cyklus šablony

1. **Vytvoření**: Návrh šablony podle osvědčených postupů a podnětů týmu
2. **Revize**: Kontrola a schválení obsahu šablony právním týmem
3. **Publikace**: Přidání do knihovny šablon s metadaty
4. **Použití**: Generování odpovědí pomocí šablony
5. **Zpětná vazba**: Sledování, kdy jsou šablony při použití upravovány, pro identifikaci možných vylepšení
6. **Aktualizace**: Revize šablon při změnách práva, interních předpisů nebo osvědčených postupů
7. **Vyřazení**: Archivace šablon, které již nejsou aplikovatelné

## Průvodce tvorbou šablon

Při pomoci uživatelům s tvorbou nových šablon:

### 1. Definujte případ použití

- Jaký typ dotazu tato šablona řeší?
- Jak často se vyskytuje?
- Kdo je typickým publikem?
- Jaká je typická úroveň naléhavosti?

### 2. Identifikujte povinné prvky

- Jaké informace musí být obsaženy v každé odpovědi?
- Jaké regulatorní požadavky se uplatní?
- Jaké interní předpisy organizace tento typ odpovědi upravují?

### 3. Definujte proměnné

- Co se mění při každém použití? (jména, data, konkrétnosti)
- Co zůstává stejné? (právní požadavky, standardní formulace)
- Používejte srozumitelné názvy proměnných: `{{requester_name}}`, `{{response_deadline}}`, `{{matter_reference}}`

### 4. Připravte návrh šablony

- Pište srozumitelným, profesionálním jazykem
- Vyhněte se zbytečnému právnímu žargonu pro obchodní publikum
- Zahrňte všechny zákonem požadované prvky
- Přidejte zástupné symboly pro veškerý proměnný obsah
- Zahrňte šablonu předmětu, pokud je určena pro e-mail

### 5. Definujte spouštěče eskalace

- Ve kterých situacích by se tato šablona NEMĚLA používat?
- Jaké charakteristiky naznačují, že věc vyžaduje individuální přístup?
- Buďte konkrétní: vágní spouštěče nejsou užitečné

### 6. Přidejte metadata

- Název a kategorie šablony
- Číslo verze a datum poslední revize
- Autor a schvalovatel
- Kontrolní seznam navazujících kroků

### Formát šablony

```markdown
## Šablona: {{template_name}}
**Kategorie**: {{category}}
**Verze**: {{version}} | **Poslední revize**: {{date}}
**Schválil/a**: {{approver}}

### Použít, když
- [Podmínka 1]
- [Podmínka 2]

### NEPOUŽÍVAT, když (spouštěče eskalace)
- [Spouštěč 1]
- [Spouštěč 2]

### Proměnné
| Proměnná | Popis | Příklad |
|---|---|---|
| {{var1}} | [co to je] | [vzorová hodnota] |
| {{var2}} | [co to je] | [vzorová hodnota] |

### Předmět
[Šablona předmětu s {{proměnnými}}]

### Tělo
[Tělo odpovědi s {{proměnnými}}]

### Navazující kroky
1. [Krok 1]
2. [Krok 2]

### Poznámky
[Jakékoliv zvláštní pokyny pro uživatele této šablony]
```

## Formát výstupu

Platí pro všechny typy kromě `ifrs`; pro `ifrs` je níže samostatná osnova (Formát výstupu pro `ifrs`) a tento formát se u něj nepoužije ani nekombinuje.

```
[Při spouštěči eskalace nadpis „NÁVRH – POUZE PRO KONTROLU PRÁVNÍKEM“ a pod ním jednou větou zjištěný spouštěč; byla-li zvolena nižší úroveň než doporučená 3, uveď to tu i v Kontrole eskalace]
[U dotazu zaměstnance v soukromé věci: „Obecná orientace, nikoli právní zastoupení“ (Krok 3)]

## Vygenerovaná odpověď: [Typ dotazu]

**Komu**: [příjemce]
**Předmět**: [předmět]

---

[Tělo odpovědi]

---

### Právní opora (ověřeno v právní databázi)
- [Rozhodný den a použité znění, je-li jiný než dnešek: „znění účinné k DD. MM. RRRR“; novely ustanovení mezi rozhodným dnem a dneškem a přechodné ustanovení, podle kterého se znění použije]
- [Citace 1] [(ID v systému dokumentů, je-li pramen uložený)] — [URL dokumentu z výstupu nástroje]
- [Citace 2] [(ID)] — [URL dokumentu z výstupu nástroje]
- [Chystané změny relevantních předpisů z Legislativního procesu, nebo „žádné nenalezeny“]
- [Úroveň 2 a 3: důvodová zpráva ke klíčovým ustanovením (tisk, oddíl, documentId dz:…); u přečíslovaných paragrafů číslo v návrhu i ve Sbírce]
- [U energetiky: cenové výměry / cenová rozhodnutí ERÚ účinné k rozhodnému dni (označení, věstník, bod, documentId eru:…, odkaz na PDF); u ⚠ nejisté účinnosti to uveď]

### Přehled relevantní judikatury
- [Úroveň 1 a 2: „Judikatura neprověřena (úroveň X).“ Na úrovni 2 rozhodnutí citovaná v metodice, důvodové zprávě nebo rozhodnutí úřadu s označením „podle …, v databázi neověřeno“]
- [Všechna zahrnutá relevantní rozhodnutí: soud, datum, spisová značka, závěr, URL a ID uloženého rozhodnutí s bodem]
- [Vysvětlení případných rozporů nebo vývoje judikatury]
- [Rozhodnutí posouzená jen podle právní věty nebo anotace; na požádání je přečtu celá v nové konverzaci]

### Metodika správních orgánů (nezávazná)
- [Úroveň 1: „Metodika neprověřena (úroveň 1).“]
- [Dokumenty GFŘ, ÚOOÚ, EDPB a ERÚ: orgán, typ, označení, datum, platnost, relevantní závěr, documentId a URL; u KV KDP jen „Stanovisko GFŘ“; pravomocná rozhodnutí ERÚ jako správní praxe (č. j., právní moc, documentId eru:…)]
- [Dokumenty dalších úřadů z `reserse_regulator` (ÚOHS, ČNB, FAÚ, MF, ČTÚ …, orgány EU – EBA, ESMA, ECB, Komise; u nich jazyk textu a u Q&A stav): úřad a řada, druh, označení, datum vydání, u rozhodnutí účastník, výsledek, právní moc a rozhodnutí o rozkladu, relevantní závěr, documentId reg:… a URL; rozhodnutí jako správní praxe, ne precedent; co bylo přečteno celé a co jen podle názvu a ukázky]

### Rozhodovací praxe finančního arbitra (jen je-li použita)
- [Nálezy a rozhodnutí o námitkách: č. j., datum, instituce, výsledek podle výroku, skutek a závěr, documentId reg:… a URL; arbitr je orgán mimosoudního řešení sporů, nález je soudně vykonatelný; Sbírka je výběr bez smírně vyřešených sporů]

### Přehled odborných komentářů
- [„Komentáře ve vlastní databázi zatím nejsou.“]

### Rozsah a úplnost rešerše
- [Úroveň rešerše: 1 – předpis / 2 – předpis a komentáře / 3 – vyčerpávající; co se na ní neprověřovalo; byla-li u spouštěče eskalace zvolena nižší úroveň než doporučená 3, uveď to]
- [Použité dotazy, kritéria relevance, časové období, počet prověřených výsledků a případná omezení úplnosti; rozhodný den, nebo „znění k rozhodnému dni neověřeno“, nešel-li určit]

### Kontrola eskalace
[Potvrzení, že nebyly detekovány žádné spouštěče eskalace, NEBO vlajkované spouštěče s doporučeními]

### Navazující kroky
1. [Úkony po odeslání]
2. [Připomínky k zařazení do kalendáře]
3. [Požadavky na sledování nebo logování]
```

### Formát výstupu pro `ifrs`

Jediný formát odpovědi u `ifrs` (kategorie 12). Žádné oddíly Komu, Předmět, Právní opora, Přehled judikatury, Metodika správních orgánů, Přehled odborných komentářů ani Navazující kroky. Limity délky a formát citací: kategorie 12, bod 11. Oddíl České právo jen tehdy, je-li relevantní (při souběhu s daňovou nebo právní otázkou se přidává jen on).

```
[Při spouštěči eskalace: „NÁVRH – K POSOUZENÍ SPECIALISTOU NA IFRS NEBO AUDITOREM“ a jednou větou zjištěný spouštěč]

## Metodická odpověď: [stručný název otázky]

**Účetní období a znění:** období od [datum]; EU znění nařízení 2023/1803 ke dni [verze] [novely účinné pro období; ⚠ mimo konsolidaci; přijaté, ale dosud neúčinné]; [u dosud neúčinného standardu, ze kterého cituješ: jeho znění a pozměňující nařízení]; IFRS Foundation edice [rok Required / Issued]; stav přijetí podle zprávy EFRAG z [datum]; úroveň rešerše [1–3]
**Předpoklady:** [účetní jednotka (emitent na regulovaném trhu / dobrovolně; samostatná, nebo konsolidovaná závěrka), IFRS přijaté EU, fakta z dotazu, doplněné předpoklady]

### Závěr
[nejvýš 5 vět, nebo číslované body po jednom na podotázku (1–2 věty); do ~150 slov. Závisí-li na neznámé skutečnosti: varianty „pokud…, pak…“. Nezná-li databáze praxi u otázky „kde vykázat“ nebo „jakou metodu zvolit“, řekni to tady]

### Odůvodnění
[postup podle požadavků standardu s odkazy na odstavce; agendové rozhodnutí rozebrané jednou; rozdíl CS × EN, na kterém závěr stojí]

### Citace standardu (EU znění)
Znění: [verze, období]; CS: [odkaz EUR-Lex] · EN: [odkaz EUR-Lex]
[další použité texty na vlastním řádku: novější znění, pozměňující nařízení]
- **IFRS 16 odst. B34** (IFRS 16.B34) – CS: „…“ (EN: „…“ jen u odstavců, na jejichž formulaci závěr stojí, nebo se známým rozdílem CS × EN)
- [6–8 položek]
- Ověřeno, necitováno: [čísla odstavců]

### Výklad IASB a agendová rozhodnutí
- [BC/IE/IG odstavec, edice]: [parafráze]
- [IFRIC Update, měsíc rok, název, stav (konečné / předběžné / předáno IASB – konečný stav neověřen)]: [jedna věta a vztah k dotazu]
- [TRG, PIR: jen je-li relevantní]

### Dozor (ESMA) a praxe
- [EECS, ECEP letošní a loňský, prohlášení; nic relevantního → jedna věta]
- [Praxe (EY International GAAP, Big 4): v databázi není – co z toho plyne]

### České právo (jen je-li relevantní)
- [ustanovení, znění k rozhodnému dni, zdroj] – výklad k ověření právníkem nebo daňovým poradcem

### Novely, projekty IASB a výhled
- [co se mění a od kdy, stav přijetí v EU, co zveřejnit podle IAS 8 odst. 30–31; PIR a návrhy ke standardu; u rozhodnutí předaných IASB a probíhajících projektů „stav ověřte na ifrs.org“]

### Doporučené podklady (volitelné, nejvýš asi 6 bodů)
- [co zdokumentovat nebo ověřit]

### Rozsah a omezení rešerše
- [do ~150 slov: prověřené zdroje s edicí, zněním a obdobím (IFRIC Update září … až listopad 2026), co databáze nemá (praxe, IASB Update po listopadu 2026 a pracovní plán po 10. 12. 2026) a co se nepodařilo; u české podotázky počet rozhodnutí a cílené hledání]

### Kontrola eskalace
[jedna věta, že spouštěč nenastal, NEBO spouštěče podle fakt dotazu s doporučením, co má kdo posoudit]
```

U dotazu mimo rozsah jen oznámení „## Mimo rozsah: [název]“: 1–2 věty, proč (skill připravuje metodické odpovědi jen k IFRS přijatým EU), **Kam se obrátit** (předpisy a odborníci názvem, bez výkladu) a **S čím skill pomůže** (jedna věta).

## Poznámky

- Návrh odpovědi vždy předložte uživateli ke kontrole, než jej doporučíte odeslat
- Pokud je přes MCP připojen e-mail, nabídněte vytvoření konceptu e-mailu s odpovědí
- Sledujte lhůty pro odpověď a nabídněte nastavení připomínek v kalendáři
- U regulovaných odpovědí (DSR, předvolání) vždy uveďte aplikovatelnou lhůtu a regulatorní požadavky
- Šablony by měly být živé dokumenty; při úpravě šablonové odpovědi uživatelem navrhněte aktualizace
- **Přihlašovací údaje a klíče k právní databázi** spravuje server konektoru Zdroj práva; uživatelé se ke konektoru přihlašují e-mailem a heslem na jeho přihlašovací stránce. Agent o ně **nikdy nežádá, nepřijímá je a nepoužívá**; uživatel je nikdy nezadává
- **Jediný přístup k právní databázi je konektor** — neotevírej ji v prohlížeči a nehledej jiné cesty; chybu konektoru ohlas a nabídni pokračování s disclaimerem
- **Přesnost citací**: Každá citace paragrafu nebo rozhodnutí musí být přesná a dohledatelná v právní databázi — žádné halucinované citace. Ověřuj podle znění všech odstavců, ne podle nadpisu, a ověř i platnost předpisu. Pokud právní databáze ověření nedodá, označ citaci jako „NEOVĚŘENO — vyžaduje kontrolu právníkem"
- **Úroveň rešerše**: rozsah určuje úroveň zvolená nebo potvrzená uživatelem (oddíl Úroveň rešerše). Vyčerpávající rešerše podle samostatné sekce výše platí na úrovni 3, u `subpoena` vždy. Ověření citací podle znění a kontrola eskalace platí na každé úrovni
