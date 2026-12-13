---
name: "familysearch-catalog-and-images"
description: "Find, open and read FamilySearch record images that no index or full-text search reaches — catalog film lists with access rights, the Images API, locating a page by date, reading past the viewer zoom, then attaching and verifying."
---

# Catalog → film → page → attach

## ⛔ Hard rules (the same in every skill that can change the tree)

1. **Least-destructive governs.** When two parentages compete, attach both and document the
   conflict: add the documented couple as a second parent couple, leave the existing one
   preferred, and put the argument in the reason and a note. **Never detach to resolve a
   dispute**, even with permission to detach. Before removing any relationship, check what
   else reaches the tree owner only through it; one detach once cut a 27-generation line.
2. **Living people.** Treat anyone born in the last 100 years with no recorded death as
   living: do not create, edit, describe or name them. A "Deceased" flag is not proof.
3. **Read the image** before anything reaches the tree. An index entry, a hint, a snippet
   or an AI card is a lead, not evidence.
4. **Stop at the first HTTP 403 or 429** and wait 30+ minutes. Never retry around it.

Use this when a record *should* exist but name search and full-text find nothing. The usual reason
is not that the record is missing: the image is **unindexed**, **badly indexed** (a 1875 Genzano birth
was indexed as "Parisi" for *Passeri*), or the one page the machine index **failed on**. The fix is
to go to the film and read the page.

The pipeline, every time:

0. **Jurisdiction** — where was the family *on that date*? Settle it before opening any film.
1. **Catalog** — which film/DGS holds the series, and can this account see it?
2. **Images API** — list the image groups and every image ark in them.
3. **Locate** — bracket the date with index dates, or binary-search with corner grids.
4. **Read** — DeepZoom tiles at ~1:1. Never trust a snippet or an index value.
5. **Check the tree** — is it already attached? Then attach and **verify by API**.

All calls run from any signed-in `familysearch.org` tab via JavaScript.

## 0. Jurisdiction first

⛔ A perfect search of the wrong parish is worth nothing. Tested 13 Nov 2026: a whole July 1881
sequence in the Uberabinha (MG) marriage book was read page by page for a couple who, it turned out,
had moved by ox cart to Campo Grande (then Mato Grosso) in November 1880 — their wedding place,
"Fazenda Progresso", was in Mato Grosso. Before browsing:

- Check migration dates (notebooks, children's birthplaces, the family book) against the event date.
- A child's birth year bounds a marriage: a son born 1882 means the wedding was before 1882.
- Place clues from trees and books are good for *where* even when their dates are wrong.
- Write the chosen jurisdiction and the evidence for it at the head of your notes.

## 0b. Setup (paste once per page load — navigation wipes `window`)

```js
window.out = s => String(s).replace(/[?&=]/g,' ').slice(0,1200);   // the bridge blocks ? & = and >~1 KB
window.__tok = (document.cookie.match(/fssessionid=([^;]+)/)||[])[1];  // bearer for /platform and GraphQL
window.__get = async u => { for (let k=0;k<5;k++){ const r=await fetch(u,{headers:{accept:'application/json'}});
  const t=await r.text(); if (r.ok && t.length>2) return JSON.parse(t); await new Promise(z=>setTimeout(z,1200*(k+1))); }
  throw new Error('gave up'); };                                       // empty bodies = throttling; retry
window.__gql = async q => { for (let k=0;k<6;k++){ const r=await fetch('/records/images/orchestration/',{method:'POST',
  headers:{'content-type':'application/json',authorization:'Bearer '+window.__tok},body:JSON.stringify({query:q})});
  if (r.status===200) return r.json(); await new Promise(z=>setTimeout(z,1500)); } return null; };  // first calls often 503
const AL='M9S3Q7W4HCZ8D6XFNJVK2LGP5RTYB1';
const enc=n=>{n=+n; if(!n) return AL[0]; let s=''; while(n>0){ s=AL[n%30]+s; n=Math.floor(n/30);} return s;};
window.__apid2ark = ap => { const p=ap.split('-'); const a=enc(p[1]), b=enc(p[2]), c=enc(p[3]);
  return '3:1:'+(enc(a.length)+enc(b.length)+a+b+c).match(/.{1,4}/g).join('-'); };
// self-test: TH-1971-33393-411-80 → 3:1:3QS7-L943-36L ; TH-909-64949-88293-95 → 3:1:3Q9M-CSDQ-13H3-3
```

Rules: **one worker** for bulk crawls (four parallel workers produced 83 silent failures); pace
150–250 ms; park big results on `window` and page them back; launch long jobs detached and poll.
**Navigating the tab kills a detached job** — finish it or read its state before moving on.

## 1. Catalog — what was filmed, and who may see it

| Call | Returns |
|---|---|
| `GET /service/search/catalog/v3/search?count=100&m.defaultFacets=on&m.queryRequireDefault=on&q.place=<City, State, Country>&q.place.exact=on` | `totalHits`, `searchHits[].metadataHit.metadata.identifier.value` → `…/koha:N` or `olib:N`, `title[0].value`. Also takes `q.keywords`, `q.title`, `q.filmNumber`, `q.availability=Online` |
| `GET /search/orchestration/catalog/<koha:N \| olib:N>` | **every film row + access rights in one call**: `copies[]{publicNote, callNumber, dgs, item}`, `dgsPermissions[]{dgsNumber, imagePermissions[]}`. For `olib:` records: `source.film_note` (⚠ an object, not an array, when there is one row) with `digital_film_rights` |
| `GET /service/search/catalog/catpl/place/<placeSetId>` | parent/child places and **former names with dates** |
| UI film link | `/en/search/catalog/film?dgs=<9-digit DGS>&cat=<id>&i=0` |

Permission words: `ThemisPrmAnyone` = online · `Fhlc`+`Affiliate` = **FamilySearch Center / affiliate
library only** · `LdsMember` = signed-in Church members · `NoAccess` (often just covers/first frames)
· `Sensitive`.

**List a whole place:** search → ids → orchestration per id at 200 ms. 17 places took < 40 s.
Repeat with `q.keywords=<town>`: records are often filed under a neighbour, a diocese or an old name.
A place whose titles are all "Cartório …" has **no parish books filmed** (Campo Grande, MS: six
records, all civil) — say so instead of browsing.

⚠ The catalog's volume notes beat the viewer's headings. Three times the viewer label was wrong
("Births 1876–79" opened at 1866; a "Death" group was a birth register; "1954" meant 1854).
**Open the first image and read its date before trusting either.**

⛔ **The catalog's *place* is a claim too.** Tested 15 Nov 2026: koha:23252, filed under Itatiaia and Resende (Rio de Janeiro), indexed into the **RJ** Catholic collection, is really **Santo Antônio do Itatiaia, Ouro Branco (Minas Gerais)** plus **N.S. da Boa Viagem, Itabirito (MG)**. The image heading reads «deste Bispado de Marianna… Comarca de Villa Rica». Clues in the record itself: originals held at a different state's archive (Arquivo Arquidiocesano de Mariana), and a note naming another state's town. **Before treating a film as a jurisdiction's books, read one image's own heading** (bishopric, comarca, parish dedication). One call. The flip side: a misfiled film's personas sit in the wrong state's collection, so a search in the right state misses them.

## 2. Images API (GraphQL, bearer token required)

**Moved to `references/images-api-and-locating.md`.** Read it when you call the Images API or need to find one page by date inside a film.

## 3. Locating the page

**Moved to `references/images-api-and-locating.md`.** Read it when you call the Images API or need to find one page by date inside a film.

## 4. Reading the page — DeepZoom tiles

**Moved to `references/deepzoom-reading.md`.** Read it when the viewer's zoom is too low to read a page.

## 5. Before calling it a find — check the tree

In one run, two of five reported "finds" were **already attached** to the person. Check first:

```js
const j = await window.__get('/service/tree/tf/person/'+PID+'/entityref?version=2');
const refs = j.entityRefs.filter(x=>x.value.type==='SOURCE');   // value.uri = source id; attribution.changeMessage = reason
// per ref: GET /platform/sources/descriptions/<uri> (accept application/x-fs-v1+json + bearer) → titles, about (the ark), citations, notes
```

Match on both the `1:1:` persona and the `3:1:` image ark — a record can be attached either way.
Also compare a record's lists against the tree: the 1912 death list of eleven children exposed a
wife attached as her husband's sister and two duplicate daughters.

## 6. Attaching

**Indexed record → Source Linker:**
`/search/linker?pal=%2Fark%3A%2F61903%2F1%3A1%3A<PERSONA>&id=<PID>` → ATTACH on the record person →
tag checkboxes appear (Name, Sex, Birth…). ⛔ **Untick Name when the index misspells the person** (the
image is evidence; the index's spelling is not). Click the textarea, **type** the reason, click ATTACH.
The JS bridge sometimes fails on the linker page — drive it with `find` refs and real clicks.

**Image-only record → person's Sources tab → + ADD SOURCE → Add New Source.** Fields: Event Date
(pick the standardised suggestion) · Title (required, 255) · Web Page = the image ark URL · Citation
(1,000) · Notes = the transcription (10,000) · Reason (1,500) · vital-tag chips. **Click into each
field and type** — injected values can read back filled and save blank. The + ADD SOURCE menu often
needs a screenshot and a coordinate click: its items report as hidden to `find`.

Reasons: bilingual (EN + PT), quote the original language, say why it is this person and what you
deliberately did *not* tag. Keep under ~1,800 characters: longer reasons are accepted and silently
not saved.

**Verify every save** with the §5 calls: ref present, `about` = the right ark, reason length > 0,
tags as intended. A toast saying "Record attached" is not verification.

## 7. Traps

- ⛔ An agent's or OCR's transcription is a lead. A read of the 1912 death list turned "the late
  Francisco Lino" into what the page says: *"filhos da finada sua filha Francisca Lina Pereira"*.
- Index personas mislabel roles (a declarant son indexed as "Father", the widow as "Mother").
- Multi-item films: one DGS can hold several towns (Corleto Perticara deaths, then Genzano births).
- Group date metadata is approximate; first and last frames of a group are often locked.
- A `q.filmNumber` index search on a multi-item DGS returns every item.
- Session expired = 503 `text/html` or a redirect to `ident.familysearch.org`. Stop; never sign in for the person.

## 8. Worked examples

**Moved to `references/worked-examples.md`.** Read it when you want a full worked run from catalog to attach.
