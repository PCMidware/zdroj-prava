# Zdroj práva – plugin a skilly pro AI asistenty

Plugin **zdroj-prava** je návod, jak váš AI asistent v databázi Zdroj práva vyhledává a cituje prameny. Přes
konektor **Zdroj práva** asistent najde platné znění předpisů ČR a EU, judikaturu Ústavního, Nejvyššího
a Nejvyššího správního soudu i Soudního dvora EU, důvodové zprávy, metodiku a rozhodnutí úřadů (GFŘ, ÚOOÚ, ERÚ,
ÚOHS, ČNB, finanční arbitr a další) a vyhlášky obcí a krajů, ověří citace podle znění pramene a uvede odkaz na zdroj. Ověření se týká znění pramene,
ne správnosti výkladu. Nepřipravuje odpovědi ani dokumenty pro vaši konkrétní situaci.

> **Upozornění:** Zdroj práva je informační zdroj a softwarový nástroj, ne právní služba ani daňové poradenství.
> Neposuzujeme vaši konkrétní situaci. Odpovědi sestavuje váš AI asistent u svého poskytovatele a mohou obsahovat
> chyby. Před rozhodnutím nebo odesláním dokumentu se obraťte na advokáta, u daní na daňového poradce.

Plugin vydává **Midware a.s.** Plugin sám žádná data neobsahuje – bez přístupu ke konektoru Zdroj práva
nic neověří.

**Kde funguje:** vyzkoušeno v **Claude** (claude.ai, aplikace Claude, Cowork, Claude Code) – postup níže.
**ChatGPT a Gemini** umějí stejný formát skillů; skilly z tohoto repozitáře jsou pro ně připravené, připojení
zatím **testujeme** – viz [ChatGPT a Gemini (v testování)](#chatgpt-a-gemini-v-testování).

## Co potřebujete

- **AI asistenta s podporou konektorů:** **Claude** – chat na webu a v aplikaci Claude funguje na všech plánech,
  Cowork na placených plánech, Claude Code s přihlášením účtem Claude. V testování ChatGPT a Gemini (níže).
- **Přístup ke konektoru Zdroj práva:** e-mail a heslo, které vám přidělí Midware a.s. Heslo zadáváte jen
  na přihlašovací stránce konektoru, nikdy do konverzace s AI asistentem.

## První nastavení (claude.ai, aplikace Claude, Cowork)

### 1. Přidejte konektor

1. V Claude otevřete **Nastavení → Konektory** (*Settings → Connectors*) a zvolte **Přidat vlastní konektor**
   (*Add custom connector*).
2. Název: `Zdroj práva`, adresa:

   ```
   https://mcp.zdrojprava.cz/mcp
   ```

3. Klikněte na **Připojit** (*Connect*). Otevře se přihlašovací stránka *Zdroj práva*: zadejte e-mail a heslo
   a potvrďte **Přihlásit a povolit přístup**.

Pokud je váš účet Claude součástí organizace (plán Team nebo Enterprise), přidávání vlastních konektorů může
omezovat vlastník organizace – obraťte se na něj.

### 2. Přidejte plugin

1. Otevřete **Customize → Plugins**, klikněte na **Add → Add marketplace → Add from a repository**.
2. Zadejte `PCMidware/zdroj-prava` (adresa tohoto repozitáře) a potvrďte.
3. V seznamu pluginů nainstalujte **zdroj-prava**. Doporučujeme u marketplace zapnout **Sync automatically**,
   opravy a nové verze pak dostanete samy.

Plugin se uloží do vašeho účtu a objeví se i v Cowork a v Claude Code (po přihlášení účtem Claude, při dalším
spuštění).

### 3. Zapněte konektor v konverzaci

V chatu i v Cowork tlačítkem **+** → **Konektory** zapněte *Zdroj práva*.

## Claude Code

Plugin i konektor přidané v claude.ai se v Claude Code načtou z účtu. Samostatně v terminálu:

```bash
claude mcp add --transport http zdroj-prava https://mcp.zdrojprava.cz/mcp
```

V Claude Code pak příkazem `/mcp` vyberte `zdroj-prava` a přihlaste se (otevře se prohlížeč). Plugin:

```
/plugin marketplace add PCMidware/zdroj-prava
/plugin install zdroj-prava@zdroj-prava
```

## ChatGPT a Gemini (v testování)

Skilly jsou ve stejném formátu (Agent Skills, složka se souborem `SKILL.md`), který podle dostupných informací
čte i ChatGPT a Gemini. Postup níže zatím **ověřujeme** – názvy nabídek se mohou lišit. Zkušenosti nám prosím
napište na podpora@zdrojprava.cz.

**Kde jsou skilly:** stáhněte repozitář jako zip
(<https://github.com/PCMidware/zdroj-prava/archive/refs/heads/main.zip>) a rozbalte ho. Skill je složka
`plugins/zdroj-prava/skills/reserse`, pro advokáty `plugins/zdroj-prava-advokati/skills/reserse-advokat`.
Nahrává se vždy celá složka skillu (se souborem `SKILL.md` uvnitř), případně zip s touto složkou.

**ChatGPT** (web chatgpt.com; podle dostupných informací plány Business, Enterprise a Edu):

1. Konektor: **Plugins** → **+** → **Add custom MCP server** (ve workspace přidává správce), název `Zdroj práva`,
   adresa `https://mcp.zdrojprava.cz/mcp`, přihlášení OAuth. Pak se přihlaste e-mailem a heslem Zdroje práva.
2. Skill: nahrajte složku `reserse` (nebo `reserse-advokat`) mezi skilly.

**Gemini:**

- **Aplikace Gemini** (gemini.google.com, jen osobní účet Google): skill se nahrává na stránce **Skills** →
  **Create** → **Upload**. Bez konektoru ale nefunguje a vlastní konektory (*custom apps*) Google zatím nabízí hlavně
  v USA – v Česku je běžný účet nejspíš nemá.
- **Gemini CLI / Antigravity CLI** (pro pokročilé): do `~/.gemini/settings.json` přidejte
  `{"mcpServers": {"zdrojprava": {"httpUrl": "https://mcp.zdrojprava.cz/mcp"}}}`, přihlaste se příkazem
  `/mcp auth zdrojprava` a složku skillu zkopírujte do složky skillů (`~/.gemini/skills/` nebo `.agents/skills/`).
- **Gemini Team a Gemini Enterprise:** konektor přidává správce organizace; napište nám.

Dotaz i texty z databáze zpracovává ChatGPT či Gemini podle podmínek svého poskytovatele.

## Používání

Stačí popsat dotaz, skill se spustí sám. Můžete ho vyvolat i výslovně: v nabídce „/“ je jako `reserse`,
v Claude Code `/zdroj-prava:reserse`, případně s typem dotazu a úrovní (`/zdroj-prava:reserse nda 2`; typy
`dsr`, `nda`, `tax`, `subpoena`, `mistni`, `vz`, `finance`, `ujma`, `stavebni`, `pracovni` …).

Příklady:

- *„Jaká pravidla platí pro žádost zaměstnance o kopii osobních údajů (lhůta, rozsah, omezení)?“*
- *„Jak je upraven odpočet DPH u plnění od nespolehlivého plátce a co k tomu říká judikatura?“*
- *„Jaký je v Brně noční klid a kdy jsou z něj výjimky?“*

Skill se zeptá na **úroveň rešerše**: 1 – předpis, 2 – předpis a výklad (metodika úřadů, důvodové zprávy),
3 – důkladná (navíc judikatura, kterou databáze obsahuje). Výstup uvádí, z jakého znění předpisu cituje, co prošel
a co se nepodařilo ověřit.

Výstupem je přehled nalezených pramenů s citacemi a odkazy, obecné poznámky k výkladu, rozsah prohledávání
a co v databázi chybí. Skill nepřipravuje dopisy, podání ani výpočty daně.

## Plugin pro advokáty

V tomto marketplace je druhý plugin, **zdroj-prava-advokati**, určený jen advokátům a jejich spolupracovníkům.
Je to pomůcka, se kterou advokát vedle stejné rešerše připraví návrh odpovědi, podání, memoranda nebo smluvního
ustanovení: plugin se zeptá na potřebné údaje o věci a upozorní na situace vyžadující individuální posouzení. Návrh
posuzuje, upravuje a za výsledek odpovídá advokát. Šablony zatím neobsahuje; použije výchozí strukturu podle druhu
dokumentu nebo šablonu kanceláře, kterou přiložíte do konverzace.

Instalace jako výše, jen v seznamu pluginů zvolte **zdroj-prava-advokati**; v Claude Code
`/plugin install zdroj-prava-advokati@zdroj-prava`. Vyvolání: v nabídce „/“ `reserse-advokat`, v Claude Code
`/zdroj-prava-advokati:reserse-advokat`. Oba pluginy současně nezapínejte, skilly by se pletly.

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
| „Nesprávný e-mail nebo heslo“ | Zkontrolujte údaje; zapomenuté heslo vám nastaví Midware a.s. |
| „Příliš mnoho neúspěšných pokusů“ | Po 5 neúspěšných pokusech je přihlášení na 15 minut zablokované. |
| Konektor přestal fungovat | Připojte ho znovu (**Nastavení → Konektory → Zdroj práva → Připojit**). Pokud nepomůže, kontaktujte Midware a.s. – přístup mohl být ukončen. |

## Licence

Plugin smíte nainstalovat a používat pro sebe nebo pro svou organizaci. Upravovat ho a dál šířit bez souhlasu
Midware a.s. nelze. Podrobně v souboru [LICENSE](LICENSE).
