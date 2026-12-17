# Strategie `vendor` – právní dotazy dodavatelů

> Čti po určení typu dotazu (Krok 1 ve `SKILL.md`). Obecná pravidla `SKILL.md` (úroveň rešerše, ověření citací podle znění, Kontrola před odesláním, Formát výstupu) platí dál; tento soubor je výchozí bod, ne úplný výčet.

## Výchozí ustanovení a zdroje

**Ustanovení (ověřená):** OZ podle typu smlouvy: **§ 2079** (kupní smlouva), **§ 2586** (smlouva o dílo); obecně: **§ 2913** (náhrada škody za porušení smlouvy; zprostí jen mimořádná nepředvídatelná a nepřekonatelná překážka), **§ 2898** (k předem sjednanému vyloučení nebo omezení náhrady újmy způsobené úmyslně nebo z hrubé nedbalosti se nepřihlíží), **§ 2048** a **§ 2050** (smluvní pokuta), **§ 2002** (odstoupení pro podstatné porušení smlouvy), **§ 564** (změna smlouvy v jiné formě, pokud to ujednání stran nevylučuje), **§ 1751** (obchodní podmínky; odchylná ujednání ve smlouvě mají přednost), **§ 1970** (úrok z prodlení), **§ 1914** (bezvadné plnění), **§ 2099** (vady věci u kupní smlouvy), **§ 2615** (vady díla), **§ 619** a **§ 629** (promlčení: tři roky ode dne, kdy právo mohlo být uplatněno poprvé); **jednostranná změna obchodních podmínek** (zvýšení ceny podle VOP): **§ 1752** (odst. 1: změna VOP u smluv s opakovaným plněním jen, je-li to ujednáno, s předem určeným způsobem oznámení, právem změny odmítnout a smlouvu vypovědět ve výpovědní době dostatečné k obstarání plnění jinde; výpověď bez sankce), **§ 1753** (překvapivá ujednání), **§ 1740 odst. 1** (mlčení samo není přijetím), **§ 1744** (přijetí jednáním, např. zaplacením vyšší faktury bez výhrady), **§ 1998–1999** (výpověď závazku na dobu neurčitou: ke konci kalendářního čtvrtletí s nejméně tříměsíční výpovědní dobou), **§ 1765–1766** (podstatná změna okolností), **§ 3028 odst. 3** (smlouvy uzavřené před 1. 1. 2014)

**Další opora:** **Úrok z prodlení** (§ 1970 OZ a § 2 NV č. 351/2013 Sb.: repo sazba ČNB pro první den kalendářního pololetí, v němž došlo k prodlení, + 8 p. b., pevně po celou dobu prodlení): výši pro pololetí vrátí `reserse_metodika` s `predpis: "351/2013 §2"` (tabulka posledních pololetí), celou tabulku od roku 1994 i s dřívějšími režimy NV č. 142/1994 Sb. `reserse_dokument` s `met:cnb/urok-z-prodleni`; u prodlení před 1. 1. 2014 rozhoduje dřívější úprava (tabulka ji uvádí); pololetí označené „⚠ předběžně“ (repo sazba k rozhodnému dni ještě není známa) neuváděj jako jistou výši, jen jako odhad s výhradou. **Valorizace** (inflační doložka, změna ceny díla): míra inflace a indexy cen stavebních prací ČSÚ (`reserse_metodika`, `zdroj: "csu-ceny"`, `met:csu-ceny/inflace`, `met:csu-ceny/indexy-cen-stavebnich-praci`) – použij ukazatel, na který smlouva odkazuje; komentáře ve zdroji nejsou; odborné články jen z ČPVP (`reserse_souvisejici` s `druh: "clanky"`); judikatura NS; správní praxe podle oboru (`reserse_regulator`): ÚOHS u veřejných zakázek, hospodářské soutěže a významné tržní síly vůči dodavatelům potravin (zák. č. 134/2016, 143/2001, 395/2009 Sb.), ČNB a finanční arbitr u finančních služeb, ČTÚ u elektronických komunikací a pošty, portál o veřejných zakázkách (`zdroj: "mmr"`); ke změně VOP NS **23 Cdo 1098/2012** (63/2013 Sb. rozh. obč.), **23 Cdo 1580/2018** (129/2019 Sb. rozh. obč.), 23 Cdo 2610/2020 (`reserse_dokument` `jud:<spisová značka>`)

**Poznámka:** Vždy nejprve prostuduj existující smlouvu. Odpověď dodavateli může smlouvu sama změnit, pokud smlouva jinou formu změny nevylučuje (§ 564); u žádosti o dodatek uveď, že změna vyžaduje podepsaný dodatek. **Je-li klient veřejným nebo sektorovým zadavatelem** (§ 4 zák. č. 134/2016 Sb.) a jde o pořízení dodávek, služeb nebo stavebních prací, použij i strategii `vz`: smlouvu je nejdřív třeba zadat podle ZZVZ a její změny omezuje ZZVZ. U zvýšení ceny podle VOP nejdřív zjisti znění článku o změně podmínek (splňuje § 1752 odst. 1?) a zda klient zvýšenou cenu už neplatila bez výhrady (§ 1744). Dotaz klienta jako **odběratele** vůči vlastnímu dodavateli (i energie) patří také sem

**Ověřeno:** 30. 10. 2026; § 619, 629, 1751, 1914, 1970, 2099, 2615 4. 11. 2026; § 1740, 1744, 1752, 1753, 1765, 1766, 1998, 1999, 3028 a 23 Cdo 1098/2012, 23 Cdo 1580/2018 8. 12. 2026; citovaná ustanovení podle znění 17. 12. 2026 (ověření při auditu skillu)

## Spouštěče eskalace (Krok 3)

Vedle univerzálních spouštěčů ze `SKILL.md`:

- Dotaz se týká sporu nebo potenciálního porušení
- Dodavatel hrozí soudním sporem nebo ukončením smlouvy
- Dotaz se týká regulatorního souladu (nejen smluvních podmínek)
- Odpověď by mohla vytvořit závazný závazek nebo vzdání se práva
- Odpověď by mohla ovlivnit probíhající vyjednávání

## Údaje k doplnění (Krok 4)

**Dotaz dodavatele:**

- Název dodavatele
- Referenční smlouva (pokud existuje)
- Konkrétní dotaz, který je řešen
- Relevantní smluvní ustanovení

## Kategorie odpovědi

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
