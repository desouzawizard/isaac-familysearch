# isaac-familysearch

Eleven skills that teach Claude to do genealogy research on FamilySearch and its partner
archives, with a focus on Brazilian, Portuguese and Italian records. They cover which searches
actually work, what a zero result does and doesn't prove, how to read a handwritten register,
and which edits silently fail to save.

**New to this?** Start with [QUICKSTART.md](QUICKSTART.md).

## Install

- **claude.ai:** run `make zips`, then upload each file in `dist/` at
  **Customize → Skills → + → Upload a skill**. Turn on code execution first.
- **Claude Code:** `cp -r skills/* ~/.claude/skills/`

You'll need a free FamilySearch account, signed in, in a browser Claude can drive.
More detail, including the API and what works outside Brazil, is in [docs/INSTALL.md](docs/INSTALL.md).

## Which skill for which job

| When you want to… | Skill |
|---|---|
| Navigate or edit the Family Tree, or check Record Hints | `familysearch-tree-and-hints` |
| Prove a search really found nothing, or find two names together | `familysearch-fulltext-sweep` |
| Find a record that no search reaches | `familysearch-catalog-and-images` |
| Pull tree data, check for duplicates, look up historical places | `familysearch-platform-api-reads` |
| Work on hundreds of profiles at once | `familysearch-bulk-maintenance` |
| Research a Brazilian ancestor, including enslaved and freed people | `brazilian-genealogy-search` |
| Find an obituary or newspaper mention | `newspaperarchive-search` |
| Search published genealogies, books and cemeteries | `familysearch-compiled-sources` |
| Check Ancestry, MyHeritage, Geneanet and others for free | `genealogy-partner-sites` |
| Review research that has stalled | `genealogy-research-audit` |
| Request temple ordinances (Church members only) | `familysearch-ordinance-requests` |

## Hard rules

1. **Never detach to settle a dispute.** Add the second parent couple and a note instead.
2. **Never touch living people.**
3. **Read the image.** Indexes, hints and transcripts are leads, not evidence.
4. **A zero result means nothing** until a control search proves the records are searchable.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Run `make check` before every commit. It rejects
known-bad patterns and flags anything that looks like a living person's details.

Licensed under GPL-3.0.
