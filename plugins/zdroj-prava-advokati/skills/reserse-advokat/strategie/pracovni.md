# Strategie `pracovni` – pracovní právo a BOZP

> Čti po určení typu dotazu (Krok 1 ve `SKILL.md`). Obecná pravidla `SKILL.md` (úroveň rešerše, ověření citací podle znění, Kontrola před odesláním, Formát výstupu) platí dál; tento soubor je výchozí bod, ne úplný výčet.

## Výchozí ustanovení a zdroje

**Rozsah typu:** (pracovní poměr a dohody, pracovní doba a práce přesčas, odměňování a cestovní náhrady, překážky v práci, skončení pracovního poměru, BOZP a povinnosti zaměstnavatele, kontrola inspekce práce, vysílání a agenturní zaměstnávání). Odškodnění pracovního úrazu a nemajetkové újmy patří pod `ujma`, osobní údaje zaměstnanců pod `privacy` a `dsr`.

**Ustanovení (ověřená):** Zák. č. 262/2006 Sb., zákoník práce: **§ 52** (výpovědní důvody zaměstnavatele – jen taxativně), **§ 79** (stanovená týdenní pracovní doba 40 hodin, kratší u vybraných režimů), **§ 93** (práce přesčas jen výjimečně; nařízená nejvýš 8 hodin v jednotlivých týdnech a 150 hodin v kalendářním roce, nad to jen dohodou; celkem v průměru nejvýš 8 hodin týdně ve vyrovnávacím období nejvýš 26 týdnů, kolektivní smlouvou až 52), **§ 114** (za práci přesčas dosažená mzda a příplatek nejméně 25 % průměrného výdělku, nebo náhradní volno do 3 měsíců), **§ 101** (zaměstnavatel zajišťuje BOZP s ohledem na rizika; odst. 3: více zaměstnavatelů na jednom pracovišti se písemně informují o rizicích a spolupracují), **§ 105** (povinnosti zaměstnavatele při pracovním úrazu – objasnit příčiny a okolnosti, kniha úrazů, záznam a hlášení). Na stavbách i zák. č. 309/2006 Sb. (další požadavky BOZP, koordinátor BOZP) – ověř podle otázky.

**Další opora:** **SÚIP** (`reserse_regulator`, `zdroj: "suip"`, 262 dokumentů): otázky a odpovědi k pracovněprávním vztahům, BOZP a zaměstnanosti (documentId `reg:suip/otazky-a-odpovedi/…`, s citacemi zákoníku práce), informační letáky (pracovní doba, přesčas, dovolená, cestovní náhrady, překážky v práci, skončení pracovního poměru, vysílání pracovníků – aktuálnost podle roku v názvu), kazuistiky pracovních úrazů a metodika; `oblast: "pracovni-pravo"` nebo `"bozp"`. **Příručka MPSV pro personální agendu a odměňování** (`reserse_regulator`, `zdroj: "mpsv-ppropo"`, 239 kapitol, documentId `reg:mpsv-ppropo/<část>/…`, např. VI.2.2.1 Výpovědní důvody, XXII.2.1 Cestovní náhrady; filtr `cislo: "VI.2.2.1"`): hlavní nezávazný výklad zákoníku práce s vazbami na paragrafy (`reserse_souvisejici` s `druh: "regulatori"`) a s odkazy na judikaturu NS (řádek „judikatura citovaná v příručce“ – rozhodnutí si ověř v `reserse_dokument` `jud:…`). Stanoviska, informace a novinky MPSV k pracovnímu právu a BOZP (`zdroj: "mpsv"`, `oblast: "pracovni-pravo"` nebo `"bozp"`). **Kolektivní smlouvy vyššího stupně a jejich dodatky** (`reserse_regulator`, `zdroj: "mpsv"`, `kategorie: "ksvs"`, 389 smluv a dodatků od roku 2005; `query` s odvětvím nebo svazem, např. `"mzdové tarify stavebnictví"`; `cislo` = číslo sdělení o uložení nebo o rozšíření závaznosti ve Sbírce, např. `"132/2024"`). Agentury EU (`reserse_metodika`, `zdroj: "ela"` – vysílání, nehlášená práce; `"eu-osha"` – BOZP, část česky). Judikatura NS k zákoníku práce (`reserse_souvisejici` s `druh: "judikatura"`; u krajských soudů `agenda: "civilni"`). Průměrná mzda ČSÚ (`reserse_metodika`, `zdroj: "csu"`). Odborné články ČPVP k paragrafu (`druh: "clanky"`, licence CC BY 4.0).

**Poznámka:** SÚIP je kontrolní orgán; jeho odpovědi a letáky jsou nezávazný výklad (soudy nevážou), ale ukazují, co inspekce při kontrole vyžaduje – v odpovědi je uveď v oddílu Metodika správních orgánů. Letáky SÚIP s rokem v názvu odpovídají znění k tomu roku – u ustanovení měněných novelou ZP ověř dnešní znění. **KSVS:** závazná je pro zaměstnavatele, kteří jsou členy organizace zaměstnavatelů, jež ji uzavřela, i pro ty, kteří z ní za účinnosti smlouvy vystoupili (**§ 25 odst. 2 písm. a) ZP**), a po rozšíření závaznosti sdělením MPSV ve Sbírce i pro další zaměstnavatele v odvětví podle CZ-NACE (§ 7a zák. č. 2/1991 Sb., s výjimkami – ověř je v sdělení, `reserse_dokument` `predpis:<číslo>/<rok> Sb.`). **Mzdové tarify KSVS nesmí být nižší než minimální mzda** (§ 111 ZP; výše na rok sdělením ve Sbírce, `reserse_hledat` `"minimální mzda"` ve vyhlášených zněních) – porovnej je a nižší tarif nahraď minimální mzdou; mzdová část KSVS mívá vlastní účinnost a dodatky ji mění po obdobích (např. od 1. 4.), takže strojová „platnost do …“ ve výpisu se na tarify nevztahuje – rozhodné období rozděl podle dodatků. Vždy najdi **poslední dodatek** (`kategorie: "ksvs"` s `query` podle odvětví nebo svazu; seznam od nejnovějšího dá `kategorie: "ksvs"` s `druh: "dodatek"` bez `query`) a zkontroluj platnost (výpis: „KSVS platí do …“, u skončené „⚠ KSVS již neplatí“, u dodatku podle základní smlouvy „odvozeno“, „⚠ KSVS pravděpodobně již neplatí“, je-li v databázi pozdější KSVS téhož odvětví; platnost je odvozená strojově z textu a označení – ověř ji v textu smlouvy). Texty jsou většinou z OCR skenů: **mzdové tarify, příplatky a částky ověř v PDF** (odkaz u položky) a uveď to jako omezení. Příručka a metodiky MPSV jsou nezávazný výklad – uváděj je v oddílu Metodika správních orgánů s výhradou nezávaznosti. Podnikovou kolektivní smlouvu databáze nemá – vyžádej ji. Zákoník práce se často mění: ověř znění k rozhodnému dni a Legislativní proces.

**Ověřeno:** 11. 12. 2026 (zákoník práce ve znění od 1. 11. 2026; citovaná ustanovení se k 1. 1. 2027 nemění); zdroje MPSV doplněny 16. 12. 2026

## Spouštěče eskalace (Krok 3)

Vedle univerzálních spouštěčů ze `SKILL.md`:

- Výpověď nebo okamžité zrušení pracovního poměru ze strany zaměstnavatele, hromadné propouštění, nebo spor o neplatnost skončení
- Kontrola SÚIP (oblastního inspektorátu práce), uložená pokuta nebo nařízená opatření
- Závažný nebo smrtelný pracovní úraz, nebo úraz zaměstnance jiného zaměstnavatele na pracovišti klienta
- Diskriminace, šikana, ochrana oznamovatele, nebo zaměstnanec v ochranné době
- Odbory a kolektivní vyjednávání, vysílání zaměstnanců ze zahraničí nebo do zahraničí, zaměstnávání cizinců

## Údaje k doplnění (Krok 4)

**Pracovněprávní dotaz:**

- Druh vztahu (pracovní poměr, DPP, DPČ, agenturní zaměstnanec, vyslaný pracovník) a pracovní zařazení
- Rozhodný den (den skutečnosti, výpovědi, úrazu) a délka a režim pracovní doby (rozvržení, konto, vyrovnávací období)
- Vnitřní předpisy a kolektivní smlouva (podniková, KSVS), které se na vztah vztahují
- U BOZP: pracoviště (stavba, více zaměstnavatelů), stav šetření, zda se vede kniha úrazů a byl sepsán záznam

## Kategorie odpovědi

### 16. Pracovní právo a BOZP

**Podkategorie**: odpověď vedoucímu nebo HR k postupu zaměstnavatele; interní posouzení rizika (kontrola SÚIP, spor); podklad k vnitřnímu předpisu nebo pokynu.

**Klíčové prvky**: druh vztahu a rozhodný den; ustanovení zákoníku práce ověřená podle znění (limity, lhůty, příplatky); výklad SÚIP s výhradou nezávaznosti; vliv kolektivní smlouvy (KSVS z databáze s dodatky a platností, tarify ověřené v PDF; podniková smlouva od klienta); rizika (neplatnost úkonu, pokuta inspekce, náhrada škody); navazující kroky a dokumentace.
