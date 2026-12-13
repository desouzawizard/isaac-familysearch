<!-- Part of the familysearch-fulltext-sweep skill (FamilySearch full-text: API sweeps). Moved verbatim from SKILL.md. -->

## The place facet — "does this corpus hold records for town X?"

The `Place` facet returns **only the top level** until its parent is selected. Add levels
progressively, then read `facets[Place]`, which then enumerates municípios:

```
&c.recordPlace1=on&f.recordPlace0=8                      // 8 = South America, 6 = Mexico
&c.recordPlace2=on&f.recordPlace1=8,Brazil
&c.recordPlace3=on&f.recordPlace2=8,Brazil,Rio de Janeiro
```

★ **The best tool here, because it is immune to the paging ceiling** — facet counts are aggregates,
not pages. To prove absence: search a formula that appears on every page of the record type
(`"baptisei"` for baptisms, `"falleceu"` for deaths, `"contrahentes"` for marriages), facet to
município, and read off which towns are covered. **Prefer a facet negative over a sweep negative,
and both over a phrase negative.**

⚠ **But a facet counts where a record was FILED, not every place its text names.** A town can be
absent from the facet while documents filed elsewhere quote its registers at length — which is
exactly how a never-filmed parish book gets found, as a certified extract bound into another
jurisdiction's court file. **Never read a facet absence as "unmentioned".**

The facet chain also doubles as the partition key for sweeps. Via the API a 4th level is fine; only a
hand-built **UI** URL breaks on it.

⚠ **Not everywhere.** For Italy (Basilicata) the chain stops at the **province**: `c.recordPlace4`
returns **HTTP 400 "Unable to map record_place4"**. Filter comuni client-side from each entry's
`recordPlace` / `title`.

## ★ The co-occurrence sweep — the only reliable AND

Fetch everything matching one broad phrase and grep the text for the other terms. Grep for **many
targets in the same pass** — once the documents are fetched, extra patterns are free.

```js
window.__T={person:/\b[AÁ]gueda/, place:/Barra.{0,3}Man[sz]a/i, father:/Ba[sz]ilio de Sou/i};
window.__hits={}; window.__snips={}; for(const k in window.__T) window.__hits[k]=[];
window.__sweep=async(pages)=>{for(let k=0;k<pages;k++){
  if(window.__off>=900){window.__ceiling=true;break}        // ★ stop at the ceiling
  const j=await window.__q(window.__P,100,window.__off);
  const es=j.entries||[]; if(!es.length){window.__done=true;break}
  for(const e of es){const t=String(e.content.textDocument||'');
    for(const key in window.__T){const m=t.search(window.__T[key]);
      if(m>=0){window.__hits[key].push(e.id+' '+e.content.recordDate);
        window.__snips[key+'||'+e.id]={ti:e.content.title, w:t.slice(Math.max(0,m-170),m+190)}}}}
  window.__off+=100; await new Promise(r=>setTimeout(r,110));} return 1};
```

**Capture the snippet on the first pass** — storing only arks means re-fetching to read the hits.
**Count DISTINCT arks, not hits**: dedupe with a `Set` before reporting any number.

⚠ **Co-occurrence is only meaningful in a narrative document.** Catalogue and finding-aid pages list
dozens of unrelated cases — one page held three different jurisdictions' probate entries — so two
terms on such a page mean nothing. Check `recordType`/`title` before treating a hit as a link.
