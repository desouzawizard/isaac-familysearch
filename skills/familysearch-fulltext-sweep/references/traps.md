<!-- Part of the familysearch-fulltext-sweep skill (FamilySearch full-text: API sweeps). Moved verbatim from SKILL.md. -->

## Traps

- ⛔ **The paging ceiling** and **the adjacency/highlight issue** in SKILL.md — the two most dangerous
  things here, because both fail silently.
- ⛔ **Never grep a bare name fragment.** `/gueda/i` matches **"Bangueda"** — OCR for *Benguela*;
  `/dos Reis/` matches **"Angra dos Reis"**, a município with 12,327 hits. **A place or an origin
  term can contain the letters of your person's name.** Anchor with `\b`, include the initial, and
  re-read every hit's context before counting it. The same trap works inside a name:
  `/Lina Fernandes/` matched *Umbellina Fernandes*, so write `/\bLina Fernandes/`.
- ⛔ **Deduplicate before reporting leads.** Records were filmed in duplicate, sometimes triplicate.
  Four arks collapsed to two documents; eight to four people. Compare `textDocument` — identical or
  near-identical text, or a shared film prefix, means one record. (Separately, duplicate filming is
  why a page missing from one filming may be readable in another.)
- ⛔ **`f.recordCountry` breaks both the full-text and catalogue endpoints.** Never use it.
- ⛔ **`q.anyPlace` does not constrain full-text search** — it filters only *indexed* records.
- ★ **Scoping to one film works:** `&q.groupName=<DGS>` or `&f.groupName=<DGS>` (tested 15 Nov 2026: «"Barão do Rio Claro"» 247 → 35 with either). ⛔ **A wrong DGS returns 0, not an error.** A mistyped film number (106… for 105…) once produced a "film scoping doesn't work" note that voided a negative. Take the DGS from the viewer («Film # …»), not from notes, and run one phrase you know is on that film before trusting a scoped zero.
- ⛔⛔ **`f.recordYear0` is NOT a lower bound — it selects a CENTURY BUCKET.** `f.recordYear0=1800`
  means *the 1800s only* and silently drops everything from 1900 on. Measured: `"Agueda"` across
  three collections = **1,149** with it and **9,784** without; the 1900 bucket alone held 6,143
  documents that every sweep had missed. The Year facet says so openly, returning buckets
  `1600/1700/1800/1900/2000`. Use it **deliberately as a partition key**, one century per slice,
  and **never as "from year X onward"**. Filter by exact year after the fact, in your own code.
- ⛔ **Before you trust any filter, take a document you KNOW is in the corpus and confirm the filter
  returns it.** A 1963 document in collection 1582573 returned 0 filtered and 1 unfiltered;
  `"Manoel Antonio Moreira"` in the 1800s bucket dropped **both** known 1827/1833 acts. A filter
  that silently drops a century is indistinguishable from a thorough search — the sweep *reports
  itself complete either way*. One positive control costs one call and is the only thing standing
  between you and a confident false negative.
- ⚠ **A sweep inherits whatever was in `window.__C` when it ran.** When you report a negative, report
  the filter string with it. "Nothing found" without the filter is not a finding.
- ⚠ **The index date can be the EVENT date, not the document's.** A certificate indexed 1846 proved
  to be an 1856 document quoting an 1846 birth. Don't filter by year on that assumption.
- ⚠ **Verify the collection's real name** from `collectionTitle`. A collection labelled for one record
  type is often an umbrella holding several — probate, civil registration and parish books together.
- ⚠ In the UI, result lists **lazy-load**: `count=50` does not put 50 cards in the DOM. Use the API,
  or scroll. Read the total from the header `Filtered Search Results (N)`, never a loose
  `\d+ results` regex.
