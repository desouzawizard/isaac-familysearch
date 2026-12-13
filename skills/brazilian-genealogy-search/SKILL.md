---
name: "brazilian-genealogy-search"
description: "Search Brazilian genealogical records across FamilySearch full-text and indexed collections, the Almanak Laemmert, the Hemeroteca Digital Brasileira and provincial presidential reports — including the baptism, marriage and death records of enslaved and freed people. Covers the control-search method that makes a zero result mean something, literal-spelling variant ladders for Brazilian names, how to read a parish or civil act for filiation and naming culture, the nacao phrase ladder for African-born ancestors, and the Hemeroteca URL recipe with its stale-render trap. Use when researching a Brazilian ancestor, when a search returns nothing and the negative has to be proven, or when a record that should exist in Brazil will not surface."
---

# Searching Brazilian records

## THE PRIME DIRECTIVE: never trust a zero

A zero result means nothing until you prove the corpus is searchable. **Before accepting any negative, run a control search for a word that must appear on every page:**

| Record type | Control word |
|---|---|
| Death books | `falleceu`, `sepultei`, `cemiterio` |
| Baptism books | `baptisei` |
| Marriage books | `casamento`, `contrahentes` |
| Any Brazilian corpus | the município name alone |

Hundreds of hits means the corpus is searchable, so your zero is **meaningful**. Zero for the control word means the corpus is **dark** — it must be browsed, and your negative is worthless.

Apply this to every corpus, not just the first. A rule learned on one archive does not transfer automatically.

**The companion directive: never trust a number you did not watch arrive.** Search interfaces redisplay the *previous* query's totals while the new one runs. See the stale-render trap in `references/hemeroteca.md` — it is the single most productive source of false findings in this work.

## Spelling — full-text search is literal

Run **every** variant. These are not edge cases; they routinely halve or zero a result set.

- **z / s** — `Basilio` vs `Bazilio`, `Souza` vs `Sousa`
- **y / i** — `Luiz` vs `Luis`, `Nictheroy` vs `Niterói`
- **ph / f** — `Josepha` vs `Josefa`, `Lindolpho` vs `Lindolfo`
- **Doubled consonants in period orthography** — `Benguella` not `Benguela`, `Mança` for `Mansa`, `ç` for `s`. This matters most for the *nações*: run both spellings of every one.
- **Accents** — strip and restore them; OCR drops them inconsistently
- **Hyphenation of place names** — printed sources hyphenate (`Barra-Mansa`), and the two systems behave differently, so measure per system rather than carrying a rule across:
  - **FamilySearch full-text: the hyphen is IRRELEVANT.** Measured 19 Oct 2026 — `"Barra-Mansa"` = 2,957 and `"Barra Mansa"` = 2,957, identical; the engine treats a hyphen as a space. ⛔ An earlier version of this rule claimed 0 → 608 here. **That claim was itself the error** — the 0 → 608 measurement came from Internet Archive, not FamilySearch — and it was withdrawn once measured. If you meet it again in an older doc, it is wrong.
  - **Hemeroteca: the hyphen is poison.** `"Barra Mansa"` = 130,681 but `"Barra-Mansa"` = 1,140,797, because the index splits on the hyphen and matches *Barra* / *Mansa* loose.
  - ★ **The tell is the impossible number.** A small town cannot appear on 1.1 M pages. A result far larger than the term could plausibly support means the index tokenised your term — treat the count as evidence about the engine, not about the town.
  - ★★ **The general rule this is an instance of: a spelling or syntax finding is a fact about one search engine, not about the name.** Re-measure it on each system before relying on it, and when you withdraw one, sweep every doc and skill that repeats it — a correction that reaches only one of its homes leaves the other homes contradicting it.

**Run the full name AND the short name separately, then compare.** A man printed as *Antonio Justino dos Reis* also matches a search for *Justino dos Reis* — but the short form additionally catches **other men**. Where the two disagree about which years a person appears in, the full-name result is the reliable one and the short-name extras must be read before being claimed.

Indexers also garble given names badly. One woman appeared as *Georgina, Dionysia, Olimpia, Piomyria* and *Thamazia* — all the same person. **Anchor identity on the parents' names, never on the given name.**

## Core techniques

1. **Records were kept in DUPLICATE** — civil *and* parish, and each filmed separately. A page missing from one film is not a missing record. A lost parish book may survive as a **diocesan copy**. Always ask for both.
2. **Search the record NUMBER, not the name**, when a name search fails. A termo number is unique and appears in both copies.
3. **Search the people standing next to the person** — declarants, witnesses, godparents, the person who signed for an illiterate relative, in-laws, employers, former enslavers. This finds records no name search reaches. Godparents in Brazilian baptisms are overwhelmingly kin, and for slavery-era work **the enslaver's name is the index key** to the records that name the ancestor.
4. **Check the CATALOGUE before concluding a record doesn't exist.** Absence of a subject heading is proof; failed searches are not.
5. **Read the IMAGE, not the index.** Indexes carry wrong years, invented names and impossible dates.
6. **A place-name on a profile can be a standardiser artifact.** Check the source document before believing a jarring birthplace.
7. **Indexed search and full-text search have DIFFERENT coverage.** Always run both.

## Reading a Brazilian record — where the genealogy actually lives

A birth entry follows a fixed clause order (Decreto 9.886/1888, art. 58). The genealogy is in clauses 5 and 6:

- **Filiação** — *filho legítimo do declarante e de sua mulher Dona [—]*
- **★ Avós** — *neto paterno de [—] e [—], e materno de [—] e [—]* ← **this names the generation above**

Words to hunt: `neto paterno de` · `filho natural` · `pai incógnito` · *já fallecid**a*** (feminine singular) vs *já fallecid**os*** (plural). **That grammatical difference is evidence** — one grandparent named in the feminine singular means no grandfather was declared.

⚠ A grandchild's record names the **grandparents**, not the great-grandparents. To reach generation N you need the birth records of generation N−2's children. Getting this wrong wastes whole sessions.

## Records of enslaved and freed people

**Moved to `references/enslaved-and-freed.md`.** Read it whenever the ancestor may have been enslaved or freed, or you need an enslaver's name or a nação.

## ★★ THE HEMEROTECA — the working recipe

**Moved to `references/hemeroteca.md`.** Read it before any Hemeroteca Digital Brasileira search (URL recipe, stale-render trap, reading results).

## The corpus map

| Corpus | Holds | Notes |
|---|---|---|
| **FamilySearch** indexed + full-text + catalogue | civil registration, Catholic parish records | Different coverage per route — run all three |
| **★ Hemeroteca Digital Brasileira** | newspapers **and the full imperial Almanak**: runaway ads, emancipation lists, obituaries, *missa de sétimo dia*, **editais de inventário** | See the recipe above. CAPTCHA on images |
| **Almanak Laemmert 1844–1889** | per município: Camara Municipal, Juizes de Paz, **Officiaes de Justiça**, tabelliães, **Fazendeiros de Café / proprietários** | Best reached through the Hemeroteca. ⚠ The Biblioteca Nacional's *other* online copy is **1891–1940** — too late for imperial research |
| **Relatórios dos Presidentes da Província** | matrícula statistics, official lists, Fundo de Emancipação | Digitized, full-text, chronically under-used |
| **Arquivo Nacional (SIAN)** | 1872 matrícula, ingênuos, alforrias | Registration required |
| **APERJ / state archives** | comarca inventários | Often un-filmed |

⚠ **The Almanak was issued in TWO volumes per year — Corte and Província.** Only the Província volume carries municipal officeholder rosters. Diagnose before trusting a negative: a Província volume has dozens of `Camara Municipal` and `Juizes de Paz` matches; a Corte volume has **zero** and cannot answer any município question however large the file is.

**Internet Archive full-text**: `archive.org/search?query=<terms>&sin=TXT` searches inside scanned volumes. Page-level AND — both phrases must be on the same page.

## Searching inside a scanned volume (archive.org)

**Moved to `references/archive-org.md`.** Read it when you search inside a scanned book on archive.org.

## Calibrate expectations to the aperture

Before spending days on a printed source, ask how many people it could possibly name. One parish in 1883 recorded **29 eleitores** — twenty-nine qualified voters in the whole freguezia. Almanacs and newspapers cover the propertied and the officeholding. A labouring or formerly enslaved family will not be in them, and that is the size of the aperture, not a research failure.

Say so plainly rather than grinding. But note the two corollaries: **the enslaver IS in those sources**, which is often the way through when the ancestor is not — and **the enslaved person is in the advertisements**, the one genre where they are named, described and located by their own given name.

## Report what you actually have

Keep three levels separate and never let them blur:

1. **Citation** — periodical, year, edition, page. Earned by the search.
2. **Co-occurrence** — two terms on one page. Narrows the field; proves nothing.
3. **Identification** — this record is about this ancestor. Requires a matching parent, place, date or owner, and is almost never established by a given name alone.

A common given name in a metropolitan daily is level 1. Write it up as level 1, state what would raise it to level 3, and test for that rather than asserting it. Log the queries that came back **empty** too, with the control that proves the corpus was live — a recorded negative is what stops the next session repeating the work.