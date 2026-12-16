# Control status rules

Read this in Step 6, after the read-back pass, when deciding each control's status.

## The four statuses

Every control in the confirmed list gets exactly one status. The parent decides it from verified receipts only.

| Status | When |
|---|---|
| `evidenced` | The control has at least its minimum number of `verified` receipts with the verdict meets, and, under the `in period` date rule, each of those receipts has an evidence date confirmed on read-back that falls inside the audit period. |
| `partially evidenced` | The control has at least one `verified` receipt, but does not meet every condition for `evidenced`. The report lists each gap. |
| `unverified` | The control has receipts, but none of them is `verified`; or a candidate file for it could not be read; or Step 2, Step 4 or Step 5 did not complete for it. |
| `no evidence found` | Step 2 and Step 4 both completed for the control, every candidate file was read, and no file came back as meets or partly meets. |

## Gaps that make a control partially evidenced

- `fewer items than required`: verified meets receipts are fewer than the minimum items. The report gives both
  numbers.
- `partly meets only`: the verified receipts are partly meets. The report gives what the expert said is missing.
- `evidence date not confirmed`: under `in period`, a receipt has no evidence date, or its date was not found on
  read-back.
- `evidence date outside period`: under `in period`, the confirmed date is before the start or after the end of the
  audit period.
- `screenshot evidence only`: every verified meets receipt for the control comes from an image file read through
  screenshot text. A control backed only by screenshots is capped at `partially evidenced`, because screenshot text
  is the least reliable evidence an auditor will accept. The report says a document or export would complete it.

Dates are compared only when the date as written can be read as one calendar day without guessing. A date that
needs guessing, such as a month with no year, counts as `evidence date not confirmed`.

## Downgrade only

The mapping in Step 4 sets a ceiling, and the read-back can only lower it. The order from highest to lowest is
`evidenced`, `partially evidenced`, `unverified`. A read-back result that disagrees with Step 4 lowers the receipt;
it never adds a receipt, raises a verdict or supplies a date.

`no evidence found` is not on that ladder. It is set only from completed Step 2 and Step 4 results that returned no
meets or partly meets verdicts. A failed or unfinished search is `unverified`, never `no evidence found`.

## What each status means for the user

- `evidenced`: the receipts can be shown to an auditor, who can re-check them from the file, the hash and the text.
- `partially evidenced`: some evidence is confirmed, and the gaps say what is still needed.
- `unverified`: the skill could not confirm anything. A person checks the cited files by hand.
- `no evidence found`: nothing was found in the folders and period searched. This does not mean the control is not
  operating. The evidence may be elsewhere, or may not exist yet.

None of these statuses is an audit opinion. Whether a control is designed and operating effectively is the
auditor's judgment.

## Counts

The report counts controls by status. The four counts must add up to the number of controls in the confirmed list,
and each count must equal the number of rows in its section.
