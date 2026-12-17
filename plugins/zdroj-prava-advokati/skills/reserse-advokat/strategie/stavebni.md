# Strategie `stavebni` – stavební právo a územní plánování

> Čti po určení typu dotazu (Krok 1 ve `SKILL.md`). Obecná pravidla `SKILL.md` (úroveň rešerše, ověření citací podle znění, Kontrola před odesláním, Formát výstupu) platí dál; tento soubor je výchozí bod, ne úplný výčet.

## Výchozí ustanovení a zdroje

**Rozsah typu:** (povolení záměru a postup před stavebním úřadem, záměry bez povolení, výjimky z požadavků na výstavbu, účastníci řízení a vyjádření vlastníků infrastruktury, kolaudace, odstranění a dodatečné povolení stavby, územní plán a územní rozhodování, odpady ze staveb a EIA; změna ceny díla podle indexu cen stavebních prací). Stavební smlouvy samotné (vady, prodlení, sankce) patří pod `vendor`, pracovní úraz na stavbě pod `ujma`, BOZP a pracovní podmínky pod `pracovni`, zakázky veřejného zadavatele pod `vz`, dotované stavby i doplňková strategie `dotace`.

**Ustanovení (ověřená):** Zák. č. 283/2021 Sb., stavební zákon: **§ 180** (žádost o vyjádření vlastníka veřejné dopravní nebo technické infrastruktury; součástí je dokumentace pro povolení záměru, od 1. 1. 2027 jen „v rozsahu nezbytném pro vydání vyjádření“ – odst. 3), **§ 182** (účastníci řízení o povolení záměru), **§ 185** (vady žádosti – mj. chybí dokumentace pro povolení záměru nebo není zpracována projektantem; od 1. 1. 2027 stavební úřad žádost usnesením odloží jen tehdy, není-li její součástí dokumentace pro povolení záměru, důvod „není zpracována projektantem“ odpadá – ověř `datum`), **§ 193** (posuzování záměru: soulad s územně plánovací dokumentací, cíli a úkoly územního plánování, požadavky zákona a prováděcích předpisů …), **§ 194** (domněnka přípustnosti záměru v zastavitelném území v souladu s ÚPD a požadavky na výstavbu), **§ 213** (změny využití území vyžadující povolení – terénní úpravy aj.), **§ 228** (o výjimce z požadavků na výstavbu rozhoduje stavební úřad v řízení o povolení záměru), **§ 230** (stavbu vyžadující povolení lze užívat jen na základě kolaudačního rozhodnutí; jednoduché stavby kolaudační rozhodnutí zpravidla nevyžadují), **§ 235** (kolaudační rozhodnutí do 15 dnů od závěrečné kontrolní prohlídky), **§ 250** (nařízení odstranění stavby), **§ 256** (dodatečné povolení stavby – podmínky § 193 a dalších písmen odst. 1). Záměry bez povolení a jednoduché stavby vymezují přílohy zákona (`reserse_dokument` s `predpis:283/2021 Sb.` a `hledat: "Příloha č. 1"`).

**Další opora:** Stanoviska a metodiky MMR ke stavebnímu řádu a územnímu plánování (`reserse_regulator`, `zdroj: "mmr-stavebni"`, asi 800 dokumentů – metodická doporučení, sdělení, společná stanoviska, odpovědi; např. oplocení, výtahy, změna vytápění, dokumentace pro povolení záměru, zákonné služebnosti, dotčené orgány), metodiky Ústavu územního rozvoje (`zdroj: "uur"`, 180, pořizování územních plánů; neaktuální s ⚠), metodiky MŽP mimo věstník (`zdroj: "mzp-metodika"`: stavební a demoliční odpady, EIA, ovzduší; oblasti `oblast: "odpady"`, `"eia"`, `"ovzdusi"`); `oblast: "stavebni-rad"` a `"uzemni-planovani"` zúží výpis. **Vazby metodik na paragrafy jsou řídké** (u § 180 jediný dokument) – hledej vždy fulltextem s `zdroj` (`query: "\"povolení záměru\""`, pojmy z dotazu) a `reserse_souvisejici` s `druh: "regulatori"` ber jen jako doplněk. **Hledej pojmy nového zákona** („povolení záměru“, „rámcové povolení“, „jednoduchá stavba“, „kolaudační rozhodnutí“): starý pojem `"stavební povolení"` vrací nahoře hlavně archiv a dokumenty k zák. č. 183/2006 Sb. – aktuální dokumenty jsou ve výpisu nahoře, ⚠ (archiv MMR, k zák. č. 183/2006 Sb., neaktuální ÚÚR) až za nimi – na nová řízení je necituj. Judikatura NSS a krajských soudů ve správním soudnictví (`reserse_hledat`, `judikatura: true`, `soud: "NSS"` nebo `"KS"` s `agenda: "spravni"`; k zák. č. 283/2021 Sb. je jí zatím málo – použij i judikaturu k zák. č. 183/2006 Sb. u institutů, které se nezměnily, s výslovnou výhradou). Valorizace ceny díla: indexy cen stavebních prací ČSÚ (`reserse_metodika`, `zdroj: "csu-ceny"`, `met:csu-ceny/indexy-cen-stavebnich-praci`, jen posledních 60 měsíců; odhad indexu ČSÚ reviduje) a míra inflace (`met:csu-ceny/inflace`); smluvní ujednání o změně ceny podle OZ (`reserse_paragraf` § 2620 a násl.). Advokátní úschova kupní ceny při převodu nemovitosti: stavovské předpisy a informace ČAK (`zdroj: "cak"`, `query: "úschova"`).

**Poznámka:** **Nejdřív urči, který stavební zákon se použije:** zák. č. 183/2006 Sb. jen na řízení zahájená do 30. 6. 2024 (přechodná ustanovení), jinak zák. č. 283/2021 Sb. Metodiky MMR k zák. č. 183/2006 Sb. nesou „⚠ k zákonu č. 183/2006 Sb. – použije se jen na řízení zahájená do 30. 6. 2024“ – na nová řízení je necituj. **Od 1. 1. 2027 velká novela zák. č. 215/2026 Sb.** (mění mj. § 34, § 180, § 185, § 193, § 250, § 256; část bodů později, některé až 1. 1. 2028): u řízení zahájených před a po 1. 1. 2027 ověř znění s `datum` a přechodná ustanovení čl. II zák. č. 215/2026 Sb.; výklad MMR k účinnosti a přechodným ustanovením je v metodickém sdělení z 1. 12. 2026 (`reserse_regulator`, `zdroj: "mmr-stavebni"`, `query: "přechodná ustanovení novely"`; dokument má přes 100 tis. znaků – čti s `hledat`). Metodiky MMR jsou nezávazné; stavební úřad je jimi neváže a rozhoduje podle zákona. Rozhodnutí krajských úřadů v odvolacím řízení se systematicky nezveřejňují a v databázi nejsou; územní plány obcí také ne (odkaž na Národní geoportál územního plánování). Technické normy ČSN v databázi nejsou (licence).

**Ověřeno:** 11. 12. 2026 (zák. č. 283/2021 Sb. ve znění od 1. 12. 2026; § 34, § 193, § 250, § 256 se k 1. 1. 2027 mění)

## Rozhodný den (`datum`)

Rozhodný den je zpravidla den zahájení řízení (podání žádosti) – které znění se na zahájené řízení použije, určují přechodná ustanovení novel (u zák. č. 215/2026 Sb. čl. II), ověř je. Při kolaudaci se stavba posuzuje podle požadavků na výstavbu a norem platných v době podání žádosti o povolení záměru (§ 233). U přestupků den spáchání (pozdější zákon jen je-li příznivější, oddíl Rozhodný den ve `SKILL.md`).

## Spouštěče eskalace (Krok 3)

Vedle univerzálních spouštěčů ze `SKILL.md`:

- Probíhá nebo hrozí řízení o odstranění stavby, dodatečné povolení, přestupkové řízení nebo kontrolní prohlídka s nařízením opatření
- Klient je účastníkem řízení proti záměru třetí osoby (odvolání, přezkum, správní žaloba), nebo jde o lhůtu k opravnému prostředku
- Řízení zahájené před 1. 7. 2024 nebo před 1. 1. 2027 a přechodná ustanovení nejsou jednoznačná
- Záměr vyžaduje výjimku z požadavků na výstavbu, posouzení EIA nebo jednotné environmentální stanovisko, nebo zasahuje do zvláště chráněného území či Natury 2000
- Stavba je financována z dotace (podmínky poskytovatele, finanční oprava) – i doplňková strategie `dotace`

## Údaje k doplnění (Krok 4)

**Stavební záměr:**

- Druh záměru a stavby (jednoduchá, drobná, ostatní; změna stavby, terénní úprava, změna užívání), místo a zda leží v zastavitelném území
- Stav řízení: zda a kdy byla podána žádost, číslo jednací, stavební úřad, vydaná rozhodnutí a závazná stanoviska
- Postavení klienta (stavebník, zhotovitel, soused – účastník řízení, vlastník infrastruktury)
- U valorizace ceny díla: smluvní ujednání o změně ceny (index, období, výchozí měsíc)

## Kategorie odpovědi

### 15. Stavební právo a územní plánování

**Podkategorie**: interní posouzení, zda záměr vyžaduje povolení a jaký postup zvolit; odpověď projektu nebo útvaru k řízení; vyjádření k záměru třetí osoby (účast v řízení); výpočet změny ceny díla podle indexu.

**Klíčové prvky**: použitelný stavební zákon a znění k rozhodnému dni (přechodná ustanovení); zda záměr vyžaduje povolení a kolaudaci; podmínky povolení (§ 193, § 194) a co doložit; postup a lhůty; metodika MMR či ÚÚR s výhradou nezávaznosti a stavem (⚠ k zák. č. 183/2006 Sb.); rizika (odstranění, přestupek, dotace); navazující kroky.
