---
name: i18n-localization
description: "Use when introducing interface text or a locale, reviewing translations, implementing localisation, or validating hreflang and international SEO. Covers translation-key and interpolation-token verification, CLDR plural categories, ICU syntax, literal-string detection, pseudo-locale review and language-alternate validation."
---

Verify the translation system rather than translate text. Inspect files and generate a pseudo-locale; a translation service is never a substitute for a translator.

## Translation Files

Pair each destination locale file with the source file of the identical namespace and check:
- absent, vacant, or orphaned keys;
- interpolation tokens inserted, renamed, or eliminated relative to the source; a translator may relocate a token but never rename it;
- malformed message syntax (unbalanced ICU braces, malformed select and plural blocks);
- plural and select constructs without an `other` branch;
- an ICU `=0` branch replaced with a branch that can never apply;
- plural categories the destination locale requires and the file omits, per CLDR (Russian and Polish require `few` and `many`; Arabic requires six forms).

Apply CLDR plural categories for the destination locale; never copy the source locale's categories into a locale that requires others.

## Message Composition

- Never concatenate translated fragments; one message per sentence with named interpolation tokens, and positional indices where the argument order can vary.
- Derive currency from the data and pass the locale to every formatter; an interface locale must not determine a monetary or temporal format.

## Source Scan

Scan the source for literal interface text external to the translation function, literal text presented conditionally, concatenation with translated strings, and date, number, or currency formatting without a locale.

## Pseudo-Locale Review

Generate a pseudo-locale that accents, pads by anticipated translation expansion, and brackets every string whilst preserving interpolation tokens and message syntax. Traverse the interface in it: plain text indicates an untranslated string, a truncated bracket indicates a layout defect, and interleaved brackets indicate concatenation.

## International Search

For public multilingual or regional pages, consult [International Search](references/international-search.md). Validate equivalent-page mappings, supported hreflang codes, reciprocal annotations, canonical destinations and the optional language-selector default. Translation correctness and search discoverability require separate evidence.

## Discipline

Never machine-translate to satisfy a check: an absent translation uses the configured fallback, whereas an erroneous one may be published silently. Verify the fallback and record gaps for a translator instead.
