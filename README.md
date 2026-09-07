# NaturalizeNow — Legal Documents & Content Feed

Public documents and live content for **NaturalizeNow**, the U.S. naturalization
study guide for iOS.

App Store: [NaturalizeNow](https://apps.apple.com/us/app/naturalizenow/id6779288586)

---

## Legal

- [Privacy Policy](privacy-policy.md)
- [Terms of Use](terms-of-use.md)

The app links to both from its launch screen, its About section, and
Settings → Privacy Overview. Those links resolve to this repo, so **renaming it
or moving these files breaks them in shipped builds.** The app builds every one
of these URLs from a single `LegalLinks` type, and its release audit
(`scripts/check-links.sh`) fails if any becomes unreachable or starts serving
the wrong page.

## Content feed

[`content/civics-overrides.json`](content/civics-overrides.json) is fetched
anonymously by the app at launch. It lets answers that change between App Store
releases stay correct without shipping an update.

| Field | Meaning |
|---|---|
| `schemaVersion` | Must be 1, 2 or 3. The app rejects anything else and keeps its bundled answers. |
| `updated` | ISO date, informational — surfaced in the app's debug diagnostics. |
| `overrides[]` | `test` (`"2008"` / `"2025"`), `id`, `primaryAnswer`, `acceptedAnswers[]`, `translations{}`. |
| `fees` | Optional (schema 3+). N-400 filing fee figures. |

### Rules for editing the feed

1. **Only nationally-variable questions may be overridden.** The app validates
   each `id` against `CivicsQuestion.variableAnswerIDs2008` / `2025` and drops
   anything else. Current coverage is the four national officeholder questions
   per bank:
   - 2008 test — 28 (President), 29 (Vice President), 40 (Chief Justice), 47 (Speaker)
   - 2025 test — 38 (President), 39 (Vice President), 57 (Chief Justice), 30 (Speaker)
2. **State-specific questions are deliberately absent.** 2008 Q20/Q23/Q43 and
   2025 Q23/Q29/Q61 answer "varies by state" and cannot be set nationally.
3. **Every override needs all four content languages** — `es`, `vi`, `zh-Hans`,
   `tl` — to match the app's shipped translations.
4. A malformed or unreachable feed is not a failure state: the app logs it and
   serves the answers bundled in the binary.

---

Contact: naturalize@defnota.com
