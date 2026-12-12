---
name: "familysearch-bulk-maintenance"
description: "Run long FamilySearch maintenance jobs from a signed-in tab without burning tokens: detached in-page loops for duplicate scans, hint review, vitals and missing-relative scans, merges with spouse/child follow-up, bulk life sketches and notes via file upload, and the self-audit that catches a bad batch. Use when work spans hundreds of profiles."
---

# Bulk maintenance on a FamilySearch tree, from a signed-in tab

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

For work across hundreds or thousands of profiles: duplicate scans, hint review, life
sketches, notes, merges. The pattern is to **move the loop into the page and keep only short
summaries in the conversation**. One check-in costs a few hundred tokens; the loop behind
it may have made a thousand requests.

Everything here runs **as the signed-in user**. Every merge, note and attachment is in
their change history under their name. Read `familysearch-platform-api-reads` for the
boundaries (never print the token; stop on 403/429; no bot-detection workarounds). This
skill adds writes, so it adds an audit duty.

## 1. The execution model

- **Helpers live in the site's localStorage.** Save your helper functions as one string
  (e.g. `localStorage.__fs_boot`) and restore them with `(0,eval)(localStorage.getItem('__fs_boot'))`.
  Navigation wipes `window`; localStorage survives. A new tab is one line away from ready.
- **Calls time out at ~45 s, so anything longer runs detached:**
  ```js
  window.__S={i:0,hits:[],err:0};
  window.__run=async()=>{while(__S.i<__L.length&&!window.__STOP){const p=__L[__S.i++];
    try{/* one unit of work for p */}catch(e){__S.err++}
    if(__S.i%40===0)try{localStorage.setItem('__S',JSON.stringify(__S))}catch(e){}
    await new Promise(r=>setTimeout(r,900))} __S.done=1};
  __run(); 'started'
  ```
  Then poll with a one-line summary: `'i '+__S.i+' hits '+__S.hits.length+' err '+__S.err`.
- **Cap every returned string** (~1,200 chars) and strip `? & =` — the bridge rejects them.
- **One loop per tab, ~1 request/s total.** Two agents at once plus a scan has hit HTTP 429.
  Pace each agent at ≥1.5–2 s when a scan is running.
- **Stop on 403/429** by setting a flag every loop checks. A 403 on an *image* descriptor is
  usually a restricted image (FamilySearch Center only), not throttling — log it and move on.
- **Empty JSON bodies** (`Unexpected end of JSON input`) are soft throttling: slow down.
- **A merged-away PID** returns the survivor or nothing; treat those as skips, not errors.
- Navigating the tab kills the loop. Do other browsing in a **second tab**.

## 2. Large text in without retyping it

Writing 140 bilingual life sketches through tool calls would cost the whole text twice.
Instead build a JSON file locally (`{"PID": "text"}`), then:
```js
const i=document.createElement('input');i.type='file';i.id='__fup';
i.setAttribute('aria-label','json upload');
i.style.cssText='position:fixed;top:0;left:0;width:120px;height:30px;opacity:0.01;z-index:2147483647';
document.body.appendChild(i);
i.onchange=async()=>{window.__UPJ=JSON.parse(await i.files[0].text())};
```
Find the input's ref, upload the file with the browser tool's file-upload action, then loop
over `__UPJ` in the page. ⚠ **Copy `__UPJ` before starting a long loop** — a second upload
replaces it mid-loop.

## 3. Duplicate scan

1. **Build the list.** `/service/tree/tree-data/r9/family-members/person/<PID>` returns
   parents, siblings, spouses and children in one call; collect non-living IDs.
2. **Scan.** `GET /platform/tree/persons/<PID>/matches` (accept `application/x-gedcomx-atom+json`):
   `204` = none, `200` = entries. Store `pid>matchId:score`.
3. **Evaluate each hit** with a one-line summary of both profiles: name, birth, death,
   parents, spouses, child count, **shared children** and **shared spouse PIDs**.

**Merge only on structure, not names:**

| Evidence | Merge? |
|---|---|
| Same spouse **PID** on both | Yes |
| A shared child | Yes |
| Same parents **and** same birth or death date | Yes |
| Identical unsourced stubs: same name, same death date, no relatives | Yes |
| Same name and year only | **No** |
| Same name, different spouses, no shared child | **No** (may be two people, or two marriages) |
| Born after the living cutoff (hard rule 2: the last 100 years) with no recorded death | **No** |

**After every merge, re-read the survivor's spouses and parents.** Copies of a family come
in sets: merging one copy of a man leaves him two wives, two fathers, a child twice. Merge
those in turn (same rules), and **stop when the chain reaches people who may be living**.

When the two copies disagree on a date or on parents, merge anyway if the evidence above
holds, keep both versions, and **leave a note** naming the conflict. Don't pick one.

Merge traps:
- `CANNOT_MERGE_ANY_ORDER_GENDER_MISMATCH` (it arrives in the `Warning` header): one copy has
  the wrong sex. Fix the sex on the copy whose name and role show the error, then merge.
- "Merge Not Recommended" and not-a-match flags are someone's decision. Respect them.

## 4. Hint review at scale

`/service/tree/tree-data/record-matches/<PID>/all` gives each person's open hints. For each
hint, fetch the persona and accept only if **all** hold:

1. Every token of the record person's name is in the tree name.
2. The name has at least one **uncommon** token (not Maria, José, João, Silva, Jesus…).
3. At least one other person on the record matches a tree relative on **given name plus an
   uncommon surname**.
4. The record's years fit the life.

⛔ **Fold the common-surname list the same way you fold names.** A folder that collapses
doubled letters turns *Ferreira* into *fereira*; if the stoplist still says *ferreira*, every
Ferreira counts as a rare surname. One couple with generic names (João Ferreira da Silva ×
Joaquina Maria de Jesus) collected 14 other couples' records from five states and
another country that way.

Non-principal hits (the person is a parent in a child's record) are fine when rule 3 holds:
those are the person's own appearances.

## 5. Vitals and missing relatives from attached records

For people missing a birth/death date, or missing a parent or spouse: read their attached
sources, fetch each persona, and use it only when **the attached persona is the principal**
and the name passes rule 1. Find the attached persona by its identifier, not by position:
```js
const me=(g.persons||[]).find(p=>JSON.stringify(p.identifiers||{}).includes(personaId));
```
A record title never tells you whether the person is the principal: a parent attached to a
child's birth has the parent's name in the title. Expect low yield on a tree that has
already been worked; that is the right outcome, not a bug.

Before creating anyone from such a record: read the image, tree-search, create, link, attach
the source, then run `/matches` on the new person (`204` = clean). Skip anyone born after
the living cutoff without a recorded death.

## 6. Bulk life sketches and notes

- Write sketches from the profile's own facts and records. Mark inferences ("probably").
  Never name or count living people. Claims of royal descent, nobility or ethnic origin
  from compiled sources or user notes: «a note on the profile says…, unverified».
- Post only when the LifeSketch is empty or a template you wrote; **never overwrite a
  hand-written sketch**.
- Notes are the fix for other people's errors: two people merged into one, records of
  namesakes, impossible dates. State the evidence, say «left for review, nothing changed»,
  and never detach to settle a disagreement.
- A helper agent can draft sketches and conflict lists read-only into a file; review it
  before posting. Agents flag their own doubts at the end — read that section first.

## 7. The audit duty

Automation scales mistakes. Both of these happened in real sessions:
- a record search matching relatives on first name only attached ~690 wrong records;
- the stoplist bug in §4 attached 26 wrong hints.

So:
- **Log every write** with PID, record ID and source-description ID, so you can undo it.
- **Re-check every automated batch** with a stricter test than the one that made it, and
  look at the outliers first: records from another state or country, generic names, one
  person collecting many hits.
- **Remove your own wrong attachments** with a reason that says it was your mistake:
  `DELETE /platform/tree/persons/<PID>/source-references/<refId>`, where `refId` comes from
  `GET /platform/tree/persons/<PID>/sources` (matched on `descriptionId`). This is for
  your own errors only; others' errors get a note.
- Tell the user the error count and what was removed.

## 8. AI Research Assistant suggestions

The home portal's «AI Research Assistant» cards come from
`GET /service/match/ade/hints/ready-hints`: each has `personId`, `header`,
`newRelationships[] {name, relationship}` and `sources[] {link, recordType}`. They are hints:
the index behind them can turn a **declarant into a father** or a **late wife into a mother**.
Read the image. «Ignore» is reversible from the person's Research Help panel.
