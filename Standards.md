> **Generated from [`docs/standards/README.md`](https://github.com/wren-science/salesforce-pipeline/blob/integration/docs/standards/README.md).** Edits here are overwritten; change the file in the repo through a pull request.

# Engineering standards

These are the canonical standards for this repo. Agents read them before planning, cite them when
building, and reviewers block changes that break them. The [GitHub wiki](https://github.com/wren-science/salesforce-pipeline/wiki)
is a read-only copy, regenerated from this folder on every change by `.github/workflows/publish-wiki.yml`.

**Status: draft starter set.** They are deliberately short. Rewrite them in your own words in Phase 2;
keep the IDs stable once anything cites them.

## ID scheme

`NPO-<AREA>-<NNN>`, for example `NPO-APEX-004`. Numbers are never reused. A retired rule stays in its
file marked **Retired** so old citations still resolve.

| Area | File | Covers |
| --- | --- | --- |
| `GEN` | [general.md](Standards-General) | Change scope, naming, documentation |
| `META` | [metadata.md](Standards-Metadata) | Data model, fields, profiles and permission sets |
| `APEX` | [apex.md](Standards-Apex) | Apex design, triggers, governor limits |
| `FLOW` | [automation.md](Standards-Automation) | Flow and declarative automation |
| `TEST` | [testing.md](Standards-Testing) | Apex tests, coverage, test data |
| `SEC` | [security.md](Standards-Security) | Sharing, CRUD/FLS, secrets |
| `SALES` | [sales-cloud.md](Standards-Sales-Cloud) | Lead, Account, Contact and Opportunity rules for this use case |

## Severity

Each rule is **Must** (a reviewer blocks the PR) or **Should** (a reviewer comments; a human decides).

## How to cite

In a plan, commit or review, write the ID and one line on how it applies:

> `NPO-APEX-002`: trigger delegates to `LeadTriggerHandler`; no logic in the trigger body.

Every PR fills in the standards-citation table in the pull request template.
