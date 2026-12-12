# Zdroj práva – plugin pro Clauda

Plugin **zdroj-prava** naučí Clauda dělat českou právní a daňovou rešerši s ověřenými citacemi. Přes konektor
**Zdroj práva** dohledá v právní databázi platné znění předpisů ČR a EU, judikaturu Ústavního, Nejvyššího
a Nejvyššího správního soudu i Soudního dvora EU, důvodové zprávy, metodiku a rozhodnutí úřadů (GFŘ, ÚOOÚ, ERÚ,
ÚOHS, ČNB, finanční arbitr a další) a vyhlášky obcí a krajů. Ke každému dotazu zkontroluje, zda se nemá
předat právníkovi (eskalace), a připraví návrh odpovědi k revizi.

> **Upozornění:** výstupy nejsou právním ani daňovým poradenstvím. Před použitím je musí posoudit advokát,
> u daňových otázek daňový poradce.

Plugin vydává **Midware a.s.** Plugin sám žádná data neobsahuje – bez přístupu ke konektoru Zdroj práva
nic neověří.

## Co potřebujete

- **Účet Claude.** Chat na webu a v aplikaci Claude funguje na všech plánech, Cowork na placených plánech,
  Claude Code s přihlášením účtem Claude.
- **Přístup ke konektoru Zdroj práva:** e-mail a heslo, které vám přidělí Midware a.s. Heslo zadáváte jen
  na přihlašovací stránce konektoru, nikdy do konverzace s Claudem.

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

## Používání

Stačí popsat dotaz, skill se spustí sám. Můžete ho vyvolat i výslovně: v nabídce „/“ je jako `reserse`,
v Claude Code `/zdroj-prava:reserse`, případně s typem dotazu a úrovní (`/zdroj-prava:reserse nda 2`; typy
`dsr`, `nda`, `tax`, `subpoena`, `mistni`, `vz`, `finance`, `ujma`, `stavebni`, `pracovni` …).

Příklady:

- *„Zaměstnanec žádá o kopii všech svých osobních údajů. Jak odpovědět a do kdy?“*
- *„Můžeme uplatnit odpočet DPH z faktury dodavatele, kterého správce daně považuje za nespolehlivého?“*
- *„Jaký je v Brně noční klid a kdy jsou z něj výjimky?“*

Skill se zeptá na **úroveň rešerše**: 1 – předpis, 2 – předpis a výklad (metodika úřadů, důvodové zprávy),
3 – vyčerpávající (navíc veškerá relevantní judikatura). Výstup uvádí, z jakého znění předpisu cituje, co prošel
a co se nepodařilo ověřit.

Veřejná verze **nemá schválené šablony odpovědí** – návrh odpovědi skill sestaví podle výchozí struktury.
Vlastní šablonu můžete přiložit do konverzace.

## Ochrana údajů

- Heslo zadáváte jen na přihlašovací stránce konektoru; Claude ho nevidí. Konektor ukládá jen otisk hesla.
- Konektor u každého volání zaznamenává čas, účet (e-mail), nástroj, výsledek, dobu a délku odpovědi –
  **ne obsah dotazů**. Záznamy se mažou po 13 měsících.
- Obsah konverzace zpracovává Claude podle podmínek vašeho účtu u Anthropicu.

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
