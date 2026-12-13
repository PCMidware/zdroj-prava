## Uložení pramenů do systému dokumentů

Platí jen tam, kde máš přístup k souborům (Claude Code, Cowork) a v kořeni pracovní složky jsou složky `00_INBOX/` a `90_SYSTEM/` (systém dokumentů z pluginu system-dokumentu). Jinak tento oddíl přeskoč, chování skillu se nemění.

Nic z toho nevyžaduje přihlašovací údaje ani přihlášení: prameny se čtou jen přes konektor (přihlášení do databáze spravuje jeho server) a ukládají se do místní složky.

**1. Před stažením hledej v systému.** Než pramen stáhneš, podívej se do `50_REJSTRIKY/PRAMENY.md` a `50_REJSTRIKY/KATALOG.md` a hledej spisovou značku nebo číslo předpisu s ustanovením. documentId je v kartách v poli `zdroj_id` (hledání v `30_KARTY/`).
- **Rozhodnutí**, které v systému je, znovu nestahuj: čti `20_TEXT/Dxxxx.md` a cituj jeho ID.
- **Předpis**, který v systému je, jen ověř: zavolej `reserse_paragraf` (u EU `reserse_eu`) a porovnej znění s uloženým. Shoduje-li se, použij uložené ID. Liší-li se nebo je předpis zrušený, ulož nové znění jako nový pramen s `nahrazuje: <ID staršího znění>`.
- **Výpisek z komentáře**, který v systému je, použij. Nový stahuj, jen když potřebuješ jinou pasáž.

**2. Po rešerši ulož každý použitý pramen** jako samostatný soubor `.md` do `00_INBOX/`. Ukládají se jen prameny, které jsi v konverzaci skutečně četl a ve výstupu cituješ:
- **rozhodnutí**: plný text rozhodnutí ze zdroje soudu, u dlouhých všechny části. Text přepiš přesně podle výstupu nástroje, nic nezkracuj ani neparafrázuj. Vynech jen řádky konektoru (`URL:`, seznam částí, „Znaky … z …“, „Pokračování: …“). Anotace, právní věty a publikace databáze nejsou textem rozhodnutí (`zdroj.md` uvádí, jak je zdroj označuje);
- **předpis**: znění paragrafu nebo článku z `reserse_paragraf` nebo `reserse_eu`, se všemi odstavci;
- **komentář**: jen krátký výpisek k řešené otázce (nejvýš několik vět) s bibliografickou citací a odkazem, nikdy celý text (licence);
- rozhodnutí posouzená jen podle právní věty nebo anotace se neukládají; ve výstupu je dál vypiš jako dosud.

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

**4. Cituj přes ID.** Ve výstupu uveď u každého uloženého pramene vedle běžné citace jeho ID: rozhodnutí `(D0123, bod 15)`, předpis `(D0124, § 1729 odst. 1)`, výpisek z komentáře `(D0125)`. ID patří i k položkám v sekcích Právní opora, Přehled relevantní judikatury a Přehled odborných komentářů.
