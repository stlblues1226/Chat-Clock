# Changelog

## 1.9.4 (2026-12-16)

- Fix: pressing Enter with the cursor in the middle of a message inserted the timestamp at the cursor, splitting the message. The timestamp now goes at the end.
- A blank line now separates the end of the message from the timestamp.

## 1.9.3 — (2026-12-03)

- Fixed the stamp sometimes being added twice to a message on claude.ai. The
  fallback insert now runs only if the stamp is not already in the message
  box.

## 1.9.2 — (2026-11-25)

- No code changes. First version submitted for public listing on
  addons.mozilla.org.

## 1.9.1 — (2026-11-25)

- No code changes. Signed for self-distribution only; version number used up
  before the listing switch was found.

## 1.9.0 — (2026-11-19)

- New setting: 12-hour clock with AM/PM or the 24-hour clock.
- New setting: date format (numeric, short month, long month, day first, ISO),
  with the original automatic format kept as the default.
- Picking an item above the template box now adds a space around it, so
  items no longer run together.
- Removed the unused clock-chip code (also clears Mozilla's innerHTML warning).

## 1.8.0 — Chat Clock fork (2026-11-17)

- Forked from AI-Watch 1.0.26 and renamed Chat Clock.
- Fix: skipped timestamp on every other message.
- Date format MM/DD/YYYY; floating clock removed; plain-English settings;
  checkboxes removed so the text box decides what is sent.
- New icon; original logo, box art and welcome page removed.
- Added Firefox data-collection declaration ("none") and a fixed add-on ID.

## Original AI-Watch history (Alain Caviggia)

## 1.0.26 — 2026-07-22

- Fix: the em dash in the manifest description and in `BRAND.calibre` had
  been corrupted to the literal text "2014" (a `\u2014` escape that lost its
  backslash somewhere upstream). Both are now proper `—` characters,
  verified byte-for-byte in the built manifest.
- `BRAND.calibre` updated from `"1.0 — GM candidate"` to `"1.0 — GM"` now
  that this build has actually shipped.
- Added the missing extension icons (`icon-16/32/48/128.png`) to `public/`
  — present in the shipped store builds but absent from this source
  snapshot; restored from the audited release artifact.
- `package.json` and `wxt.config.ts` brought up to date: version `1.0.26`,
  store name `AI-Watch Clock`, display name `AI-Watch` (unchanged).
- README rewritten to drop the Step 0 / provisional-name framing now that
  the product has shipped.

## 1.0.23 — GM candidate

- Calibre 1.0 GM candidate. 46/46 tests, full adapter set (ChatGPT, Claude,
  Gemini, Mistral, Perplexity, Grok), three dial collections, i18n in 8
  languages, first-gift prompt, zero network requests.
