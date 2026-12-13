---
name: "familysearch-tree-and-hints"
description: "Navigate, search and edit the FamilySearch Family Tree, drive the large-tree view (viewfinder, Options badges), and triage auto-generated Record Hints and Research Suggestions without trusting them. Use whenever working in the FamilySearch Family Tree."
---

# Driving FamilySearch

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

## URL patterns that work

```
Person:       /en/tree/person/details/<FSID>
About tab:    /en/tree/person/about/<FSID>
Sources:      /en/tree/person/sources/<FSID>
Change log:   /en/tree/person/changelog/<FSID>
Fan chart:    /en/tree/pedigree/fanchart/<FSID>
Portrait tree:/en/tree/pedigree/portrait/<FSID>
Indexed rec:  /ark:/61903/<ark>              e.g. 1:1:79FP-PYN2
Image:        /ark:/61903/<ark>?view=fullText  e.g. 3:1:S3HY-D1SD-HS
Catalogue:    /en/search/catalog/results?q.place=Brasil,+<State>,+<City>
Full-text:    /en/search/full-text/results?count=50&q.text=%22PHRASE%22
              scope to one film with &q.groupName=<DGS>
Indexed:      /en/search/record/results?count=50&q.surname=X&q.anyPlace=Y
Tree search:  /en/search/tree/results?q.givenName=X&q.surname=Y
```

**Full-text filters that matter:** `q.anyPlace` (⚠ NOT `q.place`, which silently fails), `q.anyDate.from` / `.to` (the biggest noise-cutter), and a record-type facet. To find a `recordTypeId`, open the Record Type panel, tick a box, apply, and read the value off the URL.

⚠ `q.anyPlace` does **not** constrain full-text search — it only filters indexed records.

⚠ The **Place filter on full-text must be set through the sidebar** (Place → continent → country → state → APPLY); a hand-built `f.recordCountry=` parameter breaks the page. Reuse the resulting URL and swap `q.text`. **Always apply the place filter before reading results** — an unfiltered surname search is frequently dominated by a different country.

## Reading pages reliably

Pages are React and slow. **Wait 9–10 seconds after navigating, then again before reading.** Prefer extracting text over screenshots:

```js
const t = document.body.innerText.split('\n').map(s=>s.trim()).filter(Boolean);
```

⚠ Script execution may return **`[BLOCKED: Cookie/query string data]`** on large dumps **or on any output containing `?`, `&` or `=`**. Store results in a `window.__VAR` first, read them back in **slices of 4–10 rows**, and strip those three characters from anything you print.

## Pedigree and relationship data

**Moved to `references/tree-navigation.md`.** Read it when you need pedigree or relationship data, or are driving the large tree view (viewfinder, Options badges).

## ★ Driving the large tree view

**Moved to `references/tree-navigation.md`.** Read it when you need pedigree or relationship data, or are driving the large tree view (viewfinder, Options badges).

## ★★ Record Hints and Research Suggestions — triage, not truth

**Moved to `references/hints-triage.md`.** Read it before you triage, accept or reject any Record Hint, Research Suggestion or AI Research Assistant card.

## Reading a handwritten image

**Moved to `references/reading-images.md`.** Read it before you read or transcribe any handwritten image, and before you build on a clause or a registry district.

## ★ Editing traps — each of these has silently lost a save

| Trap | What happens | Fix |
|---|---|---|
| `document.execCommand('insertText')` | Doesn't fire React's onChange, so SAVE fires on an empty field | Type real keystrokes, or use the native setter + `dispatchEvent(new Event('input',{bubbles:true}))` |
| **Date field in the vitals dialog** | Ignores a programmatic value set — field looks right, SAVE is enabled, nothing saves | Type as real keystrokes, then click the standardised-date suggestion |
| **Triple-click on the place field** | Appends instead of selecting, giving "BrasilSanto Amaro…" | `Ctrl+A` inside the field, then type, then click the standardised place |
| **Create Source dialog** | A native-setter fill is discarded by a React re-render — Date/Title/Citation hold but URL, Notes and Reason silently blank, **while the DOM still reads them back as filled** | Real keystrokes only. **Screenshot the dialog before saving**, don't just read `.value` |
| **ADD EVENT menu** | Lists Military Service directly above Occupation | Select by exact name and confirm the dialog title before typing |
| **Cached coordinates** | The window resizes mid-session; clicks land on nothing | Open dialogs by `aria-label`, never by coordinate. Screenshot first |
| **Field order differs between dialogs** | The Death editor puts the date where the Birth editor puts the place — typing "about 1849" into Birthplace looks like it worked | Screenshot and re-measure for **each** dialog. Never reuse a sibling dialog's coordinates |
| **A growing textarea pushes everything below it down** | You fill Citation, then click where Notes *was*, and type into the wrong box | **Fill long fields bottom-to-top** — reason, then notes, then citation, then title. Fields above a growing one never move |
| **Selecting a standardised suggestion reflows the dialog** | The next click lands a row off | Re-screenshot after every dropdown selection, before the next click |
| **An `async` IIFE in `javascript_exec` returns `{}`** | You get an empty object and conclude the endpoint is dead | The tool returns the **last expression** and supports top-level `await`. Write `const x = await f(); x` — never wrap it in `(async()=>{...})()` |
| **Source Box** | Hangs under load (41+ items) | Use ADD SOURCE → **Add New Source** and build the citation directly |
| **Changing a few words in a long reason** | Retyping 1,600 characters to fix two | Select the span from script, then type over it with real keystrokes: `ta.focus(); ta.setSelectionRange(i, i+len)` → `type`. React sees the keystrokes, SAVE enables, the rest is untouched |
| **Source Linker reason box** | Arrives pre-filled with the previous attach's reason | `Ctrl+A` before typing the next one |
| **Add Parent → By ID → Select Couple** | Attaches both parents at once and asks for no reason | Open the relationship's pencil afterwards → ADD REASON |
| **Place typed with a historical state** | "Campo Grande, Mato Grosso" standardised to a hamlet 700 km away in today's Mato Grosso | Type the present-day jurisdiction, keep your own display text (first dropdown row), and **read the standardised line under the field** before saving |

Open a dialog safely, and **verify you got the right one before typing**:

```js
const b = [...document.querySelectorAll('button')]
  .find(x => /Edit Birth|Add Birth/i.test(x.getAttribute('aria-label') || x.innerText || ''));
b.click();
const dlg = [...document.querySelectorAll('[role=dialog]')].find(d => /^Birth/.test(d.innerText));
```

### ⛔ Source Linker and creating people — each of these made a duplicate or a wrong attach

- **Open the Linker with the PID that matches the persona in `pal=`.** Before ATTACH, read the
  left and right names on the compare panel. Opened with a parent's PID, the Linker pairs the
  record's principal with the wrong tree person, and the prefilled reason makes it look ready.
  Clear and retype the reason for every person.
- **Is it already attached?** Compare the persona's `3:1:` image arks
  (`/platform/records/personas/<id>`) with the `about` of every source the person already has.
  A match means the record is already there as an image source; skip the hint.
- **Before creating anyone from a record**, open the Linker for one persona. *"This source is
  attached to someone else in Family Tree"* means the family exists, often under the index's
  spelling. A name search misses it when the index garbled the name; this check does not.
- **The Linker's ADD runs no duplicate search.** Create people through Add Child / Add Spouse,
  which shows Possible Matches, then attach with the Linker. That check also misses one-letter
  variants, so when the record names a spouse, check the spouse (or the couple) first. Then run
  `/platform/tree/persons/<new PID>/matches` (204 = clean).
- **Click ATTACH with a real click.** A JS `.click()` has saved the attach with an empty reason
  because React had not committed the typed text. Verify the reason's length by API afterwards.

## Standards of proof and workflow

- **Always fill `Reason This Information Is Correct`** with the original-language quotation and the ark. This is the whole standard of proof — a fact without it is an assertion.
- **Standardise dates and places**: type the value, wait ~4 seconds, click the dropdown suggestion. A green *Standardised Date* or a place pin confirms it.
- **Attach a source, reliable route:** ADD SOURCE → Add New Source → Date, Title, URL (`https://www.familysearch.org/ark:/61903/<ark>`), Citation, Notes (full transcription), Reason → tick fact tags → SAVE.
- **Tag a source to a fact:** open the fact's edit dialog → TAG SOURCES → click the row → TAG TO <FACT> → CLOSE. Scope any query *inside* the tag dialog.
- **Brief Life History:** scroll to the bottom → ADD BRIEF LIFE HISTORY → tick *Publish to the about page* → history in box 1, sources in box 2 → SAVE.
- **Always verify after saving** by re-reading the fact list, or `fullLifespan` from `/service/tree/tree-data/v8/person/<id>/summary`. Never assume a save landed.
- **When attaching an unproven candidate**, say so in the record: use an alternate name plus a reason stating the identification is not confirmed, and **do not apply a Vital Tag** — tagging asserts that the record evidences the person's name.

## Before you add anything

**Check the family list first.** On a well-worked couple, the children you are about to add usually already exist — other researchers got there before you. Announcing four additions and finding all four present is a routine and avoidable embarrassment.

**Check the change log** to find who else works this family — that is also the reliable way to identify a contributor you want to contact, far better than a name search in the user directory, which returns unrelated accounts sharing a first name.

And when a source is attached to the wrong person, prefer **leaving a note explaining the evidence** over detaching it. Moving another contributor's work on a heavily-sourced profile should be their decision, not yours.