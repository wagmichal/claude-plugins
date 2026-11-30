# {{PROJECT}}

@_ai/_moc.md

## Kde co je

- Pracovní znalosti projektu jsou ve složce `_ai/`. Hlavní soubor je `_ai/_moc.md`.
- Ostatní soubory projektu ({{INPUTS}}) jsou vstupy. Neměň je bez výslovné žádosti, jen na ně odkazuj.

## Kam ukládat

| Co | Kam | Název |
|---|---|---|
| Zápis schůzky | `_ai/meetings/` podle `_ai/_templates/meeting.md` | `YYYY-MM-DD-tema.md` |
| Analýza řešení, produktu nebo konkurence, návrh, zadání pro vývoj | `_ai/analyzy/` podle `_ai/_templates/analyza.md` | `YYYY-MM-DD-tema.md` |
| Podklad nebo analýza pro nabídku (podklady, odhad) | `_ai/nabidky/` podle `_ai/_templates/analyza.md` | `YYYY-MM-DD-tema.md` |
| Odpověď na dotaz nebo jiná analýza, která nevede k vývoji ani k nabídce | `_ai/obecne/` podle `_ai/_templates/analyza.md` | `YYYY-MM-DD-tema.md` |
| Finální výstup pro klienta nebo vedení | `_ai/vystupy/` | `YYYY-MM-DD-tema-v01.ext` |
| Přepis, export, cizí zápis | `_ai/raw/` (nebo jen odkaz, pokud už leží v projektu) | `YYYY-MM-DD-zdroj-tema.ext` |

- Kam s analýzou: řešení, vývoj, produkt nebo konkurence → `analyzy/`; podklad pro nabídku → `nabidky/`; ostatní, třeba odpověď na něčí dotaz → `obecne/`. Když z obecné analýzy vznikne řešení, novou analýzu ulož do `analyzy/` a na tu původní odkaž.
- `tema` piš malými písmeny bez diakritiky, slova odděluj pomlčkou.
- Novou verzi výstupu ulož jako další soubor (`-v02`). Starou verzi nepřepisuj.
- Soubory projektu nikdy neukládej mimo složku projektu.

## Údržba `_ai/_moc.md`

Mapu aktualizuj po každém novém zápisu, analýze nebo výstupu:

- **Kontext** udržuj stručný a aktuální.
- **Klíčová rozhodnutí** obsahují jen platná a důležitá rozhodnutí ve tvaru datum – rozhodnutí – zdroj. Nahrazené rozhodnutí přepiš. Historie zůstává v zápisech schůzek.
- **Otevřené úkoly** ve tvaru kdo – co – do kdy. Hotové úkoly odstraň, záznam o nich zůstává v zápisu schůzky.
- **Schůzky, analýzy, nabídky, obecné a výstupy** jsou odkazy, nejnovější nahoře.

## Začátek práce

Než začneš nový úkol, vycházej z `_ai/_moc.md` a otevři relevantní zápisy schůzek a podklady.
