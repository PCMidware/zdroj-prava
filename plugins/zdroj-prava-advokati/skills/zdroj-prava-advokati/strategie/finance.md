# Strategie `finance` – finanční a platební služby

> Čti po určení typu dotazu (Krok 1 ve `SKILL.md`). Obecná pravidla `SKILL.md` (úroveň rešerše, ověření citací podle znění, Kontrola před odesláním, Formát výstupu) platí dál; tento soubor je výchozí bod, ne úplný výčet.

> **Podvodná nebo cizí platba – první krok hned v úvodu odpovědi, i když se teprve ptáš na okolnosti nebo úroveň rešerše:** **neprodleně to oznámit bance** (zablokovat kartu, přístup i aplikaci, požádat o zastavení platby nebo o zajištění peněz u banky příjemce) **a policii**, uschovat záznam o oznámení a zprávy od podvodníka; pak písemná reklamace. Na rychlosti závisí záchrana peněz i nárok (§ 165 písm. b) a § 188 ZPS, SDEU C-665/23).

## Výchozí ustanovení a zdroje

**Rozsah typu:** (neautorizované a nesprávně provedené platby, zneužití platebního prostředku; spotřebitelský úvěr; spory spotřebitele s bankou nebo jinou finanční institucí, finanční arbitr; samostatně **obezřetnostní požadavky bank a investičních podniků**. Pojištění viz `insurance`, AML viz `aml`)

**Ustanovení (ověřená):** U každého bodu přečti uvedené paragrafy celé; výjimky a podmínky tu zpravidla nejsou.

- **Platby** – zák. č. 370/2017 Sb., o platebním styku (ZPS): **§ 156** (autorizace souhlasem plátce), **§ 165** (ochrana bezpečnostních prvků, oznámení zneužití bez zbytečného odkladu), **§ 181** (náprava neautorizované platby), **§ 182** (kdy ztrátu nese plátce), **§ 183–186** (nesprávně provedená platba; § 186 chybné číslo účtu: platba je provedena správně, banka jen vyvine úsilí o vrácení a na písemnou žádost sdělí údaje potřebné k vymáhání), **§ 187** (banka dokládá, že platba byla ověřena, zaznamenána a neovlivněna poruchou, jinak platí, že je neautorizovaná nebo nesprávně provedená; náhrada škody není vyloučena), **§ 188** (oznámení), **§ 223** (silné ověření), **§ 258** (reklamaci vyřídit do 15 pracovních dnů po obdržení, při překážce nezávislé na bance nejpozději do 35); směrnice (EU) 2015/2366 (PSD2) **čl. 71–74**
- **Spotřebitelský úvěr** – zák. č. 257/2016 Sb.: **§ 86, 87** (úvěruschopnost), **§ 117** (předčasné splacení), **§ 118** (odstoupení), **§ 122** (prodlení)
- **Finanční arbitr** – zák. č. 229/2002 Sb. (ZFA): **§ 1 odst. 1** (jen spory spotřebitele, mj. platby, úvěry, investice, životní pojištění, stavební spoření), **§ 8** (řízení na návrh; na promlčení a prekluzi má účinky žaloby), **§ 9** (návrh je nepřípustný, rozhodl-li nebo rozhoduje-li soud, arbitr nebo rozhodce), **§ 10 odst. 1** (mj. doklad o neúspěšné výzvě instituci), **§ 16** (námitky do 15 dnů od doručení nálezu; rozhodnutí o nich je konečné jen u arbitra – spor lze pak žalobou předložit soudu podle **§ 244 a násl. OSŘ do 2 měsíců** od doručení rozhodnutí, zmeškání nelze prominout, **§ 247**; bez námitek je žaloba nepřípustná), **§ 17** (pravomocný nález je soudně vykonatelný)
- **Obezřetnostní požadavky** – viz Evropská obezřetnostní regulace níže

**Rozhodný den:** u platby den transakce a den oznámení; u úvěru den uzavření smlouvy – novela zák. č. 217/2026 Sb. platí od 1. 2. 2027 a dřívější úvěry se řídí dosavadním zněním (čl. II bod 1)

**Další opora:**

- **Finanční arbitr:** `reserse_regulator`, `zdroj: "finarbitr"`; krátký fulltext podle skutku (`"úvěruschopnost"`, `"neautorizované platební transakce"`), `vysledek: "vyhoveno,castecne_vyhoveno"` nebo `"zamitnuto"` – projdi obě strany; `cislo: "FA/SR/PS/2337/2022"`; v dlouhém nálezu `reserse_dokument` s `hledat`
- **SDEU a soudy:** C-70/25, C-665/23, C-282/10; `reserse_souvisejici` s `query: "PSD2 čl. 74"`; k úvěrům NS **33 Cdo 3675/2021** (při neplatnosti podle § 87 nemá poskytovatel nárok na sjednané úroky a poplatky; zákonné úroky z prodlení až po uplynutí doby přiměřené možnostem spotřebitele)
- **ČNB:** dohledová sdělení a stanoviska (`zdroj: "cnb"`), nezávazný výklad orgánu dohledu; opatření obecné povahy (`zdroj: "cnb-oop"`) jsou pro adresáty závazná – cituj je v Právní opoře s účinností
- **EBA a ESMA:** `zdroj: "eba"` nebo `"esma"`, `kategorie: "qa"`, `predpis: "PSD2 čl. 97"`, fulltext **anglicky**; `vysledek: "zodpovezeno"` vynechá zamítnuté otázky

**Poznámka:** Nález arbitra rozhoduje spor, uváděj ho jako rozhodovací praxi, ne jako stanovisko úřadu. Q&A EBA a ESMA nejsou závazné; u jejich pokynů orgány a instituce vynaloží veškeré úsilí k dodržení (čl. 16 odst. 3 nařízení č. 1093/2010 a 1095/2010).

**Ověřeno:** 24. 12. 2026 – celý soubor podle znění

## Zvláštní pravidla

### Neautorizovaná nebo podvodná platba

**1. Kdo platbu skutečně potvrdil?** Rozhoduje souhlas plátce (§ 156), ne to, že seděl kód nebo PIN (čl. 72 odst. 2 PSD2: samotný záznam o použití prostředku nemusí stačit). Zjisti, kdo, na kterém zařízení a co přesně potvrdil:

- **Autorizovaná:** klient **sám potvrdil** právě tuto platbu ve své aplikaci, byť pod vlivem podvodníka – nálezy FA/SR/PS/2337/2022 z 27. 6. 2024 (svým PINem) a 2475/2022, MS v Praze 29 Co 231/2024-177. § 181 a 182 se pak nepoužijí; zbývá posoudit jiné porušení povinností bankou.
- **Neautorizovaná:** klient **jen vyzradil** přihlašovací údaje nebo kód z SMS a platbu potvrdil pachatel (nález FA/SR/PS/2856/2023 z 27. 3. 2025; stejný skutkový stav v C-70/25, bod 15), nebo ji pachatel potvrdil v aplikaci aktivované na svém zařízení (nálezy FA/SR/PS/1987/2022 a 291/2023). **Neznamená to jistý úspěch:** arbitr v těchto věcech posoudil jednání klienta jako hrubou nedbalost a ztrátu, o které rozhodl, nesl klient (§ 182 odst. 1 písm. b)); nálezy jsou ale starší než C-70/25.

**2. Kdo nakonec nese ztrátu (§ 182):**

- plátce nejvýš **50 eur** u ztraceného, odcizeného nebo zneužitého prostředku; nic, nemohl-li ztrátu či zneužití zjistit předem nebo je způsobil poskytovatel, a nejednal-li podvodně,
- plátce **vše** při podvodu nebo při úmyslném či hrubě nedbalém porušení § 165,
- **banka** bez ohledu na nedbalost plátce (jen ne při jeho podvodu), vznikla-li ztráta po oznámení, neumožnila-li oznámení kdykoli, nebo nepožadovala-li silné ověření, ač měla (odst. 3).

**3. Musí banka vrátit peníze hned?** Zákon a výklad SDEU se rozcházejí:

- § 181 odst. 1: vrátit nejpozději do konce následujícího pracovního dne po zjištění nebo oznámení; podle **odst. 4** to neplatí, nese-li ztrátu plátce, tedy i při hrubé nedbalosti. Odst. 3: lhůta nezačne běžet, má-li banka důvod se domnívat, že podvodně jednal plátce, a písemně to s odůvodněním oznámí orgánu dohledu.
- **SDEU C-70/25** (15. 10. 2026, `eu:62025CJ0070`) k čl. 73 odst. 1 a čl. 74 odst. 1 PSD2: okamžité vrácení banka nemůže odmítnout proto, že plátce umožnil platbu hrubou nedbalostí. Jediná výjimka je důvodné podezření, že podvodně jednal **sám klient**, písemně sdělené příslušnému orgánu (body 33 a 39). **Neznamená to, že ztrátu ponese natrvalo:** potom může po plátci náhradu požadovat za podmínek čl. 74 odst. 1 (body 38, 42 a 46), hrubou nedbalost prokazuje ona (bod 40, čl. 72 odst. 2 PSD2; § 187 ZPS upravuje jen doložení, že platba byla ověřena a správně zaznamenána).
- **Jak to uvést:** § 181 odst. 4 dál platí a jeho text je opačný. Směrnice sama neukládá povinnosti soukromé osobě, tedy ani bance vůči klientovi (C-282/10, `eu:62010CJ0282`, body 37 a 42); soud zákon vykládá v co největším rozsahu v souladu s ní, ne však proti jeho znění (body 24 a 25). Popiš rozpor, závěr označ jako výklad a doporuč advokáta. Netvrď, že odst. 4 neplatí ani že vrácení je jisté. Rozhodnutí arbitra nebo českého soudu k C-70/25 v databázi zatím není (24. 12. 2026).

**4. Lhůta k oznámení (§ 188):** bez zbytečného odkladu po zjištění, **nejpozději do 13 měsíců** od odepsání; při opožděném oznámení a námitce banky se právo nepřizná. Neběží, dokud banka nesplní informační povinnosti (odst. 3). **C-665/23** (k předchozí směrnici 2007/64, obdoba čl. 71 PSD2): 13 měsíců nestačí, neoznámí-li uživatel platbu neprodleně po zjištění; u ztraceného, odcizeného nebo zneužitého prostředku ale nárok ztrácí, jen opozdil-li se úmyslně nebo z hrubé nedbalosti, a u série plateb jen za ty takto opožděné.

### Spotřebitelský úvěr (zák. č. 257/2016 Sb.)

- **Úvěruschopnost:** § 86 a **§ 87** celé (následek porušení pro smlouvu i splácení; do 28. 5. 2022 jen na námitku v lhůtě, od 1. 2. 2027 domněnka úvěruschopnosti – § 87 odst. 2).
- **Předčasné splacení** kdykoli (**§ 117**, přečti celý): náhrada jen účelně vynaložených nákladů se stropem, který se liší podle druhu úvěru a zbývající doby (odst. 2 a 4), a **případy bez náhrady** (odst. 3, mj. hypotéka mimo fixaci, prodej nemovitosti, vypořádání společného jmění – s podmínkami). U úvěru na bydlení se pravidla změnila od 1. 9. 2024; u dobíhající starší fixace platí znění do 31. 8. 2024 (čl. XV bod 2 zák. č. 462/2023 Sb.; `datum: "2024-08-31"`).
- **Odstoupení do 14 dnů** od uzavření, jen u úvěru jiného než na bydlení (**§ 118**: prodloužení lhůty při chybějících informacích, vrácení jistiny a úroku v krátké lhůtě).
- **Prodlení:** **§ 122** (co lze po spotřebiteli žádat, stropy smluvní pokuty a úroku).

### Evropská obezřetnostní regulace (CRR, IFR, IFD, CRD a jejich provedení v ZPKT a zákoně o bankách)

**Evropská obezřetnostní regulace** je pro banky a investiční podniky, ne pro jejich klienty. Judikatura k ní je prakticky prázdná, výklad podává EBA.

- **Nejdřív urči režim:** (a) „instituce“ podle CRR – banka nebo systémově významný obchodník (§ 6b ZPKT; prahy 30 mld. EUR, čl. 4 odst. 1 bod 1 písm. b) CRR); (b) investiční podnik uplatňující CRR – obchodování na vlastní účet nebo upisování a aktiva aspoň 15 mld. EUR (čl. 1 odst. 2 IFR), rozhodnutí ČNB při aktivech od 5 mld. EUR (čl. 5 IFD, § 5a ZPKT), nebo povolení pro dceřiný podnik v konsolidovaném dohledu (čl. 1 odst. 5 IFR); (c) ostatní investiční podniky v režimu IFR/IFD, malý a nepropojený podle čl. 12 IFR. Označení „třída 1 mínus, 2, 3“ jsou zkratky praxe, IFR je nezná. Porušení prahové hodnoty podle čl. 1 odst. 2 oznámí podnik orgánu dohledu bez zbytečného odkladu (čl. 1 odst. 3 IFR).
- **CRR** (nařízení č. 575/2013) **čl. 92 odst. 1:** CET1 4,5 %, T1 6 %, celkový 8 %, **pákový poměr 3 %** (písm. d)).
- **IFR** (nařízení 2019/2033): **čl. 9 odst. 1 písm. a) až c)** (složení kapitálu; poměry jsou vzorce, které databáze nevrací), **čl. 11** (požadavek D = nejvyšší z fixních režijních nákladů, čl. 13, trvalého minima, čl. 14, a K-faktorů, čl. 15; malý a nepropojený podnik jen vyšší z prvních dvou), **čl. 22** (K-NPR), **čl. 57** (nižší požadavky podle odst. 3, 4 a 6 skončily 26. 6. 2026; K-NPR podle odst. 2 do 26. 6. 2026, nebo do použití FRTB u bank, nastane-li později). Kategorie expozic CRR se v režimu IFR nepoužijí.
- **ZPKT** (zák. č. 256/2004 Sb.): **§ 8a** (počáteční kapitál 75 000, 150 000 nebo 750 000 EUR podle služeb), **§ 137a** (dodatečný požadavek ČNB).
- **Q&A k článku, který se po odpovědi změnil:** porovnej datum odpovědi s historií článku (CRR2 hlavně od 28. 6. 2021, CRR3 hlavně od 1. 1. 2025; `reserse_eu` s `datum`). Starší odpověď uveď jen s výhradou, nebo ji vynech a důvod napiš do Rozsahu rešerše. Odpověď připravená Evropskou komisí má vyšší váhu.
- **Úroveň 2:** znění článků a ZPKT, Q&A EBA k nim (`predpis: "CRR čl. 92"`, `"IFR čl. 11"`), dotčené pokyny EBA (např. SREP EBA/GL/2022/09, odměňování EBA/GL/2021/13) a stanoviska ČNB.
- **Úroveň 3:** navíc **všechna** Q&A k dotčeným článkům (i zamítnuté otázky jako signál nejasnosti), celé pokyny EBA k tématu a oznámení ČNB o jejich dodržování, Q&A ESMA při dotčení MiFID II, historie článků a rozsudky SDEU, existují-li. Rešerše judikatury soudů ČR se nedělá; uveď to.
- Q&A a pokyny patří do oddílu Metodika správních orgánů, anglický citát s překladem označeným jako vlastní.

## Spouštěče eskalace (Krok 3)

Vedle univerzálních spouštěčů ze `SKILL.md`:

- Banka nebo jiná instituce odmítla vyhovět a jde o spor, řízení u finančního arbitra nebo soudu
- Je podezření na trestný čin (podvod, phishing) nebo jde o součinnost s policií (zároveň univerzální spouštěč)
- Běží nebo končí lhůta (oznámení a 13 měsíců podle § 188 ZPS, 15 dnů na námitky proti nálezu arbitra, 2 měsíce na žalobu po rozhodnutí o nich, 14 dnů na odstoupení od úvěru)
- Závěr stojí na C-70/25 proti textu § 181 odst. 4 ZPS
- Klient je sám poskytovatelem platebních nebo finančních služeb, nebo jde o jeho dohledovou povinnost vůči ČNB (u obezřetnostních požadavků podle CRR, IFR a IFD vede spouštěč k označení návrhu a kontrole specialistou, ne k důkladné rešerši judikatury: doporučená úroveň je 2, obsah úrovně 3 viz Evropská obezřetnostní regulace v tomto souboru)
- Hrozí překročení prahu (15 nebo 30 mld. EUR aktiv), změna režimu (IFR × CRR) nebo nesplnění kapitálového požadavku
- Klient není spotřebitel (finanční arbitr nerozhoduje) nebo jde o přeshraniční platbu

## Údaje k doplnění (Krok 4)

**Finanční a platební služby:**

- Kdo je klientem (spotřebitel, podnikatel) a s jakou institucí je spor
- Druh služby a platebního prostředku (karta, internetové bankovnictví, aplikace, převod)
- Datum a částka transakce, datum odepsání z účtu (lhůta 13 měsíců)
- Jak byla platba potvrzena a kým (text SMS nebo notifikace, co aplikace zobrazila) – autorizovaná, nebo neautorizovaná
- Kdy a jak klient zneužití oznámil, reklamace a odpověď instituce

**Spotřebitelský úvěr:**

- Datum uzavření smlouvy, druh úvěru (na bydlení, jiný), konec fixace a co poskytovatel zjišťoval o příjmech a výdajích

**Obezřetnostní požadavky** (`finance` – banky a investiční firmy):

- Druh subjektu a povolení: banka, obchodník s cennými papíry, investiční společnost; **investiční služby** podle povolení (zejména obchodování na vlastní účet a upisování s povinností upsat, držení majetku zákazníků, obhospodařování)
- **Aktiva** individuálně i ve skupině (průměr za 12 měsíců; prahy 5, 15 a 30 mld. EUR) a ukazatele pro malý a nepropojený podnik (AUM, objednávky, bilanční suma, výnosy)
- **Skupina:** součást bankové nebo investiční skupiny, konsolidovaný dohled, mateřská osoba ve třetí zemi
- **Třída** (pokud ji klient zná): instituce podle CRR, třída 1 mínus (CRR podle čl. 1 odst. 2 IFR nebo rozhodnutí ČNB podle § 5a ZPKT), třída 2, třída 3 (malý a nepropojený podnik); rozhodnutí nebo opatření ČNB, která se klienta týkají
- Konkrétní článek nebo výkaz (COREP, IF), druh expozice nebo pozice a rozhodný den (znění CRR po CRR3, přechodná ustanovení IFR)

## Kategorie odpovědi

### 10. Finanční a platební služby

**Podkategorie**: neautorizovaná nebo podvodná platba; reklamace nebo výzva instituci; podklad k návrhu finančnímu arbitrovi; spotřebitelský úvěr; obezřetnostní požadavky.

**Klíčové prvky**: okamžité kroky a lhůty; autorizovaná, nebo neautorizovaná platba (§ 156 ZPS); okamžité vrácení × konečné rozdělení ztráty (§ 181, 182, C-70/25) a důkazní břemeno (§ 187, čl. 72 PSD2); praxe finančního arbitra jako rozhodovací praxe ve sporech. U obezřetnostních požadavků: předpoklady o klientovi (služby, aktiva, skupina), režim s ustanoveními, výklad EBA s datem a výhradou u změněného článku, praxe ČNB, sledované prahy.
