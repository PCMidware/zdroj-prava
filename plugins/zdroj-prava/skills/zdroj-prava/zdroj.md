# Znalostní mapa zdroje: vlastní právní databáze

Platí, když `reserse_stav` hlásí „Zdroj: vlastní právní databáze“ (konektor Zdroj práva). Stav k 25. 12. 2026. Přesný rozsah dat a počty vždy uvádí `reserse_stav`.

Čti po oddílech, které rešerše potřebuje:

- **Nástroje konektoru – podrobný popis:** po nástrojích jen to, co neříká jeho vlastní popis (řazení, omezení, neobvyklý výstup)
- **documentId:** tvary identifikátorů pro `reserse_dokument`
- **Co databáze obsahuje:** zdroje, mezery
- **Co databáze dodá do výstupu rešerše:** závaznost pramene a kam ve výstupu patří
- **Důsledky pro úrovně rešerše**, **Nadpisy paragrafů**, **Jak zdroj označuje části, které nejsou textem pramene**
- **Doporučené zdroje podle typu dotazu:** jen témata bez vlastního souboru ve `strategie/`
- **Formát citací**, **Adresy**

Hledání judikatury popisuje `hledani-judikatury.md`, práci s rozhodnutími úřadů a ADR `rozhodnuti-uradu.md`, úplnost průchodu `uroven-3.md`, IFRS `ifrs.md`.

## Nástroje konektoru – podrobný popis

Parametry a jejich hodnoty uvádí i popis nástroje. Neznámá hodnota nebo parametr v nesprávné kombinaci většinou vrátí chybu s nápovědou. **Tichou nulu** může vrátit `typ`, který daný zdroj nemá – nulu ověř jiným dotazem.
- **Předpis EU zadávej zkratkou nebo s druhem** (`"GDPR čl. 15"`, `"nařízení 261/2004 čl. 7"`), i v parametru `predpis`: holé číslo, které existuje i ve Sbírce, se vyloží jako český předpis a vrátí 0 nebo cizí dokumenty, a holé číslo jako „2011/83“ se přečte jako předpis z roku 1983 (chyba „není“) – zadávej „směrnice 2011/83/EU čl. 16“.

**Syntaxe všech fulltextů** (`reserse_hledat`, `reserse_metodika`, `reserse_eru`, `reserse_regulator`, `reserse_usc`, `hledat` v dokumentu):

- Slova ve všech tvarech a podle začátku; přesná fráze v uvozovkách; `slovo*` a `"fráze"*` podle začátku; `OR` i mezi frázemi. Hvězdička uprostřed fráze se ignoruje.
- **Dotaz, ve kterém je `OR` i fráze, slova neskloňuje** (najde třeba jen třetinu): polož alternativy zvlášť, nebo vypiš tvary (`pes OR psa OR psů`; u nižších soudů každý v uvozovkách, jinak delší slovo z dotazu tiše vypadne). Slovo v uvozovkách nebo s `*` se nerozšíří ani o synonyma.
- **`OR` váže slaběji než mezera:** `a OR b "fráze"` = `a`, nebo (`b` a fráze). Pro „(a nebo b) a fráze“ zopakuj frázi v každé alternativě (`a "fráze" OR b "fráze"`).
- Dotaz s `OR` se nezpřesňuje podle diakritiky a krátká slova v něm najdou i nesouvisející tvary (`pád` → „úpadek“, „úpadce“): dávej přednost frázím a delším slovům.
- **Slovo s pomlčkou** hledej jako frázi (`"e-knihy"`) i ve tvaru bez pomlčky.
- Slovo s diakritikou v kořeni hledá jen tvary se stejnou diakritikou (`dárek` nenajde „Darek“, `výpověď` nenajde „vypovědět“, `kráva` nenajde „krav“), bez diakritiky hledá volněji. Pro úplnost přidej příbuzné tvary (`výpověď OR vypovědět`).
- Tečka na začátku slova (`.eu`) tiše vypadne.
- Angličtina se hledá v jiných tvarech jen v SDEU (EN/FR), IFRS, OECD a cizojazyčných zdrojích. V `reserse_metodika` a `reserse_regulator` přidej anglické tvary přes `OR` (`query`: `exclusion OR exclusions`, bez uvozovek uvnitř – ty by z něj udělaly doslovnou frázi).

### `reserse_paragraf` – předpis ČR

- Citace i s písmenem čísla (`99/1963 §78a`), články (`1/1993 čl. 10`), římské články novel (`255/2005 čl. I`), sbírka mezinárodních smluv (`1/2019 Sb. m. s. čl. 3`).
- **`datum`** (RRRR-MM-DD) vrátí znění účinné k tomu dni, minulé i budoucí. Které znění to je, říká řádek „znění účinné od … do …“; rozhodný den do něj musí patřit. „Pozor: ve znění účinném od … se … mění“ porovnává s nejbližším dalším zněním. Citaci ověřenou ve znění k rozhodnému dni neoznačuj jako neověřenou.
- „znění platné od … (před účinností předpisu)“ a „⚠ K … předpis ještě nenabyl účinnosti“ = vyhlášené, ne účinné znění. „⚠ § X v tomto znění nabývá účinnosti až …“ a „⚠ Části § X nabývají účinnosti později …“ = odlišná účinnost ustanovení. „⚠ K … žádné účinné znění není“ = znění v databázi chybí, citaci k rozhodnému dni označ NEOVĚŘENO.
- **Dělená účinnost** (příklad: zák. č. 215/2026 Sb. – čl. II a část čl. I od 1. 12. 2026, celek od 1. 1. 2027):
  - **O dni účinnosti části rozhoduje závěrečné ustanovení novely**, vždy ho přečti (`reserse_dokument`, `predpis:215/2026 Sb.`, `hledat: "\"nabývá účinnosti\""`; bývá to poslední výskyt). Hlavička, „předpis ještě nebyl účinný … text NENÍ znění k tomuto dni“ ani NEÚČINNÉ K DATU z `reserse_overit` nevylučují, že část novely už platí; takovou část cituj jako ověřenou čtením.
  - Nástroj to někdy hlásí sám: „Čl. II je účinný už od …; předpis jako celek nabývá účinnosti …“, „⚠ … účinný jen zčásti: už účinné bod …; zbytek od …“ (cituj jen bod, který k rozhodnému dni platí, a s jeho datem).
  - Měněný předpis vrací `datum` ve znění k danému dni i při dělené účinnosti novely.
- „text předpisu e-Sbírka zatím nezveřejnila ve strukturované podobě“ = předpis je vyhlášený, ale jeho text v databázi není: uveď to jako omezení.
- „⚠ Vyhlášená novela … v textu ani v dalších zněních zatím není zapracovaná“ = e-Sbírka text čerstvé novely ještě nezveřejnila (postup `SKILL.md`, Rozhodný den a znění k datu). Chybí-li upozornění, neznamená to, že taková novela není.
- U zrušeného předpisu výstup začíná „⚠ ZRUŠENÝ PŘEDPIS“ a vrací poslední znění: jako platné právo ho necituj.
- **Vyhlášená znění** (sdělení, oznámení, usnesení, nálezy ÚS, mezinárodní smlouvy) jsou bez konsolidace a často bez paragrafů: celý text dá `reserse_dokument` s `predpis:1/2019 Sb. m. s.`.

### `reserse_eu` – předpis EU

- Předpis zkratkou (GDPR, DSA, DMA, AI Act, Data Act, NIS2, eIDAS, DORA, MiCA, PSD2, MiFID II, CRR, IFR, IFD, AMLD5, CSRD, SEU, SFEU, Řím I a II, Brusel I bis, směrnice o DPH, celní kodex …), číslem nebo CELEX. „Listina EU“ je Listina základních práv EU, samotná „Listina“ je česká (2/1993 Sb.). Číslo bez druhu předpisu může patřit nařízení i směrnici: výstup vypíše všechny, v citaci druh uveď.
- **Historii článku i přílohy** vypíše výstup sám („… v N konsolidovaných zněních: změny od …“ s documentId znění); znění k rozhodnému dni vrátí jedno volání s `datum`. Před prvním českým konsolidovaným zněním (vznikají od vstupu ČR do EU), po zrušení nebo u předpisu bez konsolidace vrátí nejbližší znění s upozorněním: citaci k rozhodnému dni pak označ NEOVĚŘENO.
- `article` umí i `"recitál 63"` a `"příloha III"`.
- **Vzorce** převod vynechává: „[vzorec – text jen v EUR-Lex]“ a řádek ⚠. Text vzorce označ NEOVĚŘENO a odkaž na EUR-Lex.
- Zrušený předpis (směrnice 95/46/ES, Brusel I) vrátí poslední znění s ⚠ a nástupcem; pro dnešní stav cituj nástupce.
- U směrnice řádek „Provedení v ČR (oznámení ČR Komisi)“: souhrnné novely se oznamují k více směrnicím („přes novelu“), seznam je proto orientační – ověř v předpisu ČR.
- Mezinárodní dohody EU zkratkou nebo CELEX s příponou (`"Luganská úmluva"`, `"22007A1221(03)"`), zpravidla jen původní znění z Úředního věstníku.

### `reserse_souvisejici` – co se váže k ustanovení

Bez `druh` přehled oddílů s počty, s `druh` úplný seznam po stránkách. Vazby na ustanovení jsou u všech druhů kromě novel zčásti nebo zcela strojové: úplnost vždy doplň fulltextem.

- **`judikatura`**: nejdřív vazby **podle soudu** (ustanovení uvádí soud mezi dotčenými předpisy), pak **podle textu** (citace v textu rozhodnutí, s ukázkou), nakonec „⚠ nejisté“ (paragraf v textu není) a citace jen ve výroku o náhradě nákladů řízení. Hlavička uvádí počty. Citace bez určení předpisu se nepřiřazují. U frekventovaných ustanovení (§ 2958 o. z., § 47 ZDPH) jsou vazby podle soudu nespolehlivé: metadata uvádějí paragraf bez předpisu a vazba míří na stejné číslo jiného zákona. Spoléhej na `vazba: "text"`, publikovaná rozhodnutí a fulltext (`uroven-3.md`).
- **`sdeu`** (u článku předpisu EU, i směrnice `"PSD2 čl. 72"`): řazení „vykládá“ (článek v klíčových slovech nebo výroku) → „cituje“, uvnitř podle citovanosti a velkého senátu; za českými ta jen anglicky či francouzsky, stanoviska generálních advokátů za rozhodnutími. Zařazení je strojové, projdi i „cituje“. U článků Smluv jde o tisíce rozhodnutí (u čl. 101 SFEU i přes čl. 81 ES a 85 EHS): zužuj parametrem `hledat` (`query: "SFEU čl. 101"`, `hledat: "výměna informací"`; jen česká rozhodnutí) a fulltextem se `soud: "SDEU"`. Vazby mají i zrušené předpisy (`"874/2004 čl. 21"`).
- **`eslp`** (`"209/1992 čl. 6"`): rozsudky a rozhodnutí ESLP, výborů OSN a EVSP z mezisoudy.cz, nejdřív posuzované články. Jsou to neoficiální české překlady, anotace a shrnutí: závazné je znění soudu v angličtině či francouzštině (HUDOC).
- **`novely`** (jen předpisy ČR; documentId novely pro přechodná ustanovení). **Seznam nemusí být úplný a může obsahovat i novelu, která ustanovení nezměnila** (častěji u zákonů s mnoha novelami): závisí-li na tom závěr, porovnej obě znění `reserse_paragraf` s `datum`. Tyto řádky, jsou-li uvedené, ber s výhradou:
  - „zjištěno porovnáním znění“ = e-Sbírka změněnou část neuvádí, změna plyne z rozdílu znění;
  - „⚠ jedna z více novel účinných k tomuto dni“ = která z nich ustanovení změnila, ověř v textu novel;
  - „novela ve zdroji neuvedena“ = znění se k uvedenému dni změnilo, novelu dohledej (obě znění `reserse_paragraf` s `datum`).
- **`legislativni_proces`**: schválené novely s budoucí účinností a návrhy ve Sněmovně, které mění **předpis jako celek**. „vyhlášen jako … (účinnost od …)“ = návrh už je zákonem: cituj ho číslem ve Sbírce, ne jako návrh. Text návrhu v databázi není: zda mění právě dané ustanovení, ověř v důvodové zprávě (`dz:<tisk>/<období>`, `hledat: "§ 24"`).
- **`duvodove_zpravy`**: oddíly se spárovaným číslem paragrafu (nové zákony se při projednávání přečíslovávají, výstup uvádí číslo v návrhu). Změny z pozměňovacích návrhů důvodovou zprávu nemají.
- **`metodika`, `eru`, `regulatori`**: dokumenty, které ustanovení citují. ERÚ má předpisy EU jen jako celek, u článku EU bývá 0: rozhodnutí podle REMIT hledej `reserse_eru`, `query: "REMIT"`.
- **`usc`**: nejdřív předpisy s ustanovením v zákonném zmocnění, pak ty, které ho jen citují v úvodní větě (§ 10 zákona o obcích uvádí skoro každá vyhláška). Zúžení `vydavatel`, `ico`, `kraj`, `platne_k`.
- **`smernice`**: směrnice, které předpis ČR **jako celek** provádí podle oznámení Komisi (orientačně). **`clanky`** (i u článku EU): články ČPVP, často 0; pak `reserse_metodika`, `zdroj: "cpvp"`.
- **U článku předpisu EU** jsou jen `judikatura`, `sdeu`, `metodika`, `eru`, `regulatori` a `clanky`; novely, legislativní proces a důvodové zprávy ne (změny článku ukáže `reserse_eu`).
- U IFRS (`"IFRS 16 odst. 18"`) viz `ifrs.md`, u OECD níže.

### `reserse_hledat` – fulltext v předpisech a judikatuře

- `document_class`: `"predpisy"` (výchozí), `"judikatura"` (totéž co `judikatura: true`), `"sdeu"` (rozhodnutí SDEU s českým textem).
- **V předpisech** prohledává aktuální znění. „[novela]“, „[vyhlášené znění]“, „⚠ [zrušený předpis …]“ a „⚠ [účinnost skončila …]“ se řadí níž; „⚠ [účinnost předpisu až od …]“ = vyhlášený, dosud neúčinný předpis; fulltext ho nemusí najít, znáš-li číslo, otevři ho přímo. Pro platné znění cituj měněný předpis, novelu jen kvůli přechodným ustanovením nebo účinnosti.
- **V judikatuře** postupuj podle `hledani-judikatury.md`. Navíc:
  - **Kde se hledá v celém textu:** ÚS, NS, NSS a všechna rozhodnutí okresních, krajských a vrchních soudů z rozhodnuti.justice.cz (civilní a trestní, zveřejněná od roku 2020; jen podle kmene slova, bez `slovo*`). U krajských soudů ve **správním** soudnictví (z vyhledávače NSS) jen u rozhodnutí s právní větou nebo ve Sbírce, jinak jen v záhlaví: slovo z odůvodnění tam proto většinou nenajdeš a úplnost potvrzuj přes `reserse_souvisejici`.
  - `soud: "KS"` míchá správní (A, Ad, Af, Az) a civilní či trestní věci (Co, To), Městský soud v Praze patří mezi krajské, Městský soud v Brně mezi okresní. Agendu zúží `agenda`. Část rozhodnutí poboček krajských soudů filtr nemusí zachytit: pro úplnost zopakuj dotaz bez `soud`.
  - Holé `"§ 2959"` najde paragraf kteréhokoli předpisu. „obč. zák.“ u § nad 880 znamená zák. č. 89/2012 Sb., do § 880 zák. č. 40/1964 Sb. Nerozpozná-li nástroj předpis, označí to ⚠.
  - `soud: "SDEU"` jen Soudní dvůr a Tribunál; bez filtru soudu je na první stránce oddíl s nejlepšími rozhodnutími SDEU. Stanoviska generálních advokátů jsou ve fulltextu řazená za rozhodnutími („[stanovisko generálního advokáta – není rozhodnutí soudu]“): necituj je jako judikaturu.
  - `jazyk: "en"` nebo `"fr"`: rozhodnutí SDEU, která česky nevyšla (starší věci, Tribunál, služební spory); dotaz v tom jazyce.
  - Samostatně, bez soudů ČR: `"ESLP"`, `"OSN"`, `"EVSP"` (česky), `"EUAA"` (anglické abstrakty azylových rozhodnutí), `"CAC"`, `"WIPO"` (spory o domény .eu). Štítek „[text jen německy …]“ u CAC a WIPO je **jazyk řízení**: rozhodnutí mívají anglické, u CAC i české shrnutí, hledej proto vždy anglicky i česky (`strategie/domeny.md`).

### `reserse_dokument` – plný text

- `max_chars` 500 až 50 000; dlouhé dokumenty čti dál s `offset` z konce výstupu.
- **`hledat`** (všechny druhy dokumentů): místo textu nejvýš 20 výskytů s `offset`, nadpisem a ukázkou; slova v okně 40 slov, `"fráze"` doslova, `OR`. Pak otevři stejný dokument s nalezeným `offset` **bez** `hledat`. Hodí se u novel (článek, přechodná ustanovení), cenových výměrů, rozhodnutí úřadů, částek věstníků a důvodových zpráv bez zvláštní části (`"§ 24"`). Blízké tvary se mohou splést (`bodu` → „bude“).
- **`datum`** jen u `usc:…`, `eu:…` a `met:cnb/kurzy`. Znění předpisu ČR k datu vrací `reserse_paragraf`.
- **Spisová značka s více rozhodnutími** (usnesení, nález, u nižších soudů táž značka u více soudů): výstup vypíše varianty s druhem, datem, ECLI a documentId. Vyber tu, která odpovídá citaci; neodpovídá-li žádná nebo víc než jedna, uveď to. U nižších soudů zadávej ECLI nebo celé č. j.
- **Číslo věci SDEU** (`eu:C-311/18`) vrátí přednostně rozsudek, další dokumenty věci vypíše. CELEX: `CJ` rozsudek Soudního dvora, `TJ` Tribunálu, `CO` usnesení, `CC` stanovisko generálního advokáta.

### `reserse_overit` – ověření citací

- Až 30 citací a jeden rozhodný den na volání; druh pozná sám (předpis ČR a EU s odstavcem a písmenem, rozhodnutí soudu, věc SDEU, vyhláška obce s názvem obce, documentId). Neznámou zkratku zákona nahraď číslem předpisu.
- Stavy vysvětluje výstup. Ověřuje existenci a znění k datu, ne výklad. Neuvede-li výstup ověřený odstavec, znamená OVĚŘENO jen paragraf.
- **ČÁSTEČNĚ OVĚŘENO** dostane i ustanovení účinné k datu jen zčásti (zkontroluj, že cituješ účinnou část), novela s dělenou účinností (může dostat i NEÚČINNÉ K DATU, viz `reserse_paragraf`), příloha předpisu ČR, která v něm není, a předpis EU k datu před jeho použitelností (GDPR platí od roku 2016, použije se od 25. 5. 2018: k dřívějšímu dni ho necituj jako použitelné právo).
- **Přílohy:** ověří jen, že příloha existuje („příloha III směrnice 2006/112/ES“, „příloha č. 1 zák. č. 283/2021 Sb.“), ne její bod ani obsah; ten ověř čtením.
- **Akty úřadů a IFRS:** pozná označení většiny aktů (`rozhodnuti-uradu.md`, bod 7) a odstavce IFRS, jeden odstavec na citaci („IFRS 16 odst. 18“; `datum` = začátek účetního období). OECD ověří jen podle documentId (`"oecd:tpg-2022#1.33"`). OVĚŘENO u pokynu GFŘ nebo MF nevylučuje, že ho nahradil novější (`reserse_metodika`). NEROZPOZNÁNO ani NENALEZENO u nich neznamená, že v databázi nejsou.
- **Starší věci SDEU** (do roku 1988, bez „C-“) mohou být NENALEZENO pod číslem s „C-“: zadej ECLI (`ECLI:EU:C:1963:1`).
- U každého OVĚŘENO zkontroluj, že název ve výstupu je ten, který cituješ. „Nerozpoznaná část citace“ znamená, že nástroj ověřil jen zbytek.

### `reserse_metodika` – metodika úřadů a orgánů EU

`zdroj` bez `query` či `predpis` vrátí jen přehled. Výpis k předpisu řadí metodiky a stanoviska před pokyny, otázky a odpovědi, rozhodnutí a kontroly, v každé skupině od nejnovějšího.

| `zdroj` | Co obsahuje, hodnoty `typ` | Na co pozor |
|---|---|---|
| `"gfr"` | `pokyn` (řada D), `pokyn-mf`, `informace`, `metodika` (daňový řád), `kv-kdp`, `kv-kdp-zapis` | U KV KDP je postojem Finanční správy jen „Stanovisko GFŘ“. `jen_platne` vyřadí zrušené a neaktuální, ale **pokyn zrušený jen textem novějšího pokynu může být veden jako platný** (např. GFŘ-D-38 zrušil GFŘ-D-53): je-li k tématu víc pokynů, vyjdi z nejnovějšího a jeho závěrečným článkem ověř, co ruší (`hledat: "\"se ruší\""`). Informaci mohla nahradit novější („Aktualizovaná informace…“). |
| `"uoou"` | `rozhodnuti`, `kontrola`, `kontrolni_plan`, `metodika`, `faq`, `stanovisko`, `vyklad`, `vyjadreni`, `edpb` (EDPB a WP29 česky), `judikatura` (přehledy) | Zveřejňuje jen výběr rozhodnutí; platnost se neeviduje. |
| `"eru"` | `stanovisko`, `sdeleni`, `metodika`, `zasady`, `faq` | `jen_platne` vyřadí neplatná stanoviska. |
| `"edpb"` (anglicky) | `doporuceni`, `stanovisko-cl64`, `zavazne-rozhodnuti` (čl. 65), `rozhodnuti-cl60`; pokyny `typ: "pokyny"` | Rozhodnutí podle čl. 60 zavazují jen účastníky. |
| `"vatcom"` (anglicky) | pokyny Výboru pro DPH, `predpis: "2006/112 čl. 135"` | Názor poradního výboru, cituj s touto výhradou. |
| `"sankce"` | FAQ Komise k sankcím (`predpis: "nařízení 833/2014"`, `"nařízení 269/2014"`) | |
| `"taxud"` | vysvětlivky Komise k DPH (jen režim malých podniků) | |
| `"spravni-komise"` | koordinace sociálního zabezpečení (`predpis: "nařízení 883/2004"`): `rozhodnuti-sk`, `doporuceni`, `koeficienty`, `prumerne-naklady`, `jednaci-rad`; příručky `typ: "guidelines"`; základní rozhodnutí A1 a A2 tu nejsou, čti je přes `reserse_dokument`: `eu:32010D0424(01)` a `eu:32010D0424(02)` | Rozhodnutí Správní komise soudy nevážou. |
| `"ehsv"`, `"ecb"` | stanoviska EHSV (`stanovisko-legislativa`, `stanovisko`) a ECB (`stanovisko-cr` = k návrhům českých zákonů) | Legislativní historie, nezávazné. |
| `"komise-hs"` | česká shrnutí rozhodnutí Komise (`shrnuti-antitrust`, `shrnuti-spojeni`, `shrnuti-dma`, `shrnuti-dsa`) | Úplná rozhodnutí v `reserse_regulator`. |
| `"ns-metodika"` | Metodika NS k náhradě nemajetkové újmy na zdraví, všechny zveřejněné verze částí A–D | `jen_platne: true` = poslední verze (`strategie/ujma.md`). |
| `"cnb"`, `"csu-ceny"`, `"csu"` | úrok z prodlení, repo sazba, kurzy; inflace, indexy cen stavebních prací; průměrná mzda a hodnota bodu | Odvozené údaje. Úrok i přes `predpis: "351/2013 §2"`. |
| `"cpvp"` | články z Časopisu pro právní vědu a praxi od 2024 | Názor autora, CC BY 4.0. |
| `"eu-adr"` | pravidla ADR .eu, doplňková pravidla CAC, .EU Overview 2.0 | |
| `"ela"`, `"eu-osha"`, `"berec"`, `"cis"` | vysílání pracovníků, BOZP (část česky), elektronické komunikace, pokyny k rámcové směrnici o vodě; documentId `ciz:…` | Převážně anglicky, `predpis` jen celý předpis EU. |
| `"oecd"` | viz Dokumenty OECD | |

Anglický text cituj v originále s vlastním českým shrnutím.

### `reserse_eru` – Energetický regulační věstník a rozhodnutí ERÚ

- `druh`: `cenovy_vymer` (od 2025, zkratka `CV`), `cenove_rozhodnuti` (do 2024, `CR`), `rozhodnuti_tar` (nařízení 2017/460), `zprava`, `metodika`, `ostatni`, `rozhodnuti` (pravomocná, hlavně sankční); u rozhodnutí i `prestupky`, `spravni_delikty`, `opatreni_k_naprave`, `pci`, `zasadni_vyznam` (vybrané spory se spotřebiteli; jiná rozhodnutí sporů se nezveřejňují).
- `cislo`: `"cenový výměr 12/2026"`, `"CR 4/2014"`, sp. zn. `"09434/2025-ERU"`, č. j. `"09434-16/2025-ERU"`. `odvetvi`: `"elektřina"`, `"plyn"`, `"teplo"`, `"POZE"`.
- **`platne_k`** vrací jen akty věstníku s účinností. Konec účinnosti je odvozený, důvod je u data. **U minulého dne ověř začátek účinnosti v textu aktu** (`hledat: "\"nabývá účinnosti\""`) a akty téhož roku si vypiš i přes `rok`: u aktu s dělenou účinností může evidované datum patřit jen některým bodům, akt pak ve výpisu chybí nebo je v něm předčasně. Cenová rozhodnutí vydaná před rokem 2025 končí nejpozději 31. 12. 2025 (zák. č. 265/2024 Sb.), u starých je to jen horní mez (⚠). ⚠ nese i starší akt, je-li k témuž dni účinný pozdější se stejným předmětem (POZE): ověř, zda ještě platil. Změnový akt čti se změněným.
- **Ceny a čísla z tabulek** pocházejí z převodu PDF a víceřádková záhlaví bývají rozsypaná: uveď je s odkazem na PDF z výstupu a s výhradou, že je třeba je před použitím porovnat s PDF. Číslo, u kterého převod zjevně nesedí, neuváděj.

### `reserse_regulator` – další úřady a orgány EU

Volání bez parametrů vypíše všechny úřady, řady (`zdroj`), druhy a oblasti s počty. Bez `query` od nejnovějšího; s `predpis` nejdřív metodiky, pak věstníky, nakonec rozhodnutí (u článků Smluv EU nejdřív rozhodnutí); dokumenty s ⚠ (zrušené, nahrazené, neaktuální, k dřívějšímu zákonu) až na konci.

- **`kategorie`:** `rozhodnuti` (u ÚOHS zužuj `oblast`, jinak míchá zakázky a soutěž), `metodika` (i stanoviska, FAQ, benchmarky a dohledová sdělení), `vestnik` (i instrukce a opatření obecné povahy), `qa` (Q&A EBA a ESMA), `ksvs` (kolektivní smlouvy vyššího stupně), `pripad` (karty případů Komise, jen údaje o řízení). Karty se zobrazí jen s touto kategorií nebo s `cislo` a **nemají vazby na předpis**: hledej je přes `query` (podnik, `"Czechia"`), `cislo` nebo `oblast`, ne přes `predpis`.
- **`oblast`:** ÚOHS `vz`, `hs`, `vp`, `vts`, `doprava`; Komise `hs`, `vp`, `fs` (zahraniční subvence), `dma`; metodiky a soft law Komise `stavebni-rad`, `uzemni-planovani`, `dotace`, `mistni-poplatky`, `ucetnictvi`, `financni-kontrola`, `odpady`, `ovzdusi`, `eia`, `bozp`, `pracovni-pravo`, `trestni`, `ip`, `advokacie`, `zivotni-prostredi`, `digital`, `finance`, `spotrebitel`, `energetika`; MPSV `kolektivni-vyjednavani`, `socialni-sluzby`, `hmotna-nouze`, `spod`, `socialni-bydleni`. Také `dane-clo` (DPH, clo, kombinovaná nomenklatura) a `vz-trh` (vnitřní trh, průmysl, veřejné zakázky).
- **`predpis`:** předpis ČR (`"134/2016 §18"`) i EU (`"CRR čl. 92"`, `"MiFID II čl. 24"`, `"IFR čl. 11"`, `"nařízení 1/2003 čl. 7"`, `"SFEU čl. 101"`). Vrátí-li článek předpisu EU nulu, zadej předpis bez článku a článek do `query` (`predpis: "DMA"`, `query: "\"Article 6\""`). „převážně k … (předpis z dotazu jen cituje)“ = dokument se týká hlavně jiného, často dřívějšího předpisu.
- **`cislo`** (č. j., sp. zn., ev. č., částka **s názvem řady**, jinak vrátí částky všech věstníků: `"TV 5/2007"`, `"Cenový věstník 7/2021"`): `"S0635/2021/VZ"`, `"R0187/2020"`, `"FA/SR/PS/2337/2022"`, `"Věstník ČNB 12/2020"`, `"Finanční zpravodaj 5/2019"`, `"O-560501"`, `"PV 2003-2327"`, `"AT.39563"`, `"SA.13630"`, `"2019_4669"`, `"ESMA_QA_1870"`, `"EBA/GL/2019/02"`; u KSVS číslo sdělení ve Sbírce (`"132/2024"`), u Příručky MPSV kapitola (`"VI.2.2.1"`).
- **`vysledek`:** `vyhoveno`, `castecne_vyhoveno`, `zamitnuto`, `zastaveno`, `odmitnuto`, `pokuta`, `napravne_opatreni`, `povoleno`, `potvrzeno`, `zruseno`, `zmeneno`, `smir`; u Q&A `zodpovezeno` a `zamitnuto`. **`instance`** (ÚOHS): `"1"`, `"2"` = rozklad.
- Vazby metodik ministerstev na paragrafy jsou řídké: hledej fulltextem se `zdroj`.

### `reserse_usc` – předpisy obcí a krajů

- `vydavatel` bez ohledu na velikost písmen a diakritiku; u obcí se stejným názvem rozliš `ico` nebo `kraj`. Patří sem i nařízení Státní veterinární správy (`"Krajská veterinární správa pro Jihomoravský kraj"`), ÚKZÚZ a AOPK. `druh: "akt"` = pozastavení účinnosti Ministerstvem vnitra, nálezy ÚS a jiné zveřejněné akty.
- `predpis` = zmocnění (`"565/1990 §14"`); „zákonné zmocnění: …“ odliš od „jen citace v úvodní větě (ne zmocnění)“.
- `platne_k` = účinné podle údajů Sbírky; den po stavu dat nese upozornění, že pozdější předpisy v datech nejsou (obce vydávají vyhlášky o poplatcích koncem roku).
- **Znění ke dni** složí `reserse_dokument` s `usc:…` a `datum`: základní text a za ním texty změn v pořadí účinnosti. Změny nejsou zapracované, pozdější má přednost; úplná znění obce do Sbírky nevkládají. Vazby s hvězdičkou jsou odvozené z textu. Bez `datum` čti změnovou vyhlášku vždy s měněnou.

### `reserse_ifrs` – IFRS přijaté EU

Parametry, výběr znění podle účetního období a výňatky z obsahu IFRS Foundation popisuje `ifrs.md`.

### Dokumenty OECD

- `reserse_souvisejici`: `"OECD MTC čl. 5"` (text článku, přehled komentáře, odstavce s Českou republikou, pozice, historie, změny 2025), `"OECD MTC čl. 5 bod 12"`, `druh: "komentar"` (seznam odstavců), `"TPG 1.33"`, `"GloBE čl. 3.2.1"`. Fulltext: `reserse_metodika`, `zdroj: "oecd"`, `query` anglicky, `typ` `mtc`, `update`, `globe-komentar`, `globe`, `ag`, `utpr`, `tpg`.
- **Celý text (CC BY 4.0):** vzorová smlouva 2025 s komentářem a její změny, konsolidovaný komentář GloBE 2026, administrativní pokyny GloBE 9/2026. Při citaci zachovej „© OECD, CC BY 4.0“ a odkaz.
- **Jen výňatky do 3 000 znaků na volání, bez `offset`:** směrnice o převodních cenách (TPG 2022), pravidla GloBE 2021, pokyny k UTPR. Další pasáž kotvou nebo `hledat`. Parafrázuj, cituj krátce. Čísla článků X.Y.Z pravidel GloBE jsou odvozená, ověř je v originále.

### `reserse_sbirka` a `reserse_stav`

- `reserse_sbirka`: změny ve Sbírce za období (`od`, `do`, bez nich posledních 30 dní) ve čtyřech oddílech – vyšlo, nabývá účinnosti, pozbývá účinnosti, novelizované. Odpovídá na „co platí od 1. 1.“. Novelu s dělenou účinností může uvádět jen ke dni účinnosti celku; řádek „jen část: čl. …“ = dřívější nebo pozdější účinnost části.
- `reserse_stav`: připojení, stav dat ke dni a počty.

## documentId

Identifikátor ber z výstupu nástroje, nesestavuj ho. „…“ = zkrácený příklad.

| documentId | Co to je |
|---|---|
| `cast:123`, `predpis:89/2012 Sb.`, `/eli/cz/sb/2012/89/2014-01-01` | část předpisu z hledání, celý předpis, jeho konkrétní znění |
| `eu:32016R0679`, `eu:32006L0112` s `datum`, `eu:02006L0112-20240101`, `eu:52016AB0060` | předpis EU s recitály, znění k datu, konkrétní konsolidované znění, jiný dokument z Úředního věstníku |
| `eu:62018CJ0311`, `eu:C-311/18` | rozhodnutí SDEU; nemá-li české znění, text anglicky nebo francouzsky s upozorněním |
| `jud:ECLI:CZ:NS:2026:29.CDO.334.2023.1`, `jud:31 Cdo 2273/2022`, `jud:14 C 111/2024-63` | rozhodnutí soudu (funguje i bez `jud:`) |
| `dz:362/6`, `dz:362/6:697` | důvodová zpráva tisku 362 z 6. období, její oddíl |
| `dz:205/8:sd2421`, `dz:205/8:sd2421.4`, `dz:488/9:t2.24` | pozměňovací návrh (sněmovní dokument) a jeho oddíl, usnesení výboru; není to důvodová zpráva vlády, přijetí je odhad z textu |
| `met:gfr/pokyny/GFR-D-59`, `met:uoou/otazky-a-odpovedi/cookies`, `met:eu-adr/2022/adr-rules-2022-cs`, `met:cpvp/2025/39256-poker-jako-sport-a-z-toho-plynouci-danove-a-pravni-dusledky` | metodika, odborný článek |
| `met:cnb/urok-z-prodleni`, `met:cnb/menove-sazby`, `met:cnb/kurzy` (s `datum`), `met:csu-ceny/inflace`, `met:csu-ceny/indexy-cen-stavebnich-praci`, `met:csu/prumerna-mzda-a-hodnota-bodu` | tabulky hodnot |
| `eru:vestnik/2026/cenovy-vymer-12-2026`, `eru:rozhodnuti/2026/…` | akt věstníku ERÚ, rozhodnutí ERÚ |
| `reg:<řada>/<rok>/…`, např. `reg:comp/2020/AT.39563_7279_en`, `reg:comp-pripady/2020/AT.39563` | dokument z `reserse_regulator` |
| `usc:SPP4A2MTN4KDB4MS` | předpis nebo akt Sbírky ÚSC |
| `ciz:eu-adr/2021/CAC-ADREU-008209`, `ciz:wipo-eu/2022/DEU2022-0002`, `ciz:mezisoudy/2026/ESLP_1877-25_2026-11-12` | spor o doménu .eu, překlad ESLP; stejně `ciz:euaa/…` a agentury EU |
| `ifrs:…` | viz `ifrs.md` |
| `oecd:mtc-2025#cl_5`, `#cl_23a`, `#kom_5`, `#kom_5_odst_44.20`, `#pozice_5`, `#cl_5_historie`, `#kom_5_historie`, `#uvod_odst_3`, `#zprava_19_1`; `oecd:mtc-2025-update#zmeny_kom_5`; `oecd:globe-komentar-2026#3.2.1`, `#kap_3_odst_20`; `oecd:globe-ag-2026-09#kap_1` | OECD, celý text |
| `oecd:tpg-2022#1.33-1.36`, `oecd:globe-pravidla-2021#3.2.1` (definice `#def_…`), `oecd:globe-ag-utpr-2026#kap_uvod_odst_3` | OECD, jen výňatek |

## Co databáze obsahuje

Počty jsou řádové, přesné uvádí `reserse_stav`. Nástroje popisuje oddíl výše.

| Oblast | Rozsah |
|---|---|
| Předpisy ČR (e-Sbírka) | Všechna konsolidovaná znění, minulá i budoucí; vyhlášená znění sdělení, usnesení, nálezů ÚS a mezinárodních smluv. Asi 46 tis. předpisů. |
| Novely, chystané změny, důvodové zprávy | Novely po paragrafech; návrhy v projednávání v tomto volebním období; důvodové zprávy a pozměňovací návrhy ze sněmovních tisků od roku 1998. |
| Právo EU (EUR-Lex) | Smlouvy a Listina, předpisy v platnosti s českým textem (některé český text nemají), asi 20 tis. zrušených předpisů, konsolidovaná znění od vstupu ČR do EU, dohody EU v platnosti, prováděcí opatření ČR podle oznámení Komisi. |
| Judikatura ČR | Celá databáze ÚS (105 tis.), NS (170 tis., od roku 1993, a jeho Sbírka) a NSS (85 tis.); krajské soudy ve správním soudnictví (87 tis.); okresní, krajské a vrchní soudy v civilních a trestních věcech (přes 600 tis., jen výběr zveřejněný na rozhodnuti.justice.cz od roku 2020, údaje účastníků nahrazené, např. „[Jméno žalobkyně]“). |
| Judikatura SDEU a mezinárodní | SDEU a stanoviska generálních advokátů česky (28 tis.) a jen anglicky či francouzsky (23 tis.); ESLP, výbory OSN a EVSP z mezisoudy.cz (2,4 tis., jen část rozhodnutí); azylové abstrakty EUAA (5 tis.). |
| Spory o domény .eu | CAC (1,6 tis.) a WIPO (360); pravidla ADR a přehled názorů senátů v `reserse_metodika`, `zdroj: "eu-adr"`. |
| Metodika | GFŘ, ÚOOÚ, ERÚ, orgány EU, Metodika NS, hodnoty ČNB a ČSÚ, články ČPVP: tabulka u `reserse_metodika`. |
| Praxe úřadů ČR | `reserse_regulator`: ÚOHS (`uohs`, metodiky a oznámení `uohs-metodika`), ČNB (`cnb`, opatření obecné povahy `cnb-oop`), finanční arbitr (`finarbitr`), FAÚ (`fau`), Celní správa (`celni`), MF (`mf`: Finanční zpravodaj, Cenový věstník, ceny; `mf-metodika`: ČÚS, místní poplatky, finanční kontrola), ČTÚ (`ctu`: Telekomunikační a Poštovní věstník), MZd (`mzd`: Věstník s cenovými předpisy, stanoviska), MV (`mv`: Věstník vlády pro orgány krajů a obcí), MSp (`msp`: Sbírka instrukcí a sdělení), ČÚZK (`cuzk`: pokyny, stanoviska ke katastrální vyhlášce), NÚKIB (`nukib`), MPSV (`mpsv`, KSVS s `kategorie: "ksvs"`, Příručka pro personální agendu `mpsv-ppropo`), SÚIP (`suip`), MMR (`mmr`: veřejné zakázky, `mmr-stavebni`: stavební řád a územní plánování, asi 240 dokumentů, `mmr-nok`: fondy EU), ÚÚR (`uur`), MŽP (`mzp-metodika`), NSZ (`nsz`), ČAK (`cak`), ÚPV (`upv`, praktická pomůcka `upv-metodika`), SÚKL (`sukl`: Věstník, údaje o řízeních), MPO (`mpo`, výběr stanovisek: živnosti, energetika, ochrana spotřebitele, technické požadavky), věstníky ministerstev (`mzp`, `md`, `msmt`, `mze`). |
| Praxe orgánů EU | `reserse_regulator`, texty převážně anglicky (hledej anglicky): EBA (`eba`), ESMA (`esma`), bankovní dohled ECB (`ecb`), rozhodnutí Komise v hospodářské soutěži, fúzích a veřejné podpoře (`komise-hs`) a podle DMA (`dma`), soft law Komise (`komise-softlaw` soutěž a podpora, `komise-sdeleni` všechny oblasti, `"soft law"` obojí; sdělení Komise má v databázi klíč `reg:komise-sdeleni/…`, ne `eu:<CELEX>`). |
| Energetika | Energetický regulační věstník od 2001, pravomocná rozhodnutí ERÚ od 2011. |
| Místní předpisy | Sbírka právních předpisů ÚSC od 1. 1. 2022: vyhlášky a nařízení obcí a krajů, nařízení SVS, ÚKZÚZ a AOPK, zveřejňované akty (78 tis.). |
| IFRS a OECD | IFRS přijaté EU česky i anglicky, materiály IFRS Foundation, ESMA, stav přijetí (`ifrs.md`); vzorová smlouva OECD 2025, převodní ceny 2022, GloBE. |

**Nejsou** v ní komentáře, knihy ani vzory: `reserse_souvisejici` s `druh: "komentare"`, `"dalsi_knihy"` nebo `"vzory"` vrátí, že zatím nejsou. Odborné články jsou jen z Časopisu pro právní vědu a praxi.
Vše, co v databázi je, je čitelné celé.

**Mezery v datech.** Závisí-li na nich odpověď, uveď je v Rozsahu rešerše a údaj odjinud označ NEOVĚŘENO:

- rozhodnutí ve sporech o domény .cz, podnikové kolektivní smlouvy, interpretace Národní účetní rady, metodická doporučení MV k vyhláškám, stanoviska veřejného ochránce práv;
- texty rozhodnutí SÚKL o ceně a úhradě (jen údaje o řízení, obsah z nich nevyvozuj) a ceny a úhrady jednotlivých léků (seznamy jen s odkazem na datový soubor);
- Věstník MŽP 2004–2016; rozhodnutí ČNB do roku 2008 většinou bez textu; cenová rozhodnutí ERÚ 2003 č. 10 a 23, 2008 č. 4–7, 2009 č. 1–3, 2011 č. 1 a 6;
- u fúzí a veřejné podpory jen část rozhodnutí Komise (fúze 2. fáze a s podmínkami, formální rozhodnutí o podpoře a všechny případy ČR), jinak karta s odkazem;
- vyhlášky obcí a krajů z doby před 1. 1. 2022, které obec do Sbírky nevložila; krajské hygienické stanice v ní předpisy nemají;
- kurzy ČNB po stavu dat; indexy cen stavebních prací starší než 60 měsíců; vysvětlivky Komise k DPH mimo režim malých podniků;
- OECD: starší verze komentáře (jen historie odstavců), příklady ke GloBE, GloBE Information Return, česká znění.

## Co databáze dodá do výstupu rešerše

Závaznost pramene a kam ve výstupu patří:

| Pramen | Závaznost a použití |
|---|---|
| Předpisy ČR a EU, místní předpisy | Právní opora, ve znění k rozhodnému dni. Vyhlášky obcí s vydavatelem a číslem. |
| Cenový výměr a cenové rozhodnutí ERÚ, OOP ČNB | Právní opora. Cenový výměr má formu opatření obecné povahy (§ 3 odst. 3 zák. č. 526/1990 Sb.); cituj číslo věstníku a bod. |
| Judikatura | Rozhodnutí nižších soudů nejsou precedenty: ilustrace, přednost mají krajské (odvolací) a vrchní. Stanovisko generálního advokáta není rozhodnutí soudu. |
| Metodika úřadů, Q&A, soft law Komise | Názor orgánu ke dni vydání, nezávazný pro soud ani účastníka; úřad se ale od vlastní ustálené praxe nemá bez důvodu odchýlit (§ 2 odst. 4 správního řádu, § 8 odst. 2 daňového řádu): oddíl Metodika správních orgánů, ověř, zda ho nenahradil novější (u ČNB to uvádí jen text stanoviska). |
| Pokyny EBA a ESMA | Nejsou závazné, orgány a instituce vynaloží veškeré úsilí, aby se jimi řídily (čl. 16 odst. 3 nařízení č. 1093/2010 a 1095/2010); za ČR se hlásí ČNB (Věstník ČNB). Příručky ECB: ČR není v jednotném mechanismu dohledu, jen nepřímý argument. |
| Rozhodnutí úřadů a Komise | Ilustrace praxe, ne precedent; rozhodnutí Komise zavazuje adresáta. Výklad čl. 101, 102 a 107 SFEU podává SDEU. |
| Finanční arbitr | Orgán mimosoudního řešení spotřebitelských sporů, ne regulátor: nález řeší jeden spor a po uplynutí lhůty k plnění je soudně vykonatelný (§ 17 odst. 2 zák. č. 229/2002 Sb.). Uveď ho zvlášť. |
| Rozhodnutí CAC a WIPO | Rozhodovací praxe ADR, ne soudní rozhodnutí. |
| Důvodová zpráva | Nezávazná, slouží k výkladu. |
| Hodnoty ČNB a ČSÚ | Údaj odvozený z dat: uveď pravidlo z předpisu, rozhodné období, hodnotu a zdroj. Pololetí s „⚠ předběžně“ je jen odhad. |
| Provedení směrnic v ČR | Orientační podklad pro eurokonformní výklad a hledání rozsudků SDEU. |

## Důsledky pro úrovně rešerše

- **Úroveň 2:** komentáře nejsou – uveď to v Rozsahu rešerše. Místo nich projdi metodiku úřadu, který věc vykládá (daně GFŘ, osobní údaje ÚOOÚ a EDPB, stavby MMR a ÚÚR, práce SÚIP a MPSV, místní poplatky MF, dotace NOK, u předpisů EU soft law Komise), důvodovou zprávu a články ČPVP, a označ je tím, čím jsou. U sporných článků EU projdi i rozhodnutí „cituje“.
- **Úroveň 3:** judikatura ÚS, NS a NSS je úplná a hledá se v celém textu. Jako omezení uveď, že rozhodnutí okresních, krajských a vrchních soudů jsou jen výběr zveřejněný od roku 2020 a že u krajských soudů ve správním soudnictví se většinou hledá jen v záhlaví. U otázek s dlouhou judikaturou SDEU (DPH, ochranné známky, služební spory) hledej i anglicky a francouzsky. Kdy je průchod úplný, říká `uroven-3.md`.
- **Bankovní a kapitálová regulace EU:** judikatura je téměř prázdná, úroveň 3 = Q&A EBA k dotčeným článkům a pokyny EBA celé (`strategie/finance.md`).
- **IFRS** má vlastní obsah úrovní (`ifrs.md`, Úrovně u `ifrs`).

## Nadpisy paragrafů

Předpisy jsou v úředním znění ze Sbírky: nadpis je jen tam, kde ho má zákon (§ 504 OZ „Obchodní tajemství“). Nadpis nad skupinou paragrafů uvádí výstup zvlášť jako „Nadpis skupiny paragrafů: …“ (u § 2048 až 2052 OZ „Smluvní pokuta“) – není to nadpis citovaného paragrafu. Redakční nadpisy komerčních databází tu nejsou (§ 1730 OZ nadpis nemá). Obsah ustanovení ověřuj podle odstavců, ne podle nadpisu.

## Jak zdroj označuje části, které nejsou textem pramene

- **Judikatura:** „Právní věta“, hesla a téma připojil soud nebo redakce Sbírky: necituj je jako text rozhodnutí. Ten tvoří „Záhlaví“, „Výrok“ a „Odůvodnění“. „Dotčené předpisy“ u ÚS se vztahují k věci, ne nutně k odůvodnění.
- **Metodika:** u KV KDP návrh poradců × „Stanovisko GFŘ“. „⚠ zrušen …“, „neaktuální“ a „⚠ nahrazeno“ necituj jako platné. Stav „podle CELLAR bez údaje o nahrazení“ = aktuálnost neověřena.
- **„text z OCR skenu“:** chyby v číslech paragrafů a částek ověř podle předpisu.
- **ÚOHS:** „vydáno …“ je datum vydání z textu, právní moc je zvlášť. Před citací datum i výrok ověř v textu; u I. stupně zjisti rozhodnutí předsedy o rozkladu („související rozhodnutí“).
- **EBA a ESMA:** „otázka zamítnuta“ není odpověď, „Question under review“ není výklad. I „konečná odpověď“ může vykládat znění před CRR2 (od 28. 6. 2021) nebo CRR3 (od 1. 1. 2025), často s poznámkou „not yet been reviewed“ a ⚠: porovnej datum odpovědi s historií článku. Rozhodující je článek v hlavičce Q&A, ne zmínka v textu.
- **Rozhodnutí Komise:** veřejné (nedůvěrné) verze; závazné je znění v jazyce adresáta.
- **Finanční arbitr:** Sbírka je výběr nálezů, bez smírně vyřešených sporů. Výsledek ve výpisu je podle výroku dokumentu, „podle webu arbitra (celé řízení)“ se může lišit; cituj výrok. Starší nálezy se mohou týkat dřívějšího zák. č. 284/2009 Sb.
- **MMR (`mmr`, `mmr-stavebni`), ÚÚR, NOK:** ⚠ = dokument k dřívějšímu zákonu (č. 137/2006 Sb., č. 183/2006 Sb.) nebo neaktuální; u dotací sleduj programové období. Datum a limity ověř v textu.
- **ERÚ:** u části rozhodnutí je jen shrnutí z webu. Některé změnové akty z roku 2025 obsahují celý text měněného cenového rozhodnutí.
- **ÚPV:** výběr rozhodnutí; účastníci jsou určeni strojově, ustanovení uvádí úřad jen u části.
- **Věstníky** jsou zčásti po celých částkách: konkrétní předpis najdi v částce parametrem `hledat`.
- **CAC a WIPO:** datum chybí nebo jde o datum podání: ověř ho v textu.

## Doporučené zdroje podle typu dotazu

Ustanovení, rozhodnutí a volání k typu má soubor `strategie/<typ>.md`, u IFRS `ifrs.md`. Tady je jen to, co v nich není:

| Téma | Kromě znění předpisu |
|---|---|
| `tax` | příspěvky KV KDP (`reserse_metodika`, `typ: "kv-kdp"`); u změny sazeb DPH přechodná ustanovení novely (`reserse_dokument`, `predpis:<novela>`, `hledat: "přechodná ustanovení"`); soft law Komise k DPH a clu (`oblast: "dane-clo"`); kurz ke dni (`met:cnb/kurzy` s `datum`); Finanční zpravodaj (`zdroj: "mf"`: starší pokyny D, sdělení ke smlouvám o zamezení dvojího zdanění), metodické informace Celní správy ke spotřebním daním (`zdroj: "celni"`) |
| `dsr`, `privacy` | `reserse_metodika` s `predpis: "GDPR čl. …"`: ÚOOÚ (`zdroj: "uoou"`, česká znění pokynů `typ: "edpb"`) a EDPB (`zdroj: "edpb"`) |
| `hold`, `subpoena` | judikatura k ediční povinnosti i fulltextem s citací (`"§ 129 o. s. ř."`) |
| `ujma` | důvodová zpráva k § 2924 OZ (`dz:362/6:1038`); skutek hledej více slovy („mokrá podlaha“, „uklouzla“) |
| `vz` | NV č. 172/2016 Sb. ve znění k rozhodnému dni (limity) |
| `finance` | důvodová zpráva k § 5a ZPKT (`dz:95/9:83`); skutek u arbitra fulltextem („phishing“, „hrubá nedbalost“, `autorizovan*`) |
| `souteze` | důvodové zprávy k § 22ba ZOHS (`dz:621/6`, `dz:702/7`, `hledat: "\"§ 22ba\""`); nápravná opatření a pokuty Komise `predpis: "nařízení 1/2003 čl. 7"`; výměna informací a účast v jednání: Dole `eu:62013CJ0286`, Eturas `eu:62014CJ0074`, Banco BPN `eu:62022CJ0298`, Expedia `eu:62011CJ0226` |
| `domeny` | kolize se známkou: rozhodnutí ÚPV (`reserse_regulator`, `zdroj: "upv"`) |
| `aml` | `reserse_regulator`, `zdroj: "fau,cnb"` |
| veřejná podpora | rozhodnutí Komise (`zdroj: "komise-hs"`, `predpis: "SFEU čl. 107"`), karty případů (`kategorie: "pripad"`, `oblast: "vp"`, `query` podle podniku nebo `"Czechia"`), ÚOHS (`zdroj: "uohs"`, `oblast: "vp"`) |
| průmyslové vlastnictví (`custom`) | rozhodnutí ÚPV a soudů (`zdroj: "upv"`, `predpis: "441/2003 §4"` nebo `"441/2003 §7"`, fulltext „zaměnitelnost“, „rozlišovací způsobilost“, „dobrá víra“), judikatura NSS a SDEU, nařízení (EU) 2017/1001 |
| předpisy EU a jejich provedení | `reserse_souvisejici` s `druh: "smernice"`, řádek „Provedení v ČR“ v `reserse_eu`, soft law Komise (`zdroj: "soft law"`, `predpis: "AI Act čl. 50"`) |

## Formát citací

Zákon, nařízení EU a judikaturu ČR ukazuje `SKILL.md`. Bez URL, kromě IFRS, OECD a článků ČPVP. Údaje ber z výstupu nástroje, „…“ doplň.

- **GFŘ:** *„Pokyn GFŘ č. GFŘ-D-59 k jednotnému postupu při uplatňování některých ustanovení zákona č. 586/1992 Sb. (ze dne 22. 12. 2022)“*; *„Informace GFŘ k … (ze dne …)“*; *„Příspěvek KV KDP č. 625/30.04.25 (Osvobození příjmů z úplatného převodu kryptoaktiv), stanovisko GFŘ, zápis z jednání ze dne 29. 4. 2026“*.
- **ÚOOÚ:** *„Rozhodnutí předsedy ÚOOÚ č. j. UOOU-01670/14-25 ze dne 31. 1. 2018“*; *„ÚOOÚ, Otázky a odpovědi: Cookies (19. 3. 2024)“*.
- **Důvodová zpráva:** *„Důvodová zpráva k vládnímu návrhu …, sněmovní tisk 362/6, k § 1720 návrhu (§ 1730 OZ)“*.
- **ERÚ:** *„Cenový výměr ERÚ č. 12/2026 ze dne 26. 11. 2026 (Energetický regulační věstník 14/2026), bod …“*; *„Cenové rozhodnutí ERÚ č. 4/2014 ze dne 25. 11. 2014 (Energetický regulační věstník 7/2014)“*; *„Rozhodnutí ERÚ č. j. 09434-16/2025-ERU, sp. zn. 09434/2025-ERU, právní moc 9. 4. 2026“*; *„Výkladové stanovisko ERÚ č. 2/2022 ze dne 10. 6. 2022“*.
- **ÚOHS:** *„Rozhodnutí ÚOHS ze dne 16. 5. 2022, č. j. ÚOHS-16357/2022/500, sp. zn. ÚOHS-S0635/2021/VZ, právní moc 22. 7. 2022“*, u I. stupně s rozkladem *„… ve spojení s rozhodnutím předsedy ÚOHS ze dne …, č. j. …“*.
- **ČNB:** *„Stanovisko ČNB RS2026-02 Správa majetku srovnatelná s obhospodařováním (§ 15 ZISIF) ze dne 24. 2. 2026“*; *„Dohledový benchmark ČNB č. 5/2013 – Propagace pojistných produktů“*.
- **Finanční arbitr:** *„Nález finančního arbitra ze dne 27. 6. 2024, č. j. FA/SR/PS/2337/2022 – 61, sp. zn. FA/SR/PS/2337/2022“* (číslo za pomlčkou je v záhlaví nálezu); starší *„… ze dne 21. 11. 2017, ev. č. FA/32448/2017, sp. zn. FA/PS/1916/2016“*; *„Rozhodnutí finančního arbitra o námitkách ze dne …“* připoj, existuje-li.
- **ÚPV:** *„Rozhodnutí ÚPV ze dne 18. 1. 2022, č. j. O-560501/D20045712/2020/ÚPV, sp. zn. O-560501 (námitky, ochranná známka „medicinka.cz“)“*; soudní rozhodnutí z databáze ÚPV jako rozhodnutí soudu.
- **Ministerstva a další úřady:** *„MMR, metodické doporučení Elektrické ohradníky pro zvířata, košáry, oplocení (5. 1. 2026)“*; *„MMR, metodické sdělení Účinnost a přechodná ustanovení novely stavebního zákona (1. 12. 2026)“*; *„SÚIP, Otázky a odpovědi – pracovněprávní vztahy: Práce přesčas a kratší pracovní doba“*; *„MF, odpověď na dotaz MP/04/2025 – Poplatek ze psů (2. 12. 2025)“*; *„Pokyn obecné povahy NSZ č. 5/2026“*; k dřívějšímu zákonu připoj *„k zák. č. 183/2006 Sb.“*.
- **Věstníky:** *„Finanční zpravodaj 5/2019“*, *„Cenový věstník 7/2021“*, *„Telekomunikační věstník, částka 5/2007“*, *„Sbírka instrukcí a sdělení MSp, částka 5a/2010“*, *„metodická informace Celní správy MI-2025-001“*.
- **EBA, ESMA:** *„EBA, Single Rulebook Q&A 2018_4184 (CRR čl. 213 odst. 1), konečná odpověď ze dne 26. 2. 2021“*, u odpovědi Komise *„… odpověď připravila Evropská komise“*, u Q&A k dřívějšímu znění *„… (vykládá čl. 128 CRR ve znění před nařízením 2024/1623)“*; *„EBA, Obecné pokyny k outsourcingu (EBA/GL/2019/02) ze dne 25. 2. 2019“* (datum z textu); *„ESMA, Q&A ESMA_QA_1870 (APM Guidelines), 27. 1. 2017“*.
- **Komise:** *„Rozhodnutí Komise ze dne 17. 12. 2020 ve věci AT.39563 – Retail Food Packaging (veřejná verze)“*, *„… ve věci SA.… – …“*, *„… ze dne 23. 7. 2026 ve věci DMA.100193 – Alphabet – Online Search Engine – Google Search – čl. 6 odst. 5“*; *„Oznámení Komise o ochraně před pokutami a snížení pokut v případech kartelů (Úř. věst. C 298, 8. 12. 2006, s. 17), bod 26“*; *„Sdělení Komise – Pokyny k plnění povinností týkajících se transparentnosti … podle článku 50 nařízení (EU) 2024/1689 (CELEX 52026XC06005)“*.
- **SDEU:** *„rozsudek Soudního dvora ze dne 6. 7. 2006, Kittel a Recolta Recycling, C‑439/04 a C‑440/04, EU:C:2006:446, bod …“* (údaje z prvního řádku `reserse_dokument`). Bez českého znění: *„rozsudek Tribunálu ze dne 23. 10. 2017, Galletas Gullón v. EUIPO, T‑404/16, EU:T:2017:745, bod … (české znění neexistuje; vlastní překlad z angličtiny)“*.
- **Spory o domény .eu:** *„rozhodnutí Rozhodčího soudu při HK ČR a AK ČR (CAC) ze dne 10. 11. 2021, č. CAC-ADREU-008209 (creditosportivo.eu), jazyk řízení italština“*; *„WIPO, rozhodnutí ve věci DEU2022-0034 (bb-hotels.eu) ze dne 29. 12. 2022“*.
- **EUAA:** *„abstrakt EUAA Case Law Database (CaseLawID 855) k rozsudku ESLP ze dne 5. 11. 2019, A.A. proti Švýcarsku, č. 32218/17“* – cituj rozhodnutí soudu, abstrakt jen jako zdroj.
- **Místní předpis:** *„Obecně závazná vyhláška obce Drslavice č. 1/2026, o nočním klidu, vyhlášená 7. 4. 2026 (Sbírka právních předpisů ÚSC)“*.
- **Hodnoty:** *„úrok z prodlení 11,50 % ročně (repo sazba ČNB 3,50 % k 1. 7. 2025 + 8 p. b., § 2 NV č. 351/2013 Sb.; údaj odvozený z dat ČNB)“* – při prodlení od 1. 1. 2026 *„§ 2 odst. 1“*; *„míra inflace 2,5 % (průměrná roční, 2025, ČSÚ)“*.
- **Odborný článek:** *„Brothánek, P. Poker jako sport a z toho plynoucí daňové a právní důsledky. Časopis pro právní vědu a praxi, 1/2025, s. 99–138 (CC BY 4.0)“* s odkazem z výstupu.
- **Komentář** (mimo databázi, má-li ho uživatel): *„Příjmení, I. a kol. Název. Komentář. X. vydání. Místo: Nakladatel, rok, komentář k § …“*.
- **IFRS:** *„IFRS 16 odst. B34 (nařízení (EU) 2023/1803, konsolidované znění ke dni 30. 7. 2025; období od 1. 1. 2026)“* s odkazem z řádku `URL:`, v oddílu Citace `- **IFRS 16 odst. B34** (IFRS 16.B34) – CS: „…“ (EN: „…“)`; text mimo konsolidaci *„nařízení Komise (EU) 2026/2694, příloha, IFRS 18 odst. C2“*; *„IFRS 16 BC156 (Basis for Conclusions, edice 2026 Required)“* jen parafrází; *„IFRIC Update, listopad 2019, agendové rozhodnutí ‚Lease Term and Useful Life of Leasehold Improvements‘ (IFRS 16 a IAS 16)“*; *„ESMA, rozhodnutí EECS/0121-03“*; *„ESMA, European common enforcement priorities for 2025 corporate reporting (14. 10. 2025)“*.
- **OECD:** *„čl. 5 odst. 1 Modelové smlouvy OECD (OECD Model Tax Convention 2025)“*, *„Komentář OECD k čl. 5, odst. 44.10“*, *„… odst. 209 (observace ČR)“* s dovětkem „© OECD, CC BY 4.0“ a odkazem https://doi.org/10.1787/db32e18b-en: nejdřív cituj konkrétní smlouvu (Sb. m. s.), komentář je výkladová pomůcka. *„Consolidated Commentary to the GloBE Model Rules (2026), Article 3.2.1, para. 22“* vždy s českým předpisem (zák. č. 416/2023 Sb.) a směrnicí (EU) 2022/2523. *„OECD Transfer Pricing Guidelines 2022, odst. 1.33“* parafrází.

## Adresy

Pro ověření mimo databázi, do citací nepatří: e-Sbírka https://e-sbirka.gov.cz/ · NALUS https://nalus.usoud.cz/ · Sbírka NS https://sbirka.nsoud.cz/ · vyhledávač NSS https://vyhledavac.nssoud.cz/ · Finanční správa https://financnisprava.gov.cz/ · ÚOOÚ https://uoou.gov.cz/ · ERÚ https://eru.gov.cz/ · sněmovní tisky https://www.psp.cz/ · Sbírka ÚSC https://sbirkapp.gov.cz/ · ÚOHS https://uohs.gov.cz/ · ČNB https://www.cnb.cz/ · finanční arbitr https://finarbitr.gov.cz/ · nižší soudy https://rozhodnuti.justice.cz/ · spory o domény .eu https://eu.adr.eu/ (CAC), https://www.wipo.int/amc/ (WIPO) · ESLP https://hudoc.echr.coe.int/
