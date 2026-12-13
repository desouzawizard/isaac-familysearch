<!-- Part of the familysearch-tree-and-hints skill (Driving FamilySearch). Moved verbatim from SKILL.md. -->

## Pedigree and relationship data

**Any person's direct ancestry** — works on any FSID, not just your own:

```
/service/tree/tree-data/r9/portrait-pedigree/<FSID>?numGenerations=9&includeCountries=true&includeSources=true&includeCounts=true&treeId=PRIVATE&locale=en
```

9 generations is the maximum; 10 returns HTTP 422. Results are `j.ancestors[gen][i].parent1 / .parent2`. This returns **only direct ancestors** — never infer a sibling set from it.

⚠ The `includeRecordHints`, `includeResearchSuggestions` and `includeParentHints` flags on this endpoint are **ignored** — the response contains only `ancestors`, with no hint payload. Do not plan around them.

**But the person objects carry the drivers the hint system itself uses** — `sourceCount`, `skeleton`, `hasSiblings`, `hasNoChildrenFact`, `hasNoCoupleRelationshipsFact`, `dismissedSuggestions`. Build your own prioritised queue from these rather than trusting the platform's conclusions. **Source count is the key signal: a person with many sources and no parents is a documentation failure, not a records failure.**

**Relationship to a distant ancestor:** load the person page and click **VIEW RELATIONSHIP**. There is no working two-arbitrary-people URL — `/tree/find/relationship?person1=&person2=` redirects to search. Click **HIDE SPOUSES** before extracting; it halves the nodes and leaves a clean single column.

## ★ Driving the large tree view

- **Viewfinder — the minimap at bottom left.** It abstracts the whole tree to coloured dots with a rectangle marking the current viewport. **Left-click any point to re-centre there** — by far the fastest way to cross a wide tree. Click-and-drag on the canvas pans conventionally. The panel has its own × to dismiss it.
- **Collapse nodes** using the chevrons above and below each card. Prefer this to zooming out: past a certain zoom the cards stop being readable and you lose the badges entirely.
- **Options panel — the sliders icon in the top-right toolbar**, beside the view-type dropdown. It opens a right-hand drawer toggling what renders on cards: **Temple Ordinances** (Available / Needs Information / In Progress), **Record Hints**, **Research Suggestions**, **Data Problems**, **Portraits**, **Alternate Parents and Spouses**, Dark Mode, and PRINT.
- ★ **Turn off every badge you are not auditing.** A tree with all badges lit is unreadable; a single-badge pass is how a real pattern becomes visible.
- **Audit from the DOM rather than by eye.** The badges carry stable test ids — `[data-testid="record-hints-indicator"]` and `[data-testid="research-suggestions-indicator"]`. Collect them and walk up to the nearest element containing an FSID to get the whole visible tree's hint distribution in one pass.
