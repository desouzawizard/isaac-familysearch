<!-- Part of the brazilian-genealogy-search skill (Searching Brazilian records). Moved verbatim from SKILL.md. -->

## ★★ THE HEMEROTECA — the working recipe

The Hemeroteca Digital Brasileira (`memoria.bn.gov.br`) is the most under-used Brazilian corpus, and **it holds the full imperial Almanak run** — `Almanak Administrativo, Mercantil e Industrial do Rio de Janeiro, 1844–1885`, 61,370 pages. You do **not** need CRL, which renders blank to automation.

**It will not run a bare search. The missing step is the Locality tab.**

1. Open `memoria.bn.gov.br/hdb/periodico.aspx`
2. Click the **Locality** tab
3. Locality → type the state code (e.g. `RJ`) → select it from the list
4. Newspaper then auto-fills to **"Todos (N)"** and Period to **"Todos"** — that is the whole point
5. Type the phrase **in quotation marks** → **Search**

It then searches **millions of pages across thousands of titles** in one query — for RJ, 13,501,530 pages across 2,734 periodicals.

⚠ The entry form is built from Telerik RadComboBox widgets with no native `<select>`. Options populate only on a **real** click, never a programmatic one. Do steps 1–5 with coordinate clicks and screenshots.

### ★ After the first search, drive it by URL

The results page URL is parameterizable and reproducible. This is far more reliable than clicking, and it is how every subsequent query should be run:

```
memoria.bn.gov.br/DocReader/docmulti.aspx?bib=[cache]<TOKEN>.DocLstX&Pesq=<url-encoded query>
```

Navigate with a new `Pesq` and the same locality scope re-runs. The `[cache]` token is session-scoped and expires — re-derive it by running the Locality recipe once.

In-page alternative (survives until a full postback wipes your globals):

```js
const box = document.getElementById('PesquisarTxt');
const btn = document.querySelector('[id$=PesquisarBtn_input]');
Object.getOwnPropertyDescriptor(HTMLInputElement.prototype,'value').set.call(box, q);
box.dispatchEvent(new Event('input',{bubbles:true}));
box.dispatchEvent(new Event('change',{bubbles:true}));
btn.click();
```

Unlike the entry form, **the results page scripts fine** — read totals and rows from the DOM rather than from screenshots. Keep returned strings short; large HTML dumps come back as `[BLOCKED: Cookie/query string data]`.

### ⛔⛔ THE STALE-RENDER TRAP

**The grid keeps displaying the previous query's numbers while the new one runs, with no spinner.** A screenshot or DOM read taken ten seconds after Search will often show the *old* total, and it looks exactly like a real answer. In one session this produced four wrong findings, including two zeros that were really twos.

Worse: a missing `Matchs` label means *either* zero results *or* still loading. The two states are indistinguishable from the number alone.

**The readiness check — do this on every single query:**

1. Before searching, capture a fingerprint: the results `<tbody>` **element identity** plus the first few rows' text.
2. After searching, poll until that `<tbody>` **node has been replaced**. Telerik swaps the node on re-render, so this fires even when the new result is textually identical to the old — which a text-only fingerprint cannot detect.
3. Return READY/PENDING alongside every number, and **never quote a PENDING number**.
4. Re-poll rather than re-search; results usually land in 5–10 s but sometimes 25 s.

⚠ Do **not** put the polling loop inside an `await` in one scripting call — it holds the debugger channel open and times out at 45 s, sometimes after the searches have already run. **Fire the query in one call, sleep, read in a second call.**

### Multi-term queries AND at the page level

On the Hemeroteca, unquoted terms and multiple quoted phrases intersect. (⚠ FamilySearch full-text does the opposite — two quoted phrases are OR'd. Run the operator test per corpus: each term alone, then together.) Verified two ways: a nonsense second term zeroes the result, and a second term present on every hit page leaves the count unchanged. Useful for triage — but remember:

- **Stopwords are dropped** (`"de nação"` → *nação*, 1.3 M pages)
- **Hyphens split** (`"Barra-Mansa"` → 1.1 M pages)
- **Commas are ignored**, so `"Agueda de nação"` matches text printed *Agueda, de nação*
- The intersection is **page-level** on a broadsheet carrying hundreds of unrelated advertisements. It narrows; it does not link.

### Reading results

Results open in a NEW TAB, pre-sorted by match count, one row per periodical. The Options column's `+` opens a menu whose items sit at row_y **+14 / +40 / +65 / +91**:

- **Go to first page…** · **Go to first match…** · **Match list…** · **Library info…**

⚠ The menu needs **~4 seconds** to paint. Clicking the second item too early lands on a grid row and opens the wrong periodical. Always screenshot between the two clicks, and re-check row positions after any re-sort.

★ **Every row of the Matches list is clickable** and navigates to that exact page, yielding a durable URL:

```
DocReader.aspx?bib=<BIB>&pesq=<PHRASE>&pasta=ano%20<YYYY>\edicao%20<NNNNN>&pagfis=<N>
```

That is how to collect a precise citation for **every** match, not just the first — "Go to first match…" only ever gives you one.

★ **The Description filter box** above the grid filters the periodical list by title. Typing a town name is the fastest way to discover whether a **local** newspaper for that município exists in the corpus — a 56-page small-town weekly of the right years is a complete read, unlike a metropolitan daily.

⛔ **Since 3 October 2025 the Hemeroteca CAPTCHA-gates the page images.** Do not attempt the CAPTCHA, and do not look for a route around it. Collect the full citation — periodical, ano, edição, pagfis, bib — and hand the URL to the researcher to open and read.
