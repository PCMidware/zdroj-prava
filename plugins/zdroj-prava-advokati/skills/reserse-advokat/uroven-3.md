## Povinná důkladná kontrola judikatury a komentářů (úroveň 3)

> Přesunuto ze `SKILL.md`. Čti na úrovni 3 a vždy u typu `subpoena`. Platí v mezích pravidla Objem odpovědí a denní strop (`SKILL.md`), které má přednost: úplnosti dosáhni cíleným výběrem, ne opakovaným čtením celých dokumentů.

> Toto je jediné závazné znění tohoto pravidla; ostatní sekce na něj odkazují.

Na **úrovni 3** (oddíl Úroveň rešerše) musíš u **každé věcné právní rešerše** vedle znění relevantního ustanovení vyhledat a projít **relevantní judikaturu, kterou právní databáze obsahuje** a **dostupné komentáře k relevantním ustanovením**. Věcnou právní rešerší je zejména výklad práva, aplikace ustanovení na skutkový stav, návrh právní odpovědi, posouzení rizika nebo doporučení dalšího postupu.

**U typu `ifrs` tento oddíl neplatí.** Úroveň 3 u `ifrs` vymezuje kategorie 12 (`ifrs.md`, oddíl 0, Úrovně u `ifrs`); česká podotázka se tam prochází jen v hloubce podle pravidla pro české právo, ne celou důkladnou kontrolou.

Obsah úrovně 3 dále upravují zvláštní pravidla: **Evropská obezřetnostní regulace** (`strategie/finance.md`; Q&A a pokyny EBA místo judikatury), **Soutěžní věci** (`strategie/souteze.md`; co číst celé), **rozhodnutí ADR** (CAC, WIPO – `rozhodnuti-uradu.md`, nejsou judikatura) a **Frekventovaná ustanovení** (pravidlo „Kdy je průchod úplný“).

Na úrovních 1 a 2, které uživatel zvolil nebo potvrdil, platí z tohoto postupu jen to, co uvádí oddíl Úroveň rešerše. Požadavek omezený výhradně na **ověření nebo citaci doslovného znění předpisu**, bez jeho výkladu či aplikace, je úroveň 1. U typu `subpoena` platí tento postup vždy.

**„Relevantní judikatura, kterou databáze obsahuje" znamená** všechna rozhodnutí nalezená v právní databázi, která po posouzení názvu, právní věty, metadat, vztahu k předpisu nebo plného textu mohou ovlivnit odpověď na řešenou právní otázku. Nestačí vybrat několik prvních nebo nejnovějších výsledků. Projdi výsledky podle pravidla „Kdy je průchod úplný“ níže (vazby soudu celé, fulltext do vyčerpání relevance) a odstraň duplicity; plné texty otevírej podle bodu 4.

**„Dostupné komentáře" znamená** všechny komentářové tituly dostupné v právní databázi. Ve vlastní databázi zatím nejsou: uveď to v Rozsahu rešerše a projdi místo nich metodiku správního orgánu a důvodové zprávy (oddíl Úroveň rešerše).

Postup důkladné rešerše:


1. Ověř aktuální znění relevantního paragrafu nebo článku: všechny odstavce, ne jen nadpis, a u klíčových ustanovení i sousední paragrafy ve stejné části předpisu. Ověř, že předpis nebyl zrušen, a zkontroluj chystané změny (`reserse_souvisejici`, `druh: "legislativni_proces"`).
2. Před vyhledáváním stanov pracovní kritéria relevance: řešená právní otázka, relevantní ustanovení, skutkové pojmy, soudy, časové období a známá synonyma. Časové období neomezuj, pokud to nevyžaduje právní otázka.
3. Pro judikaturu nejdřív projdi rozhodnutí odkazující na každé relevantní ustanovení (`reserse_souvisejici`, `druh: "judikatura"`, případně i oddíl s použitelnou starší judikaturou, pokud ho přehled uvádí) a pak spusť více účelných fulltextových dotazů (`reserse_hledat`, `judikatura: true`): podle klíčových právních pojmů, přesných frází a synonym a **u každého klíčového ustanovení i podle jeho citace s předpisem** (`"§ 2051 o. z."`, i v kombinaci s pojmy). Dotazy drž krátké (2–4 výrazy, bez konkrétních předmětů ze situace) a pokládej je ve variantách (odborné pojmy, `"§ N předpis"` s nejvýš jedním slovem, synonyma a jiná kvalifikace; `SKILL.md`, Vyhledávací syntaxe). Slovní varianty polož navíc s `rezim: "hybrid"` (doplní rozhodnutí podobná významem, která slova dotazu neobsahují; `SKILL.md`, Vyhledávací syntaxe) – průchod a jeho úplnost ale posuzuj podle fulltextu bez `rezim`, protože hybrid vrací nejvýš asi 100 rozhodnutí a rozhodnutí nalezená jen sémanticky musíš ověřit. Výsledky označené „Volnější shoda“ (záložní hledání v právních větách a heslech při méně než 3 přesných výsledcích) zařaď do předvýběru jen po ověření a jejich slova použij k dalším dotazům; samotné nestačí k závěru, že průchod je úplný. Vazby podle soudu a podle textu nepokrývají citace bez označení předpisu, fulltext je proto povinnou součástí průchodu, ne jen doplněk. Stránky výsledků (`page`) procházej podle pravidla „Kdy je průchod úplný“ níže.
4. Sestav deduplikovaný seznam všech potenciálně relevantních rozhodnutí podle spisové značky nebo `documentId` a proveď předvýběr podle právní věty, anotace a metadat. Právní větu má jen menšina rozhodnutí; u ostatních se řiď anotací a názvem.
   - Plný text (`reserse_dokument`, u dlouhých dokumentů všechny části) otevři vždy u rozhodnutí Nejvyššího soudu a Ústavního soudu (ve správních věcech i Nejvyššího správního soudu), která po předvýběru podle právní věty nebo ukázky mohou ovlivnit odpověď. U širokých dotazů (stovky výsledků) nejdřív zuž výběr: `reserse_souvisejici` s `druh: "judikatura"`, přesnější fráze, filtry `soud`, `od`, `do`, `jen_publikovana` (postup a zápis v Rozsahu rešerše podle pravidla „Kdy je průchod úplný“ níže); co jsi přečetl celé a co jen podle právní věty, uveď v odpovědi.
   - Ostatní rozhodnutí posuď podle právní věty nebo anotace.
   - V odpovědi vypiš rozhodnutí posouzená jen podle právní věty nebo anotace a nabídni, že je na požádání přečteš celá v nové konverzaci.
   - Anotaci ani právní větu necituj jako text rozhodnutí.

   Důvod: celé texty všech rozhodnutí se do jedné konverzace nevejdou a starší části by se pak nepozorovaně zkracovaly.
5. U každého rozhodnutí zaznamenej soud, datum, spisovou značku, právní závěr, vztah k řešené otázce a zda závěr podporuje, omezuje nebo zpochybňuje navrženou odpověď.
6. Komentáře: ve vlastní databázi zatím nejsou (`reserse_souvisejici` s `druh: "komentare"` vrací „zatím nejsou“). Místo nich projdi metodiku správního orgánu (`reserse_metodika`, `reserse_souvisejici` s `druh: "metodika"`) a důvodovou zprávu ke klíčovým ustanovením; označ je jako metodiku či důvodovou zprávu, ne jako komentář.
7. U každého dokumentu metodiky a oddílu důvodové zprávy zaznamenej identifikaci (orgán, typ, označení, datum, platnost; tisk a oddíl), dotčené ustanovení, relevantní závěr a vztah k judikatuře.
8. Rešerši ukonči až po průchodu podle pravidla „Kdy je průchod úplný“ a kontrole, že další rozumná synonyma nebo vazby na související ustanovení nepřinášejí nové relevantní zdroje.
9. Pokud je zdroj nedostupný, ve vlastní databázi chybí (komentáře; u okresních, krajských a vrchních soudů z rozhodnuti.justice.cz jen rozhodnutí zveřejněná od 2020, výběr; celý text ve fulltextu jen podle kmene slova), technicky nečitelný nebo je počet výsledků tak rozsáhlý, že nelze úplnost spolehlivě potvrdit, výslovně popiš omezení. Bez této informace nevydávej rešerši za úplnou.

**Široké dotazy bez fráze** (`jednostranná změna ceny obchodní podmínky`) vracejí stovky až tisíce rozhodnutí a jejich první stránka nemusí být ta nejrelevantnější: nejdřív hledej podle citace paragrafu (`"§ 1752 o. z."`, `reserse_souvisejici` s `druh: "judikatura"`) a frázemi (`"změna obchodních podmínek" OR "změnu obchodních podmínek"`), široký dotaz použij jen doplňkově a v Rozsahu rešerše to uveď.

**Kdy je průchod úplný (stovky až tisíce výsledků).** U klíčových ustanovení bývá vazeb a výsledků fulltextu stovky (např. § 2924 OZ asi 210 rozhodnutí k 10. 12. 2026; ustanovení s ještě více vazbami – § 72 ZDPH, § 92 a § 148 daňového řádu, § 2051 OZ – mají přes 2 000 a platí pro ně pravidlo Frekventovaná ustanovení níže) a rozsudky NSS mívají 40–100 tisíc znaků; doslova „všechno celé“ se do konverzace nevejde. Průchod je úplný, když:

1. **Vazby soudu k ustanovení projdeš celé:** všechny stránky `reserse_souvisejici` s `druh: "judikatura"` u každého klíčového ustanovení. Výpis řadí publikovaná rozhodnutí (Sbírka, právní věta) napřed; ta posuď podle právní věty, nepublikovaná bez ukázky aspoň podle záhlaví (soud, datum, druh rozhodnutí) a otevři ta, která podle soudu, data nebo souvislosti s dalšími výsledky mohou odpověď ovlivnit.
2. **Fulltext procházíš do vyčerpání relevance:** každý dotaz stránku po stránce, dokud přináší nová relevantní rozhodnutí. Když celá stránka nové relevantní rozhodnutí nepřinese, dotaz ukonči a pokrytí ověř cílenějšími dotazy – přesná fráze z právní věty nebo odůvodnění, citace paragrafu s předpisem, skutkové pojmy (např. „mokrá podlaha“, „neidentifikovaný dodavatel“). Filtry `soud`, `od`, `do` a `jen_publikovana` slouží k cílení těchto dotazů (např. nejdřív `jen_publikovana`, pak nepublikovaná NS za poslední roky), **ne místo průchodu** vazeb a hlavních dotazů.
3. **Plné texty** čti podle bodu 4; u dlouhého rozhodnutí, jehož se otázka týká jen v části, stačí pasáž nalezená `reserse_dokument` s `hledat` (výrok, body k ustanovení) – v odpovědi uveď, že bylo čteno jen v části.
4. **V Rozsahu rešerše** uveď u každého seznamu vazeb a dotazu počet výsledků a kolik stránek jsi prošel; u fulltextu, na které stránce a proč jsi skončil, a **rozsah nepročtených stránek** (např. „`"§ 2051 o. z." moderace`: 139 výsledků, prošlo stránek 1–6 z 18, stránky 5–6 bez nového relevantního rozhodnutí, stránky 7–18 nepročteny – pokrytí ověřeno dotazy …“), co bylo přečteno celé, co jen v části a co jen podle právní věty nebo záhlaví.

**Pořadí vazeb, když strop nestačí** (ustanovení se 100–300 vazbami, zvlášť když je klíčových ustanovení víc – např. § 2900, 2901, 2910 a 2924 OZ dohromady přes 600 vazeb, tj. stovky tisíc znaků jen na seznamy): nejdřív odhadni objem (asi 20 vazeb a 10 tis. znaků na stránku výpisu) a když by seznamy přesáhly asi třetinu stropu (pravidlo Objem odpovědí v `SKILL.md`), projdi vazby v tomto pořadí a ostatní nech jako vědomé omezení:

1. **vrcholné soudy celé:** `reserse_souvisejici` s `druh: "judikatura"` a `soud: "ÚS,NS"` (ve správních věcech `"NSS"`) – nejdřív s `vazba: "text"` (rozhodnutí, která ustanovení v textu citují), pak `vazba: "soud"` – výpis bez filtru řadí rozhodnutí, která ustanovení jen citují v textu, až za vazby nižších soudů, takže klíčová rozhodnutí NS by bez filtru byla až na vzdálených stránkách,
2. **publikovaná rozhodnutí** (`jen_publikovana: true`) bez omezení soudu,
3. **nižší soudy** (`"KS,OS,VS"`) stránku po stránce neprocházej: hledej je fulltextem s citací předpisu a pojmy skutku (`"§ 2924 o. z." mokré podlaze`, slovo s obecným kmenem dej do fráze) a ber je jako ilustraci,
4. porovnej součet filtrovaných seznamů s počtem v přehledu (`reserse_souvisejici` bez `druh`); rozdíl (vazby jiných soudů) uveď,
5. v Rozsahu rešerše u každého ustanovení počet vazeb, co z nich prošlo (např. „§ 2924: 213 vazeb, prošly ÚS a NS (51) a publikovaná; nižší soudy 157 jen fulltextem“) a že průchod je úplný jen „v rozsahu podle pořadí vazeb při stropu“.

Rešerše splňující body 1–4 je úplná v tomto vymezeném smyslu; ve výstupu ji označ jako důkladnou rešerši v rozsahu judikatury, kterou databáze obsahuje. Nepodaří-li se projít celé ani vazby soudu (bod 1), nebo zůstanou nepročtené stránky, u nichž nelze vyloučit relevantní rozhodnutí, uveď to jako omezení podle bodu 9 a rešerši za úplnou nevydávej.

**Frekventovaná ustanovení** (vazeb přes asi 300, tj. přes 15 stran – např. § 2958 OZ asi 1 450 rozhodnutí na 73 stranách, § 47 ZDPH asi 7 150, z toho 5 375 „podle soudu“): bod 1 („vazby soudu celé“) je nesplnitelný a vazby podle soudu u nich bývají nespolehlivé (paragraf jiného předpisu, ustanovení uvedené soudem bez souvislosti s řešenou otázkou). Úroveň 3 tu znamená:

1. **vazby podle textu** (rozhodnutí, která ustanovení v textu skutečně vykládají; s ukázkou) celé – `reserse_souvisejici` s `druh: "judikatura"` a `vazba: "text"` (u vrcholných soudů navíc `soud: "ÚS,NS"`, ve správních věcech `"NSS"`); kde konektor parametr `vazba` ještě nezná (výpis ho v hlavičce neuvede), hledej je fulltextem `"§ N předpis"` se `soud` a `judikatura: true`, protože bez filtru jsou až za stovkami vazeb podle soudu,
2. **publikovaná rozhodnutí** (`jen_publikovana: true`) k ustanovení celá, k tomu vazby podle soudu zúžené na vrcholné soudy (`soud: "NS,ÚS"`, ve správních věcech `"NSS"`) a na období, v němž platí rozhodná úprava (`od`, `do`),
3. **fulltext s citací předpisu a pojmy skutku** (`"§ 2958 o. z." zlomenina`, `"§ 47 zákona o dani z přidané hodnoty" knihy`, druh provozu, zranění, předmět plnění) do vyčerpání relevance podle bodu 2,
4. **u výše náhrady nebo jiné kvantitativní otázky** rozhodnutí se skutkově srovnatelným případem (stejné zranění, stejný druh plnění), u nižších soudů jen jako ilustrace,
5. v Rozsahu rešerše počet vazeb, které ze vzorce zůstaly mimo (např. „vazby podle soudu k § 2958: 1 450, prošla publikovaná a NS od 2014; ostatní nepročteny“).

Rešerši provedenou takto označ jako důkladnou „v rozsahu podle pravidla pro frekventovaná ustanovení“ a toto pravidlo jmenuj.
