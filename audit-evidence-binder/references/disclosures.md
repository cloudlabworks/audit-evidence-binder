# Disclosures

Required by the UGREEN Hackathon 2026 participant brief. Entrant: Alex Alvord, entering as an individual.

## Third-party components, sources and licences

This skill package contains only original Markdown text. It bundles no third-party code, libraries, models, fonts,
images or data. It contains no control text from ISO 27001, SOC 2, CSA STAR or any other framework or standard. The
example control list in [control-list-format.md](control-list-format.md) was invented for this skill.

It depends on these components, which are not bundled:

| Component | Source | Licence or terms |
|---|---|---|
| UGOS Skill Creation Tool `uliya-skill-kit` 0.7.3 (English), including its capability catalog version 2.0.0 | UGREEN, https://ai.ugreen.com/pages/hackathon-starter-kit | No licence file in the archive. Used under UGREEN's User Agreement, Privacy Policy and Skill Content Safety and Publishing Guidelines, which the starter page links. The kit's catalog was used to confirm which capabilities exist. No kit text is copied into this skill. |
| UGOS registered experts `file-agent`, `document-agent`, `knowledge-agent`, `photo-agent` and the NAS capabilities `ug-filesystem`, `ug-filemgr`, `ug-document`, `ug-knowledge`, `ug-photo` | UGREEN UGOS on UGREEN AI NAS | UGREEN platform terms. The skill names them only, to delegate to them. |

External services and data flows: none. Every step delegates to experts registered on the NAS. The skill calls no
external service, and asks for no upload, sharing or download. Evidence content, receipts, the binder and its index
stay on the NAS.

## Principal functionality developed for this hackathon

All of the following was written for this hackathon, starting 2026-11-03:

- A control list format for the user's own control IDs and requirement text, with no framework text bundled.
- A receipt for every evidence mapping: control ID, file path, file SHA-256, verdict, supporting text, evidence date,
  and the page or location when the NAS returns one.
- A separate read-back pass. It re-reads each cited file or screenshot, re-finds the supporting text, re-asks whether
  that text supports the requirement, and checks the file hash has not changed. Its rules can only lower a status,
  never raise it.
- Four control statuses (evidenced, partially evidenced, no evidence found, unverified) kept apart, with counts that
  must equal the rows, and a rule that an unfinished search is never reported as no evidence found.
- An optional evidence binder: copy only, a plan the user confirms, never overwrites, a hash check of every copy,
  optional control ID tags on binder copies only, a binder index file, and a final re-check.
- A NAS validation plan with invented test files, two core tests, edge cases and an expert-output probe.

## AI tools used and their principal uses

- **Claude (Anthropic), run through OpenClaw, an agent runtime.** Used to read the starter kit's documents and
  capability catalog, to summarise the development rules, and to draft this skill's text and the Round 1 PDF
  answers. No kit code was executed.
- **Alex Alvord (human)** reviews, edits and approves all skill text and all submission materials, and is
  responsible for the entry.

No other AI tools were used.
