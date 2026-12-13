<!-- Part of the brazilian-genealogy-search skill (Searching Brazilian records). Moved verbatim from SKILL.md. -->

## Searching inside a scanned volume (archive.org)

★ **Use the search-inside API, not the book reader and not a djvu.txt grep.** Three small calls, nothing truncates:

1. `https://archive.org/metadata/<identifier>` → `server`, `dir`, and the file stem.
2. `https://<server>/fulltext/inside.php?item_id=<identifier>&doc=<stem>&path=<dir>&q=%22<phrase>%22` → JSON, one page number and snippet per match.
3. `https://<server>/BookReader/BookReaderGetTextWrapper.php?path=<dir>/<stem>_djvu.xml&page=<n>&mode=djvu_xml` → the full text of that scan page.

⚠ Take the server from step 1 — a guessed one returns ROBOTS_DISALLOWED. ⚠ The scan page index is not the printed page number (front matter offsets it); find pages by searching a heading string. Run the surname alone first as the OCR control.

**Fallback — grepping the whole text file:** load `archive.org/download/<identifier>/<FILE>_djvu.txt` and regex it.

⚠⚠ **The file STREAMS. A partial load produces false zeros.** The same volume has read 31K, then 127K, then 720K, then 3.95M characters on successive reads of one page. Before trusting any count:

1. Poll the length until it stops growing
2. Sanity-check a marker you know is there — a full provincial Almanak has **dozens** of `Officiaes de Justi` matches, not five
3. Confirm the volume is the complete edition, not a partial or index-only file

⚠⚠ **archive.org's full-text SEARCH is not the same corpus as the items' djvu.txt files.** A phrase can return **0 results** via `&sin=TXT` while being demonstrably printed in a volume archive.org hosts. **A `sin=TXT` zero is not a trustworthy negative** — grep the file to confirm.
