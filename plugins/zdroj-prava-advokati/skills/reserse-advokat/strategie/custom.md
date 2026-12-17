# Strategie `custom` – vlastní typ dotazu

> Čti po určení typu dotazu (Krok 1 ve `SKILL.md`). Obecná pravidla `SKILL.md` (úroveň rešerše, ověření citací podle znění, Kontrola před odesláním, Formát výstupu) platí dál; tento soubor je výchozí bod, ne úplný výčet.

## Výchozí ustanovení a zdroje

**Ustanovení (ověřená):** Zjisti od uživatele relevantní zákon a paragraf; u veřejných zakázek strategie `vz`, u platebních a finančních služeb a obezřetnostních požadavků `finance`, u újmy na zdraví a náhrady škody `ujma`, u kartelů, zneužití dominance a shovívavosti `souteze`, u sporů o doménová jména `domeny`, u stavebního řízení a územního plánování `stavebni`, u pracovního práva a BOZP `pracovni`, u dotací doplňková strategie `dotace`

**Další opora:** `reserse_hledat` s `document_class`; správní praxe úřadu, který věc dozoruje (`reserse_regulator` se `zdroj`, k paragrafu `reserse_souvisejici` s `druh: "regulatori"`): ÚOHS (soutěž, veřejné zakázky), ČNB a finanční arbitr (finanční trh, spory se spotřebiteli), ČTÚ, MZd, ČÚZK; u hospodářské soutěže (podrobně strategie `souteze`) a veřejné podpory s dopadem na obchod mezi státy EU i Evropská komise (`zdroj: "komise-hs"`, `predpis: "SFEU čl. 101"`, `"SFEU čl. 102"`, `"SFEU čl. 107"`, `"nařízení 1/2003 čl. 7"`, `"nařízení 139/2004 čl. 8"`; podle podniku nebo případu `cislo: "AT.39563"`, karty případů `kategorie: "pripad"` – např. veřejná podpora pro český podnik: query s názvem podniku a `"Czechia"`), u digitálních platforem `zdroj: "dma"` (`predpis: "DMA čl. 6"`); u ochranných známek, patentů, užitných a průmyslových vzorů rozhodnutí ÚPV, předsedy ÚPV o rozkladu a soudů (`zdroj: "upv"`, `predpis` např. `"441/2003 §4"`, `"441/2003 §7"`, `"527/1990 §3"`, `"478/1992 §1"`, `"207/2000 §2"`; zák. č. 441/2003 Sb. platí od 1. 4. 2004, dřív zák. č. 137/1995 Sb.; postup ÚPV v řízeních – praktická pomůcka a společná praxe `zdroj: "upv-metodika"`); české účetnictví (vyhláška 500/2002 Sb.) – úplná znění Českých účetních standardů pro podnikatele (`zdroj: "mf-metodika"`, `oblast: "ucetnictvi"`; interpretace NÚR v databázi nejsou); advokátní úschovy a stavovské předpisy ČAK (`zdroj: "cak"`); trestní odpovědnost právnických osob a postup státních zástupců – metodika a pokyny obecné povahy NSZ (`zdroj: "nsz"`); životní prostředí – metodiky MŽP (`zdroj: "mzp-metodika"`) a Věstník MŽP (`zdroj: "mzp"`); sociální oblast – stanoviska, doporučené postupy, instrukce a metodiky MPSV (`zdroj: "mpsv"` s `oblast` – `"socialni-sluzby"` (zákon o sociálních službách, např. detence, úhrady), `"hmotna-nouze"` (sociální práce, pomoc v hmotné nouzi), `"spod"` (sociálně-právní ochrana dětí, kurátoři), `"socialni-bydleni"`; nezávazné, instrukce MPSV váží jen podřízené orgány; zákony ověř `reserse_paragraf`); soft law Komise ve všech oblastech (`zdroj: "komise-sdeleni"` s `oblast` – `"spotrebitel"`, `"zivotni-prostredi"`, `"energetika"`, `"finance"`, `"digital"`, `"dane-clo"`, `"vz-trh"`; i `predpis` s článkem předpisu EU); mezinárodní dohody EU (Luganská úmluva, haagské úmluvy, dohody o volném obchodu) přes `reserse_eu` zkratkou nebo CELEX s příponou, např. `act: "Luganská úmluva"` nebo `"22007A1221(03)"`

**Poznámka:** Při nejistotě požádej uživatele o upřesnění

**Ověřeno:** — (ustanovení podle dotazu; zdroje 11. 12. 2026, MPSV 16. 12. 2026, oddíly 17. 12. 2026)

## Spouštěče eskalace (Krok 3)

Vedle univerzálních spouštěčů ze `SKILL.md`:

- Dotaz věcně patří pod jiný typ (viz Výchozí ustanovení) a nastala situace uvedená v jeho strategii
- Smluvní spor, ve kterém už protistrana uplatnila nárok (výzva, předžalobní upomínka, žaloba) nebo běží lhůta k úkonu (promlčení, prekluze, odvolání)
- Odpověď by měnila, ukončovala nebo vykládala závaznou smlouvu (dodatek, výpověď, odstoupení, započtení, uznání dluhu)

## Údaje k doplnění (Krok 4)

**Vlastní typ dotazu:**

- Právní otázka jednou větou a oblast práva (pokud ji nelze přiřadit k jinému typu)
- Rozhodný den (uzavření smlouvy, vznik události) – u smluv uzavřených před 1. 1. 2014 rozhoduje, zda se použije občanský zákoník, nebo dřívější úprava (obchodní zákoník, občanský zákoník 1964; přechodná ustanovení § 3028 a násl. o. z.)
- Relevantní smlouva nebo dokument a jeho ustanovení
- Postavení klienta (věřitel, dlužník, objednatel, zhotovitel …) a zda věc už spěje ke sporu
- Zda existuje vlastní šablona, kterou má odpověď použít (pak Krok 2)

## Kategorie odpovědi

### Vlastní typ (`custom`)

**Podkategorie**: interní posouzení právní otázky mimo ostatní typy; odpověď podle vlastní šablony uživatele (neschválené – Krok 2).

**Klíčové prvky**: právní otázka a rozhodný den; použitelná úprava (u starších smluv přechodná ustanovení); ověřené znění klíčových ustanovení; metodika úřadu, existuje-li; rozsah rešerše podle zvolené úrovně; doporučení dalšího postupu.
