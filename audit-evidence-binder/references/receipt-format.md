# Receipt format, report layout and binder index

Read this when building receipts after Step 4, when writing the report in Step 6 and the index in Step 9.

## One receipt per mapping

Each meets or partly meets verdict from Step 4 gets exactly one receipt. Its fields:

| Field | Source | Rule |
|---|---|---|
| Receipt number | parent | R1, R2, ... in report order |
| Control ID | control list | exactly as the user wrote it |
| File path | Step 1 result | the real full path exactly as file-agent returned it; must be in the discovered set |
| File hash | Step 1 result | SHA-256 exactly as returned; first 12 characters in the on-screen report, all 64 in the index |
| File kind | Step 1 result | document or image |
| Verdict | Step 4, lowered by Step 5 | meets or partly meets |
| Supporting text | Step 4 result | exactly as returned, in quotation marks, up to 300 characters |
| Location | Step 4 or Step 5 result | page number or other location if an expert returned one, otherwise `location not returned` |
| Evidence date | Step 4 result | as the file writes it, with `date confirmed` or `date not confirmed` from Step 5 |
| Missing | Step 4 result | for partly meets, what the expert said is missing |
| Status | parent, after Step 5 | `verified`, `unverified` or `could not be read` |
| Reason | parent | required for every status except `verified` |

The parent never writes supporting text, a location or a date that no expert returned. It never shortens supporting
text in a way that removes the part that supports the control. If the text is longer than 300 characters, it keeps
the supporting part and marks the cut with an ellipsis. For screenshot evidence, the supporting text is text the
photo expert read from the image, and the receipt says so.

## Secrets and personal data in evidence

Evidence can show configuration screens or user lists. If supporting text appears to contain a secret, such as a
key, token or password, the report and the index show `supporting text withheld: may contain a secret` with the
location, and the user checks the file. Personal data in supporting text, such as staff names on an access review,
is shown only as far as the 300-character limit allows, and stays on the NAS.

## Report layout (Step 6)

1. **Scope**: control list source, number of controls, evidence folders, audit period, the date of the run.
2. **Counts**: controls evidenced, partially evidenced, no evidence found, unverified; files discovered, files
   checked, receipts verified, receipts unverified, files that could not be read. Each count equals the rows in its
   section.
3. **Control summary**: one row per control: control ID, status, receipt numbers, gaps or reason.
4. **Verified receipts**: one row per receipt: receipt number, control ID, file, verdict, supporting text, location,
   evidence date.
5. **Unverified receipts**: the same columns plus the reason. A heading line says these are not confirmed and must
   be checked by hand.
6. **Could not be read**: file path and reason.
7. **Dropped sources**: any source an expert returned that is outside the discovered set, with the step that
   returned it.
8. **Binder** (only in `map and build binder` mode): each file as `copied`, `conflict`, `failed` or `not copied`,
   with the destination path and the hash check result; tagging results; the index file path and hash.
9. **Not checked**: anything outside scope, for example handwriting or evidence held in other systems, in one plain
   sentence each.

If no control is evidenced, the report says "No control is evidenced by verified receipts" before any table.

## Binder index layout (Step 9)

The index is plain text, saved in the binder folder. It contains:

1. A heading with the run date, the audit period, the evidence folders and the number of controls.
2. The sentence: "This index maps evidence to the controls supplied by the user. It is a mapping aid, not an audit
   opinion. Each receipt can be re-checked by computing the SHA-256 of the binder copy and finding the supporting
   text at the stated location."
3. The control summary from the report.
4. One block per receipt that was copied: receipt number, control ID, requirement text as the user wrote it, status,
   verdict, source path, binder path, full SHA-256, location, evidence date, supporting text, read-back result.
5. Controls with status `no evidence found` or `unverified`, with the reason, so the gaps are in the binder too.
6. Copies that ended as conflict, failed or not copied.

The index never states more than the on-screen report.
