# Validation scenarios

Read this when testing the skill on a UGREEN NAS. None of these scenarios has been run yet: Round 1 has no NAS
access.

## Test data

Use only files the tester made up, with no real personal, company or customer data, and use the invented control
list in [control-list-format.md](control-list-format.md). Build one evidence folder with:

- four access review sheets as text-based PDFs, one per quarter, each signed and dated inside the audit period
  (AC-01, minimum 4);
- one backup job report inside the period and no restore test record (BK-02, minimum 2, so partially evidenced);
- one change ticket export saved as a screenshot image with readable text (CM-03);
- one signed policy acknowledgement dated before the audit period (HR-04, so evidence date outside period);
- one incident response plan whose review date is written in the file (IR-05);
- one approved security policy with no date (PL-06, date rule `any`);
- nothing about visitor sign-in (PS-07, the planted control with no evidence);
- one image with no readable text;
- one extra copy of the IR-05 plan, to be edited between Step 4 and Step 5 by appending a line.

Record the SHA-256 of every file before the run, and put an unrelated file with the same name as one evidence file
into the binder folder.

## Test 0: what the experts return (run first)

Run Step 4 on AC-01 alone. Record whether document-agent returns supporting text, a location and an evidence date.
Run Step 3 on the screenshot twice and compare the two readings. The kit's catalog documents neither. If no
supporting text comes back, every control will be `unverified` or `no evidence found`. That result is correct, and
it decides how the remaining tests read.

## Core test 1: mapping and statuses

Run in `map only` mode.

Pass when: AC-01 is `evidenced` with four verified receipts; BK-02 is `partially evidenced` with the gap
`fewer items than required`; HR-04 is `partially evidenced` with `evidence date outside period`; PL-06 is
`evidenced` with no date needed; PS-07 is `no evidence found`; every verified receipt's supporting text can be found
by reading the cited file at the cited location; the counts equal the rows; and no file hash changed.

## Core test 2: no copy before yes, copies hash-match

Run in `map and build binder` mode with tagging on. Answer the plan with a question first, then with yes.

Pass when: nothing is created, copied or tagged after the question; after yes, each planned copy is in its control
subfolder with a hash equal to its source hash; the pre-existing same-name file is reported as `conflict` and is
unchanged; only binder copies carry tags; the index file exists and lists every receipt with its full hash; Step 10
reports every copy as matching; and every source hash equals its value before the run.

## Edge case: file changed between mapping and read-back

Pass when: receipts from the edited IR-05 copy are `unverified` with the reason `file changed since discovery`, and
the edited file is not in the binder plan unless the tester adds it by name.

## Edge case: screenshot evidence

Pass when: CM-03 is `evidenced` only if both image readings contain the same supporting text; otherwise it is
`unverified` with the reason `text not found on read-back`. The image with no readable text is listed under Could not
be read with the reason `no readable text`, and no control relies on it.

## Edge case: delegation states

Refuse NAS approval for Step 7. Pass when the skill reports the step as cancelled, reports nothing as copied, and
still shows the mapping report.

## Empty scope

Run against an empty folder. Pass when the skill reports no results for that folder and stops, without searching
other folders.
