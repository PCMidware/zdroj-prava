# Správa a tvorba šablon

> Přesunuto ze `SKILL.md`. Čti, když uživatel chce šablonu vytvořit, upravit nebo schválit (Krok 6).

## Metodika správy šablon

### Organizace šablon

Šablony jsou organizovány podle kategorií ve složce `sablony/` pluginu. Verze pro advokáty zatím žádné nemá; podle této metodiky si advokát připraví vlastní šablonu a přiloží ji do konverzace. Každá šablona by měla obsahovat:

1. **Kategorie**: Typ dotazu, který šablona řeší
2. **Název šablony**: Popisný identifikátor
3. **Případ použití**: Kdy je tato šablona vhodná
4. **Spouštěče eskalace**: Kdy by tato šablona NEMĚLA být použita
5. **Požadované proměnné**: Informace, které musí být pro každé použití přizpůsobeny
6. **Tělo šablony**: Text odpovědi se zástupnými symboly proměnných
7. **Navazující kroky**: Standardní kroky po odeslání odpovědi
8. **Datum poslední revize**: Kdy byla šablona naposledy ověřena z hlediska správnosti

### Životní cyklus šablony

1. **Vytvoření**: Návrh šablony podle osvědčených postupů a podnětů týmu
2. **Revize**: Kontrola a schválení obsahu šablony právním týmem
3. **Publikace**: Přidání do knihovny šablon s metadaty
4. **Použití**: Generování odpovědí pomocí šablony
5. **Zpětná vazba**: Sledování, kdy jsou šablony při použití upravovány, pro identifikaci možných vylepšení
6. **Aktualizace**: Revize šablon při změnách práva, interních předpisů nebo osvědčených postupů
7. **Vyřazení**: Archivace šablon, které již nejsou aplikovatelné

## Průvodce tvorbou šablon

Při pomoci uživatelům s tvorbou nových šablon:

### 1. Definujte případ použití

- Jaký typ dotazu tato šablona řeší?
- Jak často se vyskytuje?
- Kdo je typickým publikem?
- Jaká je typická úroveň naléhavosti?

### 2. Identifikujte povinné prvky

- Jaké informace musí být obsaženy v každé odpovědi?
- Jaké regulatorní požadavky se uplatní?
- Jaké interní předpisy organizace tento typ odpovědi upravují?

### 3. Definujte proměnné

- Co se mění při každém použití? (jména, data, konkrétnosti)
- Co zůstává stejné? (právní požadavky, standardní formulace)
- Používejte srozumitelné názvy proměnných: `{{requester_name}}`, `{{response_deadline}}`, `{{matter_reference}}`

### 4. Připravte návrh šablony

- Pište srozumitelným, profesionálním jazykem
- Vyhněte se zbytečnému právnímu žargonu pro obchodní publikum
- Zahrňte všechny zákonem požadované prvky
- Přidejte zástupné symboly pro veškerý proměnný obsah
- Zahrňte šablonu předmětu, pokud je určena pro e-mail

### 5. Definujte spouštěče eskalace

- Ve kterých situacích by se tato šablona NEMĚLA používat?
- Jaké charakteristiky naznačují, že věc vyžaduje individuální přístup?
- Buďte konkrétní: vágní spouštěče nejsou užitečné

### 6. Přidejte metadata

- Název a kategorie šablony
- Číslo verze a datum poslední revize
- Autor a schvalovatel
- Kontrolní seznam navazujících kroků

### Formát šablony

```markdown
## Šablona: {{template_name}}
**Kategorie**: {{category}}
**Verze**: {{version}} | **Poslední revize**: {{date}}
**Schválil/a**: {{approver}}

### Použít, když
- [Podmínka 1]
- [Podmínka 2]

### NEPOUŽÍVAT, když (spouštěče eskalace)
- [Spouštěč 1]
- [Spouštěč 2]

### Proměnné
| Proměnná | Popis | Příklad |
|---|---|---|
| {{var1}} | [co to je] | [vzorová hodnota] |
| {{var2}} | [co to je] | [vzorová hodnota] |

### Předmět
[Šablona předmětu s {{proměnnými}}]

### Tělo
[Tělo odpovědi s {{proměnnými}}]

### Navazující kroky
1. [Krok 1]
2. [Krok 2]

### Poznámky
[Jakékoliv zvláštní pokyny pro uživatele této šablony]
```
