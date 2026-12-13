<!-- Part of the familysearch-catalog-and-images skill (Catalog → film → page → attach). Moved verbatim from SKILL.md. -->

## 2. Images API (GraphQL, bearer token required)

```js
// groups on a film
await window.__gql('{ search(searchInput:{imageGroupNumbers:["004000522"], page:1, pageSize:50}) { totalCount groups { id groupName childCount dateRange{fromTimestamp toTimestamp} metadata{title volume imageGroupNumber} coverages{recordType{name}} } } }');
// groups for a place AND everything under it — place is an Int (unquoted). A quoted id returns null.
// id lookup: GET /service/standards/place/ws-ui/places/request?text=<name>&pagesize=6&output=summary&partial=true&hideUnsearchable=true
// ⚠ totalCount comes back 0 on place searches — page until groups is empty.
await window.__gql('{ search(searchInput:{place:5730, startDate:"1870", endDate:"1895", page:1, pageSize:100}) { groups { id dateRange{fromTimestamp toTimestamp} metadata{title creator imageGroupNumber} coverages{place{fullName} recordType{name}} } } }');
// groups by keyword — for pseudo-places and single-word towns only (see Place traps)
await window.__gql('{ search(searchInput:{keyword:"Indianópolis", page:1, pageSize:100}) { totalCount groups { id childCount dateRange{fromTimestamp toTimestamp} metadata{title volume imageGroupNumber} coverages{recordType{name}} } } }');
// every image of a group, in viewer order (includes restricted frames)
await window.__gql('{ a: artifactChildren(groupIds:["M9SM-PLR"]){ imageApids } }');
// the viewer's Image Index for up to ~4 images per call (cap 200 personas)
await window.__gql('{ getPersonasByArtifact(artifactArks:["3:1:939J-R297-HK"], page:1, pageSize:200){ personas{ id personaData{ name isPrincipal } relations{ name relationType } } } }');
// ark → APID
await window.__gql('{ imageApid(imageArk:"3:1:3QS7-L943-36L") }');
```

Place traps: historical place ids are **separate buckets** (Genzano has three ids; query each). Some
parishes sit under a pseudo-place ("Diocese de Uberlândia") — a place search returns 0 while
`keyword:` finds 86 groups. **Fully locked films do not appear at all**, so a zero here is not "not
filmed" — check the catalog. `indexedChildCount` does not mean name-indexed.

⛔ **`keyword:` matches the words separately.** `"Mato Grosso"` returned São Miguel do **Mato**
(Portugal) and **Grosso** (Piedmont) and nothing from the state. Use `place:` for any multi-word name.

★ **To prove a state or town has no parish books:** page `place:<id>` to the end and tally
`coverages` by place and record type. Mato Grosso do Sul = 1,093 groups, all civil except two
1922–42 baptism books, 1990s religious marriages and three "Campo Grande" baptism books of
1777–1814. Check `metadata.creator` on any surprising hit: those three were Campo Grande, **Rio de
Janeiro**, filed under the wrong place.

A keyword index scan of whole groups is cheap: 1,184 personas across two 1876–1920 marriage books
in about a minute (4 images per call, 220 ms apart). Grep personas and their relations together.

★ **Whole-film surname harvest (the fallback when record search is down).** Tested 14 Nov 2026:
18 Genzano films (≈ 52,000 images) in ~50 min with three parallel workers found a 4×-great-grandmother's
death that record search never surfaced; the same routine cleared three Rio parishes 1751–1810 for one
marriage. Helpers (verified on three known arks):

```js
window.__tok=(document.cookie.match(/fssessionid=([^;]+)/)||[])[1];
window.__gql=async q=>(await fetch('/records/images/orchestration/',{method:'POST',headers:{'content-type':'application/json',authorization:'Bearer '+window.__tok,accept:'application/json'},body:JSON.stringify({query:q})})).json();
const A='M9S3Q7W4HCZ8D6XFNJVK2LGP5RTYB1',enc=n=>{n=+n;let s='';do{s=A[n%30]+s;n=Math.floor(n/30)}while(n>0);return s};
window.__apid2ark=ap=>{const p=ap.split('-'),a=enc(p[1]),b=enc(p[2]),c=enc(p[3]);const s=enc(a.length)+enc(b.length)+a+b+c;return '3:1:'+s.match(/.{1,4}/g).join('-')};
// reverse: { imageApid(imageArk:"3:1:…") }
// groups of a DGS: search(searchInput:{imageGroupNumbers:["007693271"],pageSize:100}){groups{id childCount metadata{title creator}}}
// groups of a parish: search(searchInput:{creator:"Igreja Católica. São José (Centro, Rio de Janeiro)",pageSize:100}){…}
```

Then per group: `artifactChildren(groupIds:[g]){imageApids}` → 2 arks per
`getPersonasByArtifact(artifactArks:[…],page:1,pageSize:200){personas{id artifactId personaData{name isPrincipal} relations{name relationType}}}`,
keep principals whose name or relations match a surname regex. Run it **detached**
(`(async()=>{…})()` writing into `window.__X`), three runners pulling from one queue with
`Promise.all`, and poll every ~35 s (≈ 230 images per 30 s per runner). ⛔ The browser bridge blocks
returned strings containing URL characters (`?`, `=`, `&`) — strip them before returning.
⚠ Group metadata lies: a group titled «1751–1765» ran to 1781; a parish's group was indexed under
another town. Sample persona dates at 5–6 points before trusting a range.

## 3. Locating the page

**A. Bracket with index dates (fastest).** ⛔ Pick the fact that matches the record type. Taking
the first dated fact returns **estimated birth years** on marriage books (a test returned 1860–1866
for pages written in 1884). Tested helpers:

```js
window.__evdate = async (personaId, typeRx) => {
  const r = await fetch('/platform/records/personas/'+personaId.replace('1:1:',''),
    {headers:{accept:'application/x-gedcomx-v1+json', authorization:'Bearer '+window.__tok}});
  if (!r.ok) return '';
  const g = await r.json(), fs = [];
  (g.persons||[]).forEach(p=>(p.facts||[]).forEach(f=>fs.push(f)));
  (g.relationships||[]).forEach(x=>(x.facts||[]).forEach(f=>fs.push(f)));
  const hit = fs.find(f => typeRx.test(String(f.type||'')) && f.date && f.date.original);
  return hit ? hit.date.original : '';
};
// one line per image: persona count, first and last principal's event date
window.__dates = async (groupId, from, to, typeRx) => {
  const ap = (await window.__gql('{ a: artifactChildren(groupIds:["'+groupId+'"]){ imageApids } }')).data.a[0].imageApids;
  const rows = [];
  for (let i=from-1; i<Math.min(to, ap.length); i++) {
    const ark = window.__apid2ark(ap[i]);
    const j = await window.__gql('{ getPersonasByArtifact(artifactArks:["'+ark+'"], page:1, pageSize:200){ personas{ id personaData{ isPrincipal } } } }');
    const ps = ((j&&j.data&&j.data.getPersonasByArtifact)||{}).personas||[], pr = ps.filter(x=>x.personaData.isPrincipal);
    const d1 = pr[0] ? await window.__evdate(pr[0].id, typeRx) : '';
    const d2 = pr.length>1 ? await window.__evdate(pr[pr.length-1].id, typeRx) : '';
    rows.push('i'+(i+1)+' n'+ps.length+' '+(d1||'-')+(d2&&d2!==d1?' .. '+d2:''));
    await new Promise(r=>setTimeout(r,200));
  }
  return rows;
};
// window.__dates('M9SM-PLR', 1, 20, /Marriage/i)   — /Baptism|Christening/i, /Death|Burial/i
```

Reading the output:
- Trust the **day-month sequence**, not the year digits (machine years: 1886 for 1881, 1800, 1000…).
- ★ **n0, n1, or a principal with a `null` name** = the page the indexer could not read. That is where
  an unfindable record most likely is — read it first.
- Then list every couple on the bracketing images with their dates (one call per image) before
  reading pixels — it tells you which half of which page to zoom.
- Books are not always one sequence: late registrations, a chapel section, or a section for enslaved
  people's marriages can sit at the end of the same group.

**B. Corner grids (when nothing is indexed).** Overlay the top-left 2×2 tiles of 8–12 images in one
screenshot, read the year headers, halve, repeat. Measured: 108 images → the right month in 4 probes +
3 grids.
