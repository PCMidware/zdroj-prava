# Strategie `dotace` – dotace a fondy EU (doplňková strategie)

> Čti po určení typu dotazu (Krok 1 ve `SKILL.md`). Obecná pravidla `SKILL.md` (úroveň rešerše, ověření citací podle znění, Kontrola citací, Formát výstupu) platí dál; tento soubor je výchozí bod, ne úplný výčet.

## Výchozí ustanovení a zdroje

**Rozsah typu:** (doplňková strategie k `vz`, `stavebni` a `custom`: zakázky příjemce dotace mimo ZZVZ, způsobilé výdaje, porušení rozpočtové kázně a finanční opravy, vrácení dotace a prominutí odvodu, kontrola poskytovatele a finanční kontrola, veřejná podpora a de minimis)

**Ustanovení:** nejdřív urči poskytovatele – stát a státní fond × obec a kraj – a zda jsou v dotaci peníze EU; podle toho se liší předpis, lhůta i úřad. U každého bodu přečti uvedené paragrafy celé: podmínky, výjimky a částky tu zpravidla nejsou, jen upozornění, na co si dát pozor.

- **Stát** (zák. č. 218/2000 Sb.):
  - § 14 odst. 5 (nižší odvod stanovený v rozhodnutí), **§ 14e** (nevyplacení dotace; **krátká lhůta pro námitky: 15 dnů** od obdržení informace), **§ 14f** (výzva k nápravě nebo k vrácení; včasné splnění má příznivý následek), § 15 (odnětí dotace; od 1. 1. 2027 časová mez)
  - § 3 písm. e) a § 44 odst. 1 (co je neoprávněné použití), **§ 44a** celý (výše odvodu, více porušení, nejnižší částka, penále a jeho strop, kdo rozhoduje a do kdy)
  - Prominutí: § 44a odst. 12 a 13 (**žádost do 1 roku** od právní moci platebního výměru; kdo rozhoduje). **Odvod peněz krytých z rozpočtu EU podle § 44 odst. 2 písm. a), b) a i) prominout nelze**
- **Obec a kraj** (zák. č. 250/2000 Sb.): § 10a (veřejnoprávní smlouva; odst. 6 nižší odvod), § 10b (kdo rozhoduje spory ze smlouvy), **§ 22** celý (odvod, výzva k nápravě, penále, kdo rozhoduje a do kdy; prominutí odst. 14 a 15 – **žádost do 1 roku** od právní moci výměru)
- **Penále se od 1. 1. 2022 změnilo:** přechodná ustanovení zák. č. 484/2020 Sb. (čl. II bod 4 pro stát, čl. IV pro obce a kraje)
- **Peníze EU – jiná lhůta:** nařízení (ES, Euratom) č. 2988/95 čl. 3, od 19. 2. 2025 § 19 zák. č. 248/2000 Sb.; počátek, přerušení, pokračující nesrovnalost a nejzazší lhůtu ověř v pokynu GFŘ ke lhůtám (níže)
- **Kontrola:** zák. č. 255/2012 Sb. (§ 13 **námitky proti protokolu: 15 dnů** od doručení, nestanoví-li protokol delší lhůtu), zák. č. 320/2001 Sb. do 31. 12. 2026, od 1. 1. 2027 zák. č. 231/2025 Sb., o řízení a kontrole veřejných financí (přechodná ustanovení § 41)
- **Veřejná podpora:** čl. 107 SFEU, de minimis nařízení (EU) 2023/2831 čl. 2 odst. 2 (pojem jeden podnik) a čl. 3 (strop za období) – `reserse_eu`
- **Zakázky příjemce** nad limity ZZVZ: strategie `vz` (i § 4 odst. 2 ZZVZ: kdy je zadavatelem i příjemce hradící zakázku z veřejných peněz)

**Další opora:**

- **NOK** (`reserse_regulator`, `zdroj: "mmr-nok"`, `oblast: "dotace"`): metodický pokyn pro oblast zadávání zakázek (2021–2027), pro 2014–2020 příloha 12 a metodická stanoviska, finanční toky, způsobilé výdaje, porušení pravidel. **U každého dokumentu zkontroluj programové období a verzi** (výpis je uvádí v záhlaví; dokumenty 2014–2020 se na projekty 2021–2027 nepoužijí)
- **GFŘ** (`reserse_metodika`, `predpis: "218/2000 §44a"`, `zdroj: "gfr"`, `jen_platne: true`): stanovení odvodů GFŘ-D-53, prominutí GFŘ-D-69 (stát) a GFŘ-D-70 (zák. č. 250/2000 Sb.); GFŘ-D-53 zrušil GFŘ-D-38 a dokončí se podle něj i dříve zahájená řízení (čl. V) – starší GFŘ-D-38 a GFŘ-D-27 necituj jako platné, i kdyby je tak výpis vedl; pokyn ke lhůtám (`query: "nesrovnalost lhůta odvod"`)
- **MF** (`reserse_regulator`, `zdroj: "mf-metodika"`, `oblast: "financni-kontrola"`): FAQ a stanoviska k finanční kontrole, k zák. č. 320/2001 Sb.
- **MPSV** (`zdroj: "mpsv"`, `oblast: "dotace"`): OPZ+, Národní plán obnovy. **Komise** (`zdroj: "soft law"`): finanční opravy, veřejná podpora. **ÚOHS** (`zdroj: "uohs"`, `oblast: "vp"`)
- **Judikatura** (`reserse_hledat`, `judikatura: true`, `soud: "NSS"`, `query: "\"porušení rozpočtové kázně\""`): výchozí je rozšířený senát 1 Afs 291/2017-33 (přiměřenost odvodu; ke znění do 29. 12. 2011 – u novějších případů ověř navazující judikaturu)

**Poznámka:**

- **Ne každé porušení znamená vrácení celé dotace:** porovnej podmínku v rozhodnutí nebo smlouvě, stanovený nižší odvod, možnost nápravy a přiměřenost. Rozliš tři různé věci: nevyplacení nebo krácení poskytovatelem, výzvu k vrácení a odvod vyměřený správcem daně – každá má jinou obranu a lhůtu
- Metodiky NOK a MF nejsou závazné pro soudy, ale poskytovatel je zpravidla převezme do podmínek dotace – závazné je to, co stojí v rozhodnutí o poskytnutí dotace (ve smlouvě) a v pravidlech výzvy. Ta v databázi nejsou: vyžádej je, jinak to uveď jako omezení

**Ověřeno:** 24. 12. 2026

## Rozhodný den (`datum`)

Pro povinnost a odvod den porušení (použití nebo zadržení peněz), pro postup úřadu den úkonu; při změně zákona rozhodují přechodná ustanovení. O námitkách podle § 14e zák. č. 218/2000 Sb. podaných od 1. 1. 2027 rozhoduje poskytovatel, o dříve podaných ten, kdo stojí v jeho čele (zák. č. 155/2026 Sb. čl. III bod 1).

## Kdy doporučit advokáta nebo daňového poradce (Krok 3)

Vedle situací u tématu, ke kterému rešerše patří:

- Kontrola poskytovatele, auditního orgánu nebo finančního úřadu, výzva k vrácení dotace nebo platební výměr za porušení rozpočtové kázně
- Navržená nebo uložená finanční oprava, podezření na střet zájmů nebo podvod
- Běží lhůta k nápravě, námitkám, odvolání nebo žádosti o prominutí
- Nejasné, která pravidla výzvy nebo verze metodického pokynu se na projekt vztahují

## Upřesnění rešerše (Krok 4)

Údaje, které mění, které ustanovení, judikatura, metodika nebo znění se hledá (`SKILL.md`, Krok 4). Údaje jen k aplikaci na případ (jména, částky, obsah dokladů, spisové značky, konkrétní den konce lhůty) nežádej.

- Program, výzva a programové období, poskytovatel a datum rozhodnutí o poskytnutí dotace
- Zda jde o peníze státu, obce či kraje, nebo EU, a zda podmínky stanoví nižší odvod
- Co bylo porušeno a kdy, jaký dokument přišel (výzva, protokol, platební výměr) a den doručení
- Předpokládaná hodnota zakázky a režim (podle ZZVZ, nebo podle pravidel poskytovatele)
- Stav projektu (příprava, realizace, udržitelnost) a probíhající kontroly
