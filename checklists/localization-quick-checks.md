# Localization and internationalization quick checks

Reference notes on testing apps that serve multiple languages, regions or
formats. This is a reference document, not a record of a test run.

## Two different things

- Internationalization (i18n): whether the app CAN be localized - externalized
  strings, locale-aware dates/numbers, no hard-coded text.
- Localization (l10n): whether a specific locale is done well - translation
  quality, layout fit, correct formats.

Test them separately: an app can be fully translated and still break on
layout, or perfectly engineered with no translations at all.

## Quick checks that find most issues

1. **Pseudo-localization first.** If the app offers a pseudo-locale (or a
   browser extension provides one), use it before any real language. It
   pads strings ~40% and wraps them in brackets, which instantly reveals
   hard-coded text (stays in English) and truncation (padding gets cut).
2. **String expansion.** German and Finnish run ~30-40% longer than
   English. Switch locale and look for clipped buttons, wrapped headers,
   overlapping labels, and scrollbars that appeared.
3. **Dates and times.** Check short dates in en-US (12/02/2026) vs en-GB
   (02/12/2026): same digits, different days. Confirm the app uses the
   user locale, shows the timezone where it matters, and handles midnight
   boundaries.
4. **Numbers and currency.** 1,234.56 vs 1.234,56. Currency symbol
   placement ($1, 1€, 1 kr). Never trust a hard-coded "." decimal.
5. **Sorting.** Names with accented characters should sort per locale
   rules, not raw byte order. A list sorted A-Z that dumps "Zebra" before
   "apple" or loses accented entries is a finding.
6. **Input acceptance.** Can a user type a name with accents, a CJK name,
   an apostrophe, or an emoji into name fields and have it stored and
   redisplayed intact? Round-trip it: enter, save, reopen.
7. **Plural rules.** "1 item" / "2 items" breaks in many languages (Arabic
   has 6 plural forms, Russian 3). Look for code that just appends "s".
8. **Right-to-left.** If Arabic or Hebrew is supported, the whole layout
   mirrors: nav, icons with direction, progress indicators. Mixed-direction
   text (an English brand name inside Arabic) is where it usually breaks.
9. **Concatenated strings.** Sentences built as "You have " + n + "
   messages" often cannot be translated correctly because word order
   differs. Flag full sentences assembled from fragments.
10. **Images and icons with text.** Screenshots, banners and icons that
    contain words need localized versions too; check they swap.

## What to put in the report

- Locale, browser/OS language setting, and the exact string as displayed
  vs expected.
- Screenshot for layout issues - truncation is almost impossible to
  describe well in prose.
- For format bugs, give the raw value and how it rendered ("stored
  2026-12-02T14:00Z, displayed 02/12/2026 in an en-US locale").
- Distinguish "untranslated" (shows source language) from "mistranslated"
  (shows wrong target text); they go to different owners.

## Common root causes worth naming

- Hard-coded strings in code instead of resource files.
- String concatenation across translation boundaries.
- Fixed-width UI designed only for English.
- Server formats dates one way, client another (check API responses too).
- Translation files out of date after a feature change (new keys missing).
