---
name: "familysearch-fulltext-sweep"
description: "Query the FamilySearch full-text corpus programmatically via its search API — bulk counts, full page OCR, place facets, and partitioned co-occurrence sweeps. Use when a search returns zero, when two terms must co-occur, or when you need to prove a record set is absent."
---

# FamilySearch full-text: API sweeps

The full-text results page is client-rendered, so fetching its HTML gives nothing. It calls an XHR
endpoint you can call yourself from any `familysearch.org` page. That turns a navigate + 10 s wait +
DOM read into one `fetch`, and it returns **each document's full OCR text** — which is what makes
everything below possible.

Requires JavaScript execution on familysearch.org, and a signed-in session: if the API returns
**503 with `text/html`** and pages redirect to `ident.familysearch.org`, the session has expired —
ask the person to sign in, and never enter credentials yourself.

## Setup

```js
window.__C='&c.collectionId=on&f.collectionId=<id>&f.collectionId=<id>'
        +'&m.defaultFacets=on&m.queryRequireDefault=on';
// ⛔ NO year filter by default. f.recordYear0 is a CENTURY BUCKET, not a lower bound — see Traps.
const CENT=c=>window.__C+'&c.recordYear1=on&f.recordYear0='+c;   // 1600|1700|1800|1900|2000
window.__q=async(p,n,off)=>fetch(
  '/service/search/fulltext/search?count='+n+'&offset='+(off||0)+window.__C
  +'&q.text='+encodeURIComponent(p),{headers:{accept:'application/json'}}).then(r=>r.json());

const j=await window.__q('"de nação Benguella"',1,0);
j.results   // the TOTAL — identical to the DOM's "Filtered Search Results (N)"
```

| Field | What |
|---|---|
| `results` | total count — independent of paging, but **inflated**; see adjacency below |
| `entries[].id` | **the image ark** — go straight to the image |
| `entries[].content.textDocument` | **the full OCR of the page** |
| `entries[].content.highlightTexts` | ★ **the match validator** — see adjacency below |
| `entries[].content.recordDate / recordPlace / title / recordType` | jurisdiction and film title |
| `entries[].collectionId / collectionTitle` | **the collection's real name** — verify it, don't trust a remembered label |
| `facets` | `Collection`, `Year`, `Place`, `Record Type` |
| `links.next.href` | the API's own next-page URL |

`count=100` works and is the practical maximum.

## ⛔⛔ What a quoted string actually matches

Matching is **exact at the word level** — `"Justyno dos Reis"`, `"Barrra Mansaa"` and other
misspellings all return **0**, so there is no fuzzy spelling tolerance. Diacritics are folded
(`"obitos"` and `"óbitos"` give the same count). A hyphen is treated as a space, so `"Barra-Mansa"`
and `"Barra Mansa"` are identical. Commas are ignored.

⛔ **But quoting does NOT force the words to be adjacent.** A hit may have the words scattered across
the page. `highlightTexts` tells you which:

| `highlightTexts` | meaning |
|---|---|
| **one** highlight, e.g. `[Justino dos Reis]`, and `textDocument.search(/phrase/i) >= 0` | ✅ **true phrase** |
| **several**, e.g. `[Justino ~ dos Reis]`, and `search()` returns `-1` | ⛔ **words found separately** |

★ **So positive counts are inflated.** Worked example: `"Justino dos Reis"` = 14, of which only **9**
are true phrases; two of the false ones are records whose declarant is *Manoel Gonçalves **dos
Reis*** with a *Justino* elsewhere on the page. **Run the highlight test before reporting any count
as a number of real hits.**

⚠ **The reading bug this causes.** Do not write
`t.slice(Math.max(0, t.search(/phrase/i) - 300), …)`: when the regex misses, `search()` returns
`-1`, the window silently becomes `slice(0, …)`, and you read the top of the document believing it
is the match. **Check the index is `>= 0`, or locate the hit from `highlightTexts`.**

### ⛔ Multi-word strings are not a usable AND
It is tempting to conclude a quoted string ANDs its words, and sometimes it behaves that way:
`"escravos Barra Mansa"` = 2, with highlights `escravos ~ Barra Mansa`.
⛔ **But a longer string can return 0 against known co-occurrences** — `"<priest> <town>"` returned
**0** while 4 of that priest's 5 documents demonstrably contained the town. A zero on a 3+ word
string **proves nothing**. Two *separate* quoted phrases are **OR'd** (verify once: A + B returns
exactly `count(A)+count(B)`).

★★ **Consequence for negatives.** A long phrase returning zero is **weak** evidence. Rest an absence
claim on the **regex sweep** and the **place facet**, and say which. "Zero across 28 phrasings"
sounds strong and isn't; "683 documents examined individually, none matching" is.

## ⛔⛔ The deep-paging ceiling

**`offset` works only to about 1,000. Past that the API silently returns PAGE ONE** — no error, no
empty result, just the top documents again. A loop paging to offset 5,000 re-fetches the first page
forty times and looks healthy throughout. Measured:

| offset (count=100) | overlap with page 1 |
|---|---|
| 100, 200, 400, 900 | 0 — real, disjoint pages |
| 1500, 2500 | **100 — identical to page 1** |

This produces false confidence both ways: **negatives that only examined the top 1,000 documents**,
and **counts inflated** by one document being counted on every phantom page (one ark appeared 14
times).

### Always verify disjointness before trusting a sweep
```js
const A=new Set((await window.__q(P,100,0)).entries.map(e=>e.id));
const B=new Set((await window.__q(P,100,900)).entries.map(e=>e.id));
[...A].filter(v=>B.has(v)).length   // 0 = real paging; ~100 = ceiling hit
```
Small overlaps (a few documents) between adjacent deep pages are normal — ranking is not perfectly
stable at score ties. A **total** overlap means the reset. ⚠ Probe with `count=100` and compare
**sets**; at `count=5` the behaviour is confusing and non-deterministic.

### ★ The fix: PARTITION the corpus into sub-1,000 slices
`results` counts and all filters are reliable, so cut the corpus into pieces each under ~1,000 and
sweep every piece to completion:

- **by collection** — one `f.collectionId` at a time; read the ids off the Collection facet's `params`
- **by place** — the place-facet chain in `references/facets-and-cooccurrence.md`, one município at a time
- **by century** — `CENT(1600|1700|1800|1900|2000)`, one bucket at a time, **and never alone.**
  ⛔ A document with an empty `recordDate` falls in **no** bucket. Measured at Carmo do Rio Claro:
  `"baptisei"` = 1,040 unfiltered, but the 1800 + 1900 buckets = 677; every act for the family
  sought was among the 363 undated ones, and the bucketed sweep reported itself complete. If the
  buckets don't sum to the unfiltered total, sweep the remainder unfiltered. **Prefer the place
  facet as the partition key** — facets do not drop undated documents.
- **by narrowing the phrase** — a qualified form is often a tractable subset: a bare town name at
  2,957 became `"de <town>"` 715, `"Cidade de <town>"` 179, `"Juizo de Orfaos de <town>"` 46

**Check each slice's `results` is under ~1,000 before sweeping, and state your coverage.** "Swept the
first 1,000 of 5,168" is honest and useful; "swept 5,168" when you did not is not. Coverage belongs
next to every negative.

## Execution limits

- **Output**: the JS bridge rejects results containing `?`, `&` or `=`, or over ~1 KB. Always end with
  `.replace(/[?&=]/g,' ').slice(0,1200)`.
- **45 s call timeout.** Roughly 10–15 fetches per call is safe. For more, launch detached and poll:
  ```js
  window.__sweep(10).then(()=>{window.__fin=true});   // returns immediately
  ```
  Keep all state on `window` (`__off`, `__hits`) so a timeout loses nothing and the work resumes.
- **Only one heavy job at a time.** A detached sweep starves later calls and they time out. Kill it by
  setting its offset past the end (`window.__off=999999`) before starting something else.
- Put ~110–250 ms between fetches.

## The place facet — "does this corpus hold records for town X?"

**Moved to `references/facets-and-cooccurrence.md`.** Read it when you test whether a corpus covers a town, or need two terms to co-occur.

## ★ The co-occurrence sweep — the only reliable AND

**Moved to `references/facets-and-cooccurrence.md`.** Read it when you test whether a corpus covers a town, or need two terms to co-occur.

## Traps

**Moved to `references/traps.md`.** Read it before you report any count or any zero from a sweep.

## ⛔ Building the name test

- **Test the least-variable token: the surname, spelling-folded — never a word-order phrase.**
  Registers write surname-first (*"Passeri Biagio Antonio"*) and name dead parents by given name
  alone (*"figlia di fu Biase"*), so run a second, independent pass for `fu <Given>`.
- **Fold every recorded spelling into character classes** (z/s, single/double consonant, vowel
  drift) and test the pattern against all of them before using it. Worked example, covering 17
  recorded spellings of one Italian surname with no false positive on 23 unrelated surnames from
  the same registers:
  `/\b(?:p[aeou][sz]{1,2}[aeiou]r[ioeat]|p[aeu]sc[ae]r[it]|p[ae]p[ae]r[io]|p[ae]tteri|cassari|palceri)/i`
  The leading `\b` stops it matching inside a longer word (*Appassero*, *Compasseri*); the end is
  left open so derived forms like *Passarinho* still match.
  ⛔ An earlier published version missed five spellings, including the one on the very act it was
  written to find. Every sweep run with it was a void negative.
- **OCR splits words at line ends** ("Feli ciana", "Mo reira", "bap tisei"). Run the test a
  second time on the text with breaks removed — `t.replace(/[-¬]?\s*\n\s*/g,'')` — or write
  break-tolerant patterns (`/Mo\s?-?\s?rei\s?-?\s?ra/`). Treat those hits as candidates to read.
- **Positive-control the test** on a document you know contains the name before trusting a zero.

## ★★ Before trusting any name search: find the clerical formula

The most expensive error is a well-run search for the wrong phrase. Registers are formulaic, and the
formula varies by parish, clerk and decade. **Read one real page of the register you are searching,
then build the phrase from what the clerk actually wrote.**

A worked example: seven variants of `"<name> de nação <X>"` all returned zero, with controls alive in
the thousands. The register wrote origin as a **bare surname** — *"Ricardo Moçambique"*, *"Luiza
Benguella"* — so every variant tested a shape that clerk never used. The same register also wrote
*"de nação"* with **no origin named at all**, which is why the generic phrase had 5,166 hits while the
named origins had ~685 between them.

Related habits:

- **Run both spellings and keep the larger — don't assume the archaic one wins.** `Benguella` 67 beat
  `Benguela` 6, but `Moçambique` 73 beat `Mossambique` 4. Also ph/f, y/i, z/s.
- **Test whether a film is OCR'd before trusting a zero.** Search a word that must appear on every
  page of that record type. Hundreds of hits means your zero is meaningful; zero for the common word
  means the film is dark and must be browsed. ⚠ **One control word can still miss pages:**
  `"matrimonio"` reached only 31 of a marriage book's 38 pages and missed a known act;
  `"Ritual Romano"` recovered it. Run **two unrelated formula words per book** and union them.
- **Search the people standing next to the person** — declarants, witnesses, godparents, heirs.
- **Search the record number**, not the name, when a name search fails.
- **Search the official, not the family.** A parish priest's name retrieved four extracts from his own
  registers across fifteen years; the register's boilerplate (`"assentos de baptismo"`,
  `"certifico que no livro"`) retrieved the rest. Officials recur where families appear once.
- **An identifier can outlive its institution.** Origin was still recorded in civil registrations
  years after the practice it described had ended; don't cap the window at the institutional end date.
- **A lost register can survive as a quoted extract.** Certified transcripts of parish books were
  copied into probate and notarial files, which may be OCR'd even when the register itself was never
  filmed. Courts demanded them as proof, so follow the procedure that generated the copy.
- **Know which fields a record type actually carries** before building a plan on it. One register
  recorded *name, colour, age, status, parentage, occupation* — and **not** origin, the one field the
  research needed. Read one example before treating a series as the answer.

## Coverage outside Rio de Janeiro (measured Nov 2026)

**Moved to `references/coverage.md`.** Read it when the search is outside Rio de Janeiro, or when you triage hits without opening the viewer.

## Triage without opening the viewer

**Moved to `references/coverage.md`.** Read it when the search is outside Rio de Janeiro, or when you triage hits without opening the viewer.
