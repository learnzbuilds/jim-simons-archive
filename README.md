# Jim Simons Archive

- [Stories and personal accounts](09-stories-and-personal-accounts/README.md): 36 sourced episodes with verification status.

A structured Markdown archive of public material by and about **James Harris "Jim" Simons** (1938–2024): mathematician (Chern–Simons invariants), founder of Renaissance Technologies, and philanthropist (Simons Foundation, Math for America). Modeled on [warren-buffett-archive](https://github.com/dmarlin-umich/warren-buffett-archive).

## Honest scope

This is **mostly an index, not a text archive.** Simons gave few public documents, and most of what exists is copyrighted video or paywalled. Full text is included only where it is freely and legitimately reusable; everything else is a short summary with a verified link and at most one short quote.

## Statistics

- **Total entries:** 33
- **Full-text entries:** 3 (57,353 words): TED2015 interview transcript (CC BY-NC-ND 4.0), Simons's 2010 House testimony, and the 2014 U.S. Senate staff report on basket options (U.S. government work)
- **Index-only entries:** 30 (title, date, source URL, summary, optional short quote)
- **Verification:** every `source_url` was fetched with `curl` and returned HTTP 200 on 2026-12-04 (see `CATALOG.json`). Nothing was added from memory.

## Directory structure

| Directory | Description | Span | Entries | Full text | Index only |
| --- | --- | --- | ---: | ---: | ---: |
| [`01-interviews/`](01-interviews/) | Interviews and on-stage conversations with Simons | 2011–2015 | 4 | 1 | 3 |
| [`02-talks-and-testimony/`](02-talks-and-testimony/) | Public talks and congressional testimony | 2010–2010 | 2 | 1 | 1 |
| [`03-mathematics-papers/`](03-mathematics-papers/) | Index of Simons's research papers and reference works on Chern-Simons theory | 1971–2018 | 10 | 0 | 10 |
| [`04-renaissance-technologies/`](04-renaissance-technologies/) | Firm site, government records and public reference material on Renaissance and the Medallion fund | 2014–2014 | 6 | 1 | 5 |
| [`05-personal-stories/`](05-personal-stories/) | Biographical accounts, career milestones and philanthropy announcements | 1967–2024 | 4 | 0 | 4 |
| [`06-recommended-books/`](06-recommended-books/) | Books about Simons and Renaissance; no book text | 2019–2019 | 2 | 0 | 2 |
| [`07-profiles/`](07-profiles/) | Profiles, obituaries and reference biographies | 2024–2025 | 5 | 0 | 5 |

Spans exclude "retrieved"-dated reference pages. Browse everything in [`CATALOG.md`](CATALOG.md); machine-readable in [`CATALOG.json`](CATALOG.json).

## Frontmatter schema

```yaml
---
title: "..."
author: "..."
date: "YYYY-MM-DD"   # sometimes "YYYY-MM" or "YYYY" when only that precision is known
year: YYYY
category: "interview | testimony | math-paper | government-report | obituary | ..."
source: "Publisher or archive"
source_url: "https://..."
word_count: 123
access: "full-text | index"      # extension
date_type: "published | recorded | retrieved"   # extension; "retrieved" = live web page, date is access date
---
```

For index entries `word_count` counts the words in the summary file, not the source.

## Known gaps (please read)

- **No MIT, Stony Brook, Numberphile full-length or Simons Foundation talk videos are indexed.** Those live on YouTube/MIT video, and YouTube could not be reached from the build environment, so the URLs could not be verified. The 2010 MIT talk ("Mathematics, Common Sense, and Good Luck"), the 2014 ICM talk, the 2015 NAS talk, the 2009 Stony Brook Masters Series conversation and the one-hour Numberphile interview are referenced only in prose here and on the Simons Foundation page.
- **Blocked by bot protection (HTTP 403, so not verified and omitted):** the New York Times obituary, Bloomberg's 2016 Medallion feature, the AIP oral-history interview with Simons, AMS pages, the IAS pages, and SEC EDGAR pages (Renaissance 13F filings).
- **No Chern–Simons full text:** the 1974 *Annals* paper is paywalled; the 1971 PNAS paper is free at PMC but is indexed rather than copied.
- **Few primary Renaissance documents:** the firm publishes almost nothing; the Senate report is an adversarial government account.
- **Recommended books:** only one verified book about Simons. This archive found no verified list of books Simons himself recommended, so none is invented.
- **Medallion return figures** quoted in entries come from press reports of private, unaudited data.
- The 1967 letter is an image-only scan; its text was not extracted.
- Wikipedia entries are links only, dated by retrieval.

## Usage

```bash
rg -i "basket option" 04-renaissance-technologies/
python3 -c "import json;print(json.load(open('CATALOG.json'))['total_entries'])"
```

## Licensing

Repository structure and summaries: MIT-style, free to reuse. Included full texts keep their original terms: TED transcript © TED under CC BY-NC-ND 4.0 (non-commercial use, attribution to TED, no derivatives); Senate report is a U.S. government work; House testimony was published by the committee. Linked sources belong to their owners.
