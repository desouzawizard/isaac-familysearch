<!-- Part of the familysearch-fulltext-sweep skill (FamilySearch full-text: API sweeps). Moved verbatim from SKILL.md. -->

## Coverage outside Rio de Janeiro (measured Nov 2026)

Control words per place facet (`baptizei` / `baptisei` / `matrimonio` / `falleceu`). Check these before
reading any zero as absence.

| Region | Full-text reach | Watch for |
|---|---|---|
| MG, Triângulo (Uberaba, Uberlândia, Indianópolis, Monte Alegre, Sacramento, Araguari) | good from c.1865; patchy before | Uberlândia's "Bapt 1855–70" is a **slave register**; Indianópolis has only 1823–34 and 1836–44 before 1868 |
| MG, Itabirito / Moeda / Belo Vale | 1700s thin or **0** | Itabirito's 18th-c. baptisms start in 1795 |
| SP, Cajuru | baptisms 1856–1919 | |
| SP, Mococa | **nothing before 1929** (civil 1929–54) | |
| MS (whole state) | ⛔ **19th c. dark**: `baptizei` 0; Campo Grande = civil 1979–2015 only | see below: it IS indexed |
| Basilicata | Genzano Tribunale 1866–1910 ≈12k docs; Oppido's State Archive registers OCR'd, Genzano's **not** | facet stops at the province |
| Portugal | heavy, every district | 1700s name hits are dominated by Braga/Lisbon worthiness and blood-purity files |

★★ **Dark in full text ≠ unsearchable.** A place can be dark here and fully **indexed**: MS civil
registration 1875–2019 is in `/service/search/hr/v2/personas` (`q.deathLikePlace`, parents'
names). One indexed search for a wife's own death settled a disputed parentage that full text could
never reach. **Run the indexed search before calling a place dark.**

```js
// indexed search: same-origin, bearer = the fssessionid cookie; count=100, page with offset
const r = await fetch('/service/search/hr/v2/personas?count=100&offset=0'
  + '&q.givenName=Maria%20Custodia&q.surname=Oliveira'
  + '&q.deathLikePlace=Mato%20Grosso%20do%20Sul%2C%20Brasil&q.deathLikeDate.from=1904&q.deathLikeDate.to=1960',
  {headers:{accept:'application/json', authorization:'Bearer '+tok}}).then(r=>r.json());
// r.entries[].id = persona id; .content.gedcomx = persons (one has principal:true), facts, relationships
// also: q.fatherGivenName/q.fatherSurname/q.motherGivenName/q.motherSurname, q.spouseGivenName/q.spouseSurname
// full record + image ark: GET /platform/records/personas/<id>  (accept application/x-gedcomx-v1+json)
```

- ⛔ **`results` is fuzzy and huge** (27,000 for one couple). Filter client-side: keep entries whose
  **principal** name matches, and whose first place matches the jurisdiction.
- ★ **Search each spouse's own death by name**, not only the children's records. Children's records
  repeat the parents' names; only a person's own death or marriage names *their* parents.
- An indexed age can be badly wrong (a woman married c.1881 was indexed "born 1883" from an age of 69
  given by a non-relative). Test identity on the parents, the place and the marital status instead.

⚠ `content.title` carries the **film's start year**, not the event's. OCR misreads years
(1872 → "1892", 1864 → "1862"), so take the date from the image.

## Triage without opening the viewer

`textDocument` is the whole page, so most candidates can be killed or kept from the search result
alone: check the date against the person's known life span, the jurisdiction against where they
lived, and the named relatives against the known family. ★ **Filiation is often the fastest
discriminator** — someone foreign-born appears with *parents unknown*, so a namesake with named
parents is excluded on sight.

Open the image only for a candidate that survives all three. **Record each rejection with its
reason**, so the next session doesn't re-open it.
