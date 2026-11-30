---
name: projekt-init
description: >-
  Založí jednotnou pracovní strukturu projektu pro Claude Code (CLAUDE.md +
  složka _ai/ s mapou _moc.md, meetings, analyzy, nabidky, obecne, vystupy,
  raw, _templates),
  nebo převede starší Cursor projekt (složka Cursor/ a .cursor/rules) na tuto
  strukturu. Použij, když uživatel chce založit nový projekt, připravit
  složku projektu, zavést strukturu _ai, převést projekt z Cursoru nebo
  zmíní projekty jako SMVAK, PERIMA, Zag_Airport či VyjadrovaciPortal.
---

# Projekt init

Cílová struktura (obsah piš česky):

```
<Projekt>/
├─ CLAUDE.md          ← pravidla projektu, načítá _ai/_moc.md
├─ (podklady)         ← vstupy, jen se čtou
└─ _ai/
   ├─ _moc.md         ← kontext, klíčová rozhodnutí, otevřené úkoly, odkazy
   ├─ meetings/
   ├─ analyzy/        ← řešení, architektura, produkt a konkurence, zadání pro vývoj
   ├─ nabidky/        ← podklady a analýzy k nabídkám, odhady
   ├─ obecne/         ← odpovědi na dotazy a ostatní analýzy
   ├─ vystupy/
   ├─ raw/
   └─ _templates/
      ├─ meeting.md
      └─ analyza.md
```

Šablony leží ve složce `templates/` vedle tohoto souboru. Kopíruj je a nahraď zástupné texty. Nic kolem textu šablon nepřidávej.

| Cílový soubor | Šablona |
|---|---|
| `CLAUDE.md` | [templates/CLAUDE.md](templates/CLAUDE.md) |
| `_ai/_moc.md` | [templates/moc.md](templates/moc.md) |
| `_ai/_templates/meeting.md` | [templates/meeting.md](templates/meeting.md) |
| `_ai/_templates/analyza.md` | [templates/analyza.md](templates/analyza.md) |

Zástupné texty:

- `{{PROJECT}}`: název složky přesně tak, jak je na disku.
- `{{INPUTS}}`: krátký výčet souborů a složek na první úrovni projektu kromě `_ai/`, `CLAUDE.md`, `.cursor/` a `.claude/`. Prázdná složka: `podklady projektu`.
- `{{KONTEXT}}`: odrážky z odpovědí uživatele (viz krok 3). Co uživatel neuvedl, nech jako `- …` a nic si nedomýšlej.

Prázdné složky `meetings/`, `analyzy/`, `nabidky/`, `obecne/`, `vystupy/` a `raw/` dostanou soubor `.gitkeep`.

## Postup: nový projekt

1. **Cesta.** Musí být jasná. Když chybí, zeptej se. Složku projektu nezakládej, dokud cestu uživatel neuvedl nebo nepotvrdil.
2. **Session ve složce.** Když session neběží v cílové složce a je dostupný nástroj `change_directory`, přesuň ji tam. Jinak zapisuj absolutními cestami a na konci připomeň, ať uživatel otevře novou session nad touto složkou.
3. **Kontext.** Jednou zprávou se zeptej na: klienta, cíl projektu, klíčové lidi (role) a odkazy (BookKit, Jira, SLS, meetingy). Uživatel může cokoli přeskočit.
4. **Kontrola.** Projdi jen první úroveň cílové složky. Mimo `_ai/` a `CLAUDE.md` nic neměň, nepřesouvej ani nemaž.
5. **Vytvoření.** Vytvoř soubory a složky podle tabulky výše.

## Postup: převod Cursor projektu

Platí, když projekt obsahuje `Cursor/` nebo `.cursor/rules/*cursor-knowledge*.mdc`.

1. Udělej body 1, 2 a 4 z postupu pro nový projekt.
2. **Plán převodu.** Ukaž uživateli, co se stane, a počkej na výslovný souhlas. Bez souhlasu nic nepřesouvej:
   - přejmenování `Cursor/` → `_ai/` (celá složka i s obsahem),
   - nové soubory a složky, které chybí (`nabidky/`, `obecne/`, `vystupy/`, `_templates/analyza.md`, `CLAUDE.md`),
   - úprava textových odkazů `Cursor/` → `_ai/` v `.md` souborech uvnitř `_ai/` (uveď jejich počet),
   - sloučení `_moc.md` do nové podoby (viz bod 4),
   - `.cursor/` zůstane beze změny. Smazat ho je samostatné rozhodnutí uživatele.
3. Po souhlasu přejmenuj složku a uprav odkazy.
4. **Sloučení `_moc.md`.** Převeď ho na sekce ze šablony `moc.md`. Veškerý dosavadní obsah zachovej:
   - „Schůzky“ → `## Schůzky`,
   - „Otevřené úkoly / termíny“ → `## Otevřené úkoly`,
   - „Analýzy“ → `## Analýzy`,
   - „Raw v Cursor“ a „Důležité vstupy mimo Cursor“ → `## Vstupy a raw`.
   Sekce `## Kontext` a `## Klíčová rozhodnutí` doplň z odpovědí uživatele a z rozhodnutí se stavem [platné] v zápisech schůzek. U každého rozhodnutí uveď zdroj. Co nejde doložit, nedoplňuj.
5. **CLAUDE.md.** Vytvoř ho ze šablony. Pokud původní Cursor pravidlo obsahuje projektová pravidla navíc oproti standardní šabloně Cursoru, přidej je na konec do sekce `## Pravidla navíc z Cursoru`.
6. **Existující soubory nepřepisuj.** Existující `CLAUDE.md` doplň jen o chybějící sekce a předtím ukaž, co přidáš. Existující šablony v `_templates/` nech beze změny.

## Hotovo

V odpovědi ukaž strom vytvořeného a odliš, co už existovalo a co přibylo. U převodu vypiš, co se přejmenovalo a kolik odkazů se upravilo. Jednou větou připomeň, že `CLAUDE.md` začne platit v nové session otevřené nad složkou projektu.
