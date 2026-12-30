# Zdroj práva – plugin a skilly pro AI asistenty

Plugin **zdroj-prava** je návod, jak váš AI asistent v databázi Zdroj práva vyhledává a cituje prameny. Přes
konektor **Zdroj práva** asistent najde platné znění předpisů ČR a EU, judikaturu Ústavního, Nejvyššího
a Nejvyššího správního soudu, nižších soudů i Soudního dvora EU, důvodové zprávy, metodiku a rozhodnutí úřadů (GFŘ, ÚOOÚ, ERÚ,
ÚOHS, ČNB, finanční arbitr a další) a vyhlášky obcí a krajů, ověří citace podle znění pramene a označí je „Ověřeno v databázi Zdroj práva“. Ověření se týká znění pramene,
ne správnosti výkladu. Výstupem je přehled pramenů, ne právní rada k vaší konkrétní situaci.

> **Upozornění:** Zdroj práva je informační zdroj a softwarový nástroj, ne právní služba ani daňové poradenství.
> Neposuzujeme vaši konkrétní situaci. Odpovědi sestavuje váš AI asistent u svého poskytovatele a mohou obsahovat
> chyby. Před rozhodnutím nebo odesláním dokumentu se obraťte na advokáta, u daní na daňového poradce.

Plugin vydává **Midware a.s.** Plugin sám žádná data neobsahuje – bez přístupu ke konektoru Zdroj práva
nic neověří.

**Kde funguje:** **Claude** (claude.ai, aplikace Claude, Cowork, Claude Code) – postup níže.
**ChatGPT** – stejný plugin jde nahrát i do ChatGPT, viz [ChatGPT](#chatgpt). **Gemini** umí stejný formát
skillů, viz [Gemini](#gemini).

## Co potřebujete

- **AI asistenta s podporou konektorů:** **Claude** – chat na webu a v aplikaci Claude funguje na všech plánech,
  Cowork na placených plánech, Claude Code s přihlášením účtem Claude. ChatGPT a Gemini viz níže.
- **Účet Zdroje práva:** zkušební licenci zdarma nebo předplatné založíte na <https://zdrojprava.cz>. Heslo
  zadáváte jen na přihlašovací stránce konektoru, nikdy do konverzace s AI asistentem.

## První nastavení (claude.ai, aplikace Claude, Cowork)

### 1. Přidejte plugin

1. Otevřete **Customize → Plugins**, klikněte na **Add → Add marketplace → Add from a repository**.
2. Zadejte `PCMidware/zdroj-prava` (adresa tohoto repozitáře) a potvrďte.
3. V seznamu pluginů nainstalujte **zdroj-prava**. Doporučujeme u marketplace zapnout **Sync automatically**,
   opravy a nové verze pak dostanete samy.

Plugin se uloží do vašeho účtu a objeví se i v Cowork a v Claude Code (po přihlášení účtem Claude, při dalším
spuštění).

### 2. Připojte konektor

Plugin s sebou přináší konektor **zdroj-prava** (od verze 5.6.5). Na stránce pluginu v oddílu **Connectors**
klikněte u něj na **Connect**. Otevře se přihlašovací stránka *Zdroj práva*: zadejte e-mail a heslo a potvrďte
**Přihlásit a povolit přístup**.

Pokud je váš účet Claude součástí organizace (plán Team nebo Enterprise), je u konektoru štítek
„Not available to org members“ – konektory v organizaci přidává vlastník organizace; obraťte se na něj.

Konektor jde přidat i ručně (např. když už plugin máte ze starší verze). Ručně přidaný konektor a konektor z pluginu
5.6.5 a novějšího nemějte zapnuté zároveň – nástroje by byly v konverzaci dvakrát. Po instalaci novějšího pluginu ručně
přidaný konektor odeberte (Nastavení → Konektory), nebo u pluginu konektor nepřipojujte.

Ruční přidání:

1. V Claude otevřete **Nastavení → Konektory** (*Settings → Connectors*) a zvolte **Přidat vlastní konektor**
   (*Add custom connector*).
2. Název: `Zdroj práva`, adresa:

   ```
   https://mcp.zdrojprava.cz/mcp
   ```

3. Klikněte na **Připojit** (*Connect*). Otevře se přihlašovací stránka *Zdroj práva*: zadejte e-mail a heslo
   a potvrďte **Přihlásit a povolit přístup**.

### 3. Zapněte konektor v konverzaci

V chatu i v Cowork tlačítkem **+** → **Konektory** zapněte *Zdroj práva*.

## Claude Code

Plugin i konektor přidané v claude.ai se v Claude Code načtou z účtu. Samostatně v terminálu:

```
/plugin marketplace add PCMidware/zdroj-prava
/plugin install zdroj-prava@zdroj-prava
```

Plugin přinese i konektor: příkazem `/mcp` vyberte `plugin:zdroj-prava:zdroj-prava` a přihlaste se (otevře se
prohlížeč).

## ChatGPT

Stejný plugin (skill `zdroj-prava`, pro advokáty `zdroj-prava-advokati`) jde nahrát i do ChatGPT; konektor se v ChatGPT
připojuje zvlášť. Vyzkoušeno 29. 12. 2026 na webu chatgpt.com v plánu Plus.

1. **Konektor:** **Plugins** → **Add** → **Add custom MCP server** (ve workspace přidává správce), název
   `Zdroj práva`, adresa `https://mcp.zdrojprava.cz/mcp`, přihlášení OAuth. Pak se přihlaste e-mailem a heslem
   Zdroje práva.
2. **Plugin:** stáhněte `zdroj-prava-plugin-<verze>.zip` (pro advokáty `zdroj-prava-advokati-plugin-<verze>.zip`)
   z [posledního vydání](https://github.com/PCMidware/zdroj-prava/releases/latest) a nahrajte ho přes
   **Plugins** → **Add** → **Upload plugin archive**. Na stránce pluginu klikněte na **Connect**.
3. **Používání:** na začátek každé nové konverzace napište `@Zdroj práva` a z nabídky vyberte **plugin**. Nabídka ukáže
   dvě položky se stejným názvem: vyberte tu s popisem „Návod, jak váš AI asistent…“ (advokáti **Zdroj práva pro
   advokáty**). Položka bez tohoto popisu je jen konektor – databázi připojí, ale celý postup rešerše nepoužije.
   Bez výběru ChatGPT někdy hledá jen na webu, v režimu Instant téměř vždy.
4. **Po aktualizaci služby** (nové nástroje) otevřete v nastavení ChatGPT u konektoru Zdroj práva **Refresh tools**
   – ChatGPT si seznam nástrojů ukládá.

**Bez pluginu – projekt nebo vlastní GPT:** do instrukcí projektu (nebo vlastního GPT) vložte celý text souboru
[`instrukce/zdroj-prava.txt`](instrukce/zdroj-prava.txt)
(pro advokáty [`instrukce/zdroj-prava-advokati.txt`](instrukce/zdroj-prava-advokati.txt)) a připojte konektor
Zdroj práva. Stejné instrukce lze vložit i do jiných AI aplikací, které podporují vlastní instrukce a vzdálené
MCP servery.

Základní pravidla rešerše (úroveň rešerše, rozhodný den, oddíly výstupu, ověření citací, označení návrhu
dokumentu) posílá konektor Zdroj práva sám, takže platí i bez pluginu – plugin nebo instrukce je jen zpřesní.

## Gemini

Skilly jsou ve stejném formátu (Agent Skills, složka se souborem `SKILL.md`). Postup vychází z dokumentace Googlu
a zatím jsme ho nevyzkoušeli. Skill je v souboru `zdroj-prava-skill-<verze>.zip` (pro advokáty
`zdroj-prava-advokati-skill-<verze>.zip`) v [posledním vydání](https://github.com/PCMidware/zdroj-prava/releases/latest). Zkušenosti nám prosím napište na podpora@zdrojprava.cz.

- **Aplikace Gemini** (gemini.google.com, jen osobní účet Google): skill se nahrává na stránce **Skills** →
  **Create** → **Upload**. Bez konektoru ale nefunguje a vlastní konektory (*custom apps*) Google zatím nabízí hlavně
  v USA – v Česku je běžný účet nejspíš nemá.
- **Gemini CLI / Antigravity CLI** (pro pokročilé): do `~/.gemini/settings.json` přidejte
  `{"mcpServers": {"zdrojprava": {"httpUrl": "https://mcp.zdrojprava.cz/mcp"}}}`, přihlaste se příkazem
  `/mcp auth zdrojprava` a složku skillu zkopírujte do složky skillů (`~/.gemini/skills/` nebo `.agents/skills/`).
- **Gemini Team a Gemini Enterprise:** konektor přidává správce organizace; napište nám.

Dotaz i texty z databáze zpracovává ChatGPT či Gemini podle podmínek svého poskytovatele.

## Používání

Stačí popsat dotaz, skill se spustí sám. Můžete ho vyvolat i výslovně: v nabídce „/“ je jako `zdroj-prava`,
v Claude Code `/zdroj-prava:zdroj-prava`, případně s typem dotazu a úrovní (`/zdroj-prava:zdroj-prava nda 2`; typy
`spotrebitel`, `najem`, `pracovni`, `ujma`, `finance`, `insurance`, `subpoena`, `tax`, `dsr`, `stavebni`, `mistni`, `vendor`, `vz` …).

**Změna od verze 5.7.0:** místo `/reserse` se nově zadává `/zdroj-prava` (pro advokáty místo `/reserse-advokat` `/zdroj-prava-advokati`); starou verzi pluginu nebo skillu novou nahraďte, nenechávejte je vedle sebe.

Příklady:

- *„Jaká pravidla platí pro žádost zaměstnance o kopii osobních údajů (lhůta, rozsah, omezení)?“*
- *„Jak je upraven odpočet DPH u plnění od nespolehlivého plátce a co k tomu říká judikatura?“*
- *„Prodejce v e-shopu mi nechce vrátit peníze po odstoupení od smlouvy. Jaké mám lhůty?“*
- *„Jaký je v Brně noční klid a kdy jsou z něj výjimky?“*

Skill se zeptá na **úroveň rešerše**: 1 – předpis, 2 – předpis a výklad (metodika úřadů, důvodové zprávy),
3 – důkladná (navíc judikatura, kterou databáze obsahuje). Výstup uvádí, z jakého znění předpisu cituje, co prošel
a co se nepodařilo ověřit.

Výstupem je stručná odpověď na otázku, přehled nalezených pramenů s ověřenými citacemi, obecné poznámky k výkladu, rozsah prohledávání
a co v databázi chybí. K posouzení konkrétní situace se obraťte na advokáta, u daní na daňového poradce.

## Plugin pro advokáty

V tomto marketplace je druhý plugin, **zdroj-prava-advokati**, určený jen advokátům a jejich spolupracovníkům.
Je to pomůcka, se kterou advokát vedle stejné rešerše připraví návrh odpovědi, podání, memoranda nebo smluvního
ustanovení: plugin se zeptá na potřebné údaje o věci a upozorní na situace vyžadující individuální posouzení. Návrh
posuzuje, upravuje a za výsledek odpovídá advokát. Šablony zatím neobsahuje; použije výchozí strukturu podle druhu
dokumentu nebo šablonu kanceláře, kterou přiložíte do konverzace.

Instalace jako výše, jen v seznamu pluginů zvolte **zdroj-prava-advokati**; v Claude Code
`/plugin install zdroj-prava-advokati@zdroj-prava`. Vyvolání: v nabídce „/“ `zdroj-prava-advokati`, v Claude Code
`/zdroj-prava-advokati:zdroj-prava-advokati`. Oba pluginy současně nezapínejte, skilly by se pletly.

## Ochrana údajů

- Heslo zadáváte jen na přihlašovací stránce konektoru; AI asistent ho nevidí. Konektor ukládá jen otisk hesla.
- Konektor u každého volání zaznamenává čas, účet (e-mail), nástroj, výsledek, dobu a délku odpovědi –
  **ne obsah dotazů**. Záznamy se mažou po 13 měsících.
- Dotaz zpracovává také vaše AI aplikace podle svých podmínek – obsah konverzace zpracovává Claude podle podmínek
  vašeho účtu u Anthropicu, ChatGPT u OpenAI, Gemini u Googlu.
- Podrobně v [Zásadách zpracování osobních údajů](https://zdrojprava.cz/zasady.html); pravidla užívání služby jsou
  v [Podmínkách užití](https://zdrojprava.cz/podminky-uziti.html), ceny v [Ceníku](https://zdrojprava.cz/cenik.html).

## Potíže

| Potíž | Řešení |
|---|---|
| Claude hlásí, že nástroje Zdroje práva nevidí | Zapněte konektor v konverzaci (**+** → **Konektory**); v Claude Code zkontrolujte `/mcp`. |
| „Nesprávný e-mail nebo heslo“ | Zkontrolujte údaje; zapomenuté heslo si sami obnovíte odkazem „Zapomenuté heslo?“ na přihlašovací stránce. |
| „Příliš mnoho neúspěšných pokusů“ | Po 5 neúspěšných pokusech je přihlášení na 15 minut zablokované. |
| Konektor přestal fungovat | Připojte ho znovu (**Nastavení → Konektory → Zdroj práva → Připojit**). Pokud nepomůže, kontaktujte Midware a.s. – přístup mohl být ukončen. |

## Licence

Plugin smíte nainstalovat a používat pro sebe nebo pro svou organizaci. Upravovat ho a dál šířit bez souhlasu
Midware a.s. nelze. Podrobně v souboru [LICENSE](LICENSE).
