# Data policy

PermitPilot uses only official public sources. This file records what
each source's robots.txt and terms say, and the rules this project
follows. It is a good-faith summary, not a legal opinion.

## Sources and terms (checked 2026-12-14)

### migration.gv.at (BMASGPK / BMI)
- robots.txt: general rules under `User-agent: *` disallow only search,
  print, download and /temp/ URLs. A separate section opts out of text
  and data mining for named AI crawlers. This project's user agent is
  not listed, but the opt-out is treated as a clear signal: use is kept
  to a small, fixed list of pages, for retrieval with citation only.
  No model is trained on this content.
- Terms (Editorial page): articles are protected by copyright.
  Non-commercial reprint stating the source (BMASGPK/BMI) is permitted.
  Any other use requires prior written consent.
- Disclaimer: binding information is given only by the Public
  Employment Service (AMS) and the residence authorities.

### eur-lex.europa.eu (Publications Office of the EU)
- robots.txt: general rules under `User-agent: *`, with
  `Crawl-delay: 10`.
- Terms (Legal notice): unless otherwise specified, legal documents may
  be re-used (Decision 2011/833/EU). Editorial content and consolidated
  texts are licensed under CC BY 4.0: the source is acknowledged and
  changes are indicated (texts are split into chunks).
- Only the Official Journal version of EU law is authentic.

## Rules the fetcher must follow
1. Fetch only URLs listed in `data/sources.yaml`. No site-wide crawling.
2. Send an honest user agent: `PermitPilot-research-bot`. Never imitate
   a browser.
3. Wait at least 1 second between requests to the same site, or the
   site's `Crawl-delay` if longer.
4. Cache pages locally; fetch each page at most once per refresh.

## Rules for use
1. Raw pages (`data/raw/`) are not committed or redistributed.
2. Answers quote short passages and always link to the original page.
3. Source content is used for non-commercial purposes only. (The MIT
   licence covers this project's code, not the source texts.)
4. Answers are information from official sources, not legal advice.
5. User questions are not stored with any personal identifier.

## Removal requests
If a rights holder objects to any use, open an issue in this repository.
The source will be removed from `data/sources.yaml` and the index.