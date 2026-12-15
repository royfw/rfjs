---
"@rfjs/data-filter": minor
"@rfjs/form-builder": patch
---

data-filter: coerce values like the legacy SQL dialect (`#>>` text, then cast by `dataType`) so `eq` and `neq` are complements (#318).

- `string` compares the text form: `{ n: 1 }` `eq "1"` is true and `neq "1"` is now false (both used to be true).
- `numeric` throws `[data-filter] cannot cast … to numeric` on text PG's `::numeric` refuses (`""`, `"abc"`, `"0x10"`, `"true"`). `""` used to be read as `0`; `"abc"` used to match nothing silently.
- `boolean` accepts only what `::boolean` accepts (real booleans, `true/false/t/f/yes/no/y/n/on/off/1/0`, trimmed, any case) and throws on anything else. `"否"` used to read as `true`.
- `isnull`/`isnotnull` never cast, so they never throw. Missing/`null` field behavior is unchanged.

**Breaking for callers:** `matchQuery` and friends can now throw on rows whose values cannot be cast. Catch it where a row may hold dirty data.

form-builder: `evaluateConditional` returns `false` (field hidden) instead of throwing when a rule cannot be evaluated, e.g. a numeric rule over a cleared Number input (`""`), so the form never crashes during render.
