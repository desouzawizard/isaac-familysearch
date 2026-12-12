# Installing and using the skills

The short version is in the [README](../README.md). This page has the details.

## What a skill is

A folder with a `SKILL.md` inside. The file has YAML frontmatter (`name` and
`description`) and then markdown instructions. Claude reads the descriptions of every
enabled skill cheaply, and loads the full instructions only when a task matches — so
having all eleven on costs almost nothing until one is needed.

## How to install them

**claude.ai (web, desktop, mobile)** — skills upload one at a time, as ZIPs.

1. Turn on **Create and edit files** (code execution) in **Settings → Capabilities**.
   Skills run in the sandbox and will not appear without it.
2. Zip a single skill folder so `SKILL.md` sits at the top level inside it:
   ```bash
   cd skills && zip -r familysearch-tree-and-hints.zip familysearch-tree-and-hints
   ```
3. Go to **Customize → Skills**, click **+**, then **+ Create skill → Upload a skill**,
   and pick the ZIP.
4. Repeat per skill. Each then appears in the list with a toggle.

The folder name must match the `name` in the frontmatter, or the upload is rejected.

**Claude Code (terminal)** — filesystem, no upload:

```bash
cp -r skills/* ~/.claude/skills/              # available everywhere
# or, per project:
cp -r skills/* /path/to/project/.claude/skills/
```

**Cowork and cloud sessions** do *not* read `~/.claude/skills/`. They load whatever is
enabled on the claude.ai account, so a skill that only exists on a local disk will come
back "not found" in a scheduled task. Upload it to claude.ai for those.

**Claude API** — `POST /v1/skills`, then pass `{"type": "custom", "skill_id": "..."}` in
the request's `container.skills`. Max 8 skills per request, 8 MB per upload.

Skills do **not** sync between surfaces. claude.ai, the API and Claude Code are three
separate installs of the same folder.

## What they need to work

- **A signed-in FamilySearch session in the browser Claude is driving.** Most of these
  call `familysearch.org` endpoints from the page context. If the API starts returning
  503 with HTML, the session expired — sign in again. Claude will not enter credentials.
- **A browser Claude can drive** — Claude in Chrome, or the desktop app's built-in
  browser. These are not web-search skills; they operate the live site.
- **JavaScript execution on the page**, for the `fetch` and DOM-extraction recipes.
- `familysearch-ordinance-requests` additionally reserves temple ordinances on the
  account, which is a real action under FamilySearch's Reservation Policy. It asks for
  scope and consent before clicking anything.

## Two things that are gated, and one that goes stale

**Temple ordinances.** `familysearch-ordinance-requests` is only usable by members of The
Church of Jesus Christ of Latter-day Saints, through a FamilySearch account linked to
membership. For anyone else the Ordinances tab has nothing to reserve. The other eight
skills need nothing but a free FamilySearch account.

**Partner subscriptions.** FamilySearch's partners (Ancestry, MyHeritage, Findmypast and
the rest) are free *to subscribe to* only for Church members — the JOIN FOR FREE buttons
sit behind that gate. `genealogy-partner-sites` is built around this: its URL recipes work
on the partners' free public pages, which anyone can read, and it never signs up or signs
in. So the skill is useful to everybody; the free subscriptions are not.

**Measured coverage goes stale.** `familysearch-fulltext-sweep` carries coverage figures
measured in November 2026, and `familysearch-compiled-sources` a dated test log. Both are
dated on purpose. Treat them as a starting expectation, not a current fact — re-run the
control search rather than trusting a number that may be a year old.

## What generalizes beyond Brazil

| Skill | Portable? |
|---|---|
| `familysearch-tree-and-hints` | **Yes** — FamilySearch mechanics, hint triage, editing traps are the same everywhere |
| `familysearch-fulltext-sweep` | **Yes** — the API and its traps are global; the measured coverage figures are Brazil-specific |
| `familysearch-catalog-and-images` | **Yes** — catalog → film → page → attach works for any filmed archive |
| `familysearch-compiled-sources` | **Yes** — Digital Library, Genealogies and Cemeteries are global |
| `familysearch-platform-api-reads` | **Yes** — the `/platform` API is global; the jurisdiction example is Brazilian |
| `familysearch-bulk-maintenance` | **Yes** — the loop, merge and audit rules are global; the common-name stoplist is Portuguese |
| `genealogy-research-audit` | **Yes** — the nine checks are country-agnostic |
| `familysearch-ordinance-requests` | **Yes**, within the membership gate above |
| `newspaperarchive-search` | **Mostly** — the URL grammar is general; NewspaperArchive's own holdings are strongest for the US |
| `genealogy-partner-sites` | **Partly** — recipes are general, the measured coverage is Brazil, Portugal and Italy |
| `brazilian-genealogy-search` | **No** — Brazilian corpora, record formulas and naming culture throughout |

Researching somewhere else? The first seven transfer unchanged. Replace
`brazilian-genealogy-search` with the equivalent knowledge for your own archives, and
keep its structure: a control word per record type, a spelling ladder, and where filiation
lives in that country's records.


