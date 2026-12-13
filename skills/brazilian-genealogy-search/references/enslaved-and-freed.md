<!-- Part of the brazilian-genealogy-search skill (Searching Brazilian records). Moved verbatim from SKILL.md. -->

## Records of enslaved and freed people

**Parishes kept SEPARATE books for enslaved people.** A clerk searching only the free-people's register will correctly report "no entry." Any request for a pre-1871 baptism must name these explicitly:

- `Batismos de filhos livres de escravos` / `Óbitos de filhos livres de escravos` (Free Womb Law, 1871–1888)
- `Batismos de escravos` / `Óbitos de escravos`
- `Batismos de ingênuos`, `Livro de matrícula de escravos`, `Cartas de alforria`, `Livro de notas`

In these books the mother has **one given name and no surname**; the second name on the entry is the **ENSLAVER**, not the father.

**The documentary chain to origin:**

> baptism names the enslaver → **1872 matrícula (indexed BY OWNER, unusable without that name)** → the owner's **inventário** (lists people as property, with ages and family groupings) → **cartas de alforria** → Lei dos Sexagenários (1885)

⚠ In **1890** the republic ordered slavery archives destroyed ("queima dos arquivos"). **Church books survived because they belonged to the Church.** That is why the parish is the priority.

### ★ Getting the enslaver's name when you don't have one

This is usually the blocking step, and the **Almanak solves it**. Its municipal sections carry a heading such as **`Fazendeiros de Café`** — in a slaveholding region, effectively the list of the town's slaveholders, forty to fifty names. That converts "indexed by owner, so unusable" into a finite candidate list to put against the 1872 matrícula and the comarca inventários.

A man's **disappearance** from successive Almanak years brackets his death, which dates an inventário request. Confirm the bracket with the full-name search, not the short name.

### ★★ The nação, and the phrase ladder that reaches it

Parish registers record the ***nação*** — angola, benguela/benguella, congo, cabinda, cassange, gege, monjolo, rebolo, moçambique, mina, nagô, quilimane, inhambane. For a descendant of an enslaved African this single word is usually the highest-value datum obtainable.

If the parish books are lost or unfilmed, **newspapers are an independent channel to the same fact**:

- **Anúncios de escravos fugidos** — standard form: *"fugiu a escrava [name], de nação [x], de propriedade de [owner], no município de [y]"*. Name, nação, owner and place in one sentence. The **Jornal do Commercio** and the **Correio Mercantil** were the main venues.
- **Listas do Fundo de Emancipação** — published by município: name, age, **nação**, owner.

**Do not search `"de nação"` on its own.** Stopwords are dropped, so it degrades to *nação* and returns over a million pages. Climb this ladder instead, one rung per query, recording the count at every rung:

| Rung | Query | What it gives |
|---|---|---|
| 1 | `"<Name>"` | the aperture, and the control that proves the corpus is live |
| 2 | `"escrava <Name>"` | the advertisements — usually a two-figure number |
| 3 | ★ `"<Name> de nação"` | **the nação sentence itself, at phrase level** |
| 4 | ★★ `"<Name> de nação <nation>"` | the nação, named, in print |
| 5 | `"<Name> de nação" <município>` / `<owner surname>` | the tie to a place or a family |

Rungs 3 and 4 are exact phrases, so a hit is a **sentence**, not a page-level coincidence — that is the whole value of the ladder. Rung 5 is a page-level AND on a broadsheet full of classifieds and proves far less; say so when reporting it.

Work rung 4 by running every nação in turn, in both spellings. A single hit dates and locates an advertisement stating an African origin.

⚠ Rungs 2 and 3 often return **disjoint sets** — different advertisements, probably different people with the same name. Check whether any edition appears in both before treating them as one person. A name match is not an identification: ask what would raise it to one (the município, the owner's surname, an age) and test for that explicitly.

**Extending the sentence when the image is gated.** You can still reconstruct wording by extending the phrase one word at a time (`"<Name> de nação <nation> de propriedade de"`) and watching where it drops to zero. Commas are ignored by the index, so punctuation does not break a phrase; a wrong word does. The owner's name is usually four or five words past the nação.
