---
name: audit-evidence-binder
description: Audit evidence mapping and binder assembly on the NAS for SOC 2, ISO 27001 or CSA STAR preparation. From a control list the user supplies (control ID plus the user's own requirement text) and the evidence folders the user names, it finds candidate evidence documents and screenshots, maps them to each control with a receipt (file path, SHA-256 hash, location when returned, supporting text), re-checks every receipt in a separate read-back pass, and marks each control evidenced, partially evidenced, no evidence found or unverified. After the user confirms the plan, it can copy the evidence into a binder folder with hash-checked copies and a binder index file. Use when a compliance lead, IT director or external auditor wants to map evidence files to controls, find controls that have no evidence, re-verify an evidence mapping, or assemble an audit evidence binder from evidence kept on the NAS.
---

# Goal

Give a compliance lead, an IT director or their external auditor an evidence mapping that can be re-checked. The
user supplies the control list and names the evidence folders. The skill finds candidate evidence on the NAS, maps it
to each control, and gives every mapping a receipt: the file path, the file's SHA-256 hash, the location when an
expert returns one, and the supporting text from the file. A second, independent read-back pass re-reads each cited
file and re-checks the receipt. Each control then gets one of four statuses: **evidenced**, **partially evidenced**,
**no evidence found** or **unverified**. The read-back can only lower a status, never raise it.

Building the binder is optional. The skill copies the evidence into a binder folder, one subfolder per control,
checks every copy's hash against the source, and saves a binder index file. It does this only after the user replies
yes to the exact plan and the NAS approves each step. It never moves, overwrites or deletes a file. Every step runs
on experts registered on this NAS, so evidence content stays on the NAS.

The skill ships no control text from any framework or standard. The user supplies the control IDs and requirement
text, in their own words. The binder is a mapping aid for the user and the auditor. It is not an audit opinion and
does not say whether a control is operating effectively.

Supported scope: documents the document expert can read, and image files (for example screenshots) whose text the
photo expert can read, in folders on this NAS. Handwriting, audio, video, other storage and live system queries are
outside scope. They are reported as unsupported, never guessed.

# Required input

Collect these from the user before the first delegation, and confirm them back in one message:

1. **Control list**: pasted into the conversation, or a text or document file on the NAS that the user names. Each
   control needs an ID and requirement text. The format, optional fields and an invented example are in
   [references/control-list-format.md](references/control-list-format.md).
2. **Evidence folders**: one or more NAS folders, as the user names them or as chosen from a folder listing. The
   skill never searches outside them.
3. **Audit period**: exact start and end dates, which the user confirms. Optionally, a modification date limit for
   the file search.
4. **Mode**: `map only` (default), or `map and build binder`, which also needs a **binder folder**.
5. **Tag binder copies**: yes or no (default no). If yes, each binder copy is tagged with its control ID.

Do not ask for credentials, system access or anything the experts collect themselves.

# Generation-time capability evidence

- `ug-filesystem` → `file-agent`
- `ug-filemgr` → `file-agent`
- `ug-document` → `document-agent`
- `ug-knowledge` → `knowledge-agent`
- `ug-photo` → `photo-agent`

Actions this workflow relies on, taken from the capability catalog (catalogVersion 2.0.0). The experts choose and run
their own actions; this list records feasibility only.

- `ug-filesystem`: `find`, `sha256sum` and `stat` (read, no approval); `mkdir` and `cpmv` with type copy (state
  change, gateway approval).
- `ug-filemgr`: `tag-get-by-name` (read, no approval); `tag-add` (state change, gateway approval); `tag-add-file`
  (state change, conditional approval).
- `ug-document`: `qa` with intents `content_read`, `condition`, `comparison` and `locate_content`, `extract` with
  schema `auto`, and `page-count` (read, no approval).
- `ug-knowledge`: `collect-evidence` (read, no approval); `save-text` (state change, workflow approval).
- `ug-photo`: `vision-ocr` (read, no approval; its only parameter is a path).

The workflow does not use move, rename, delete, translate, writing, sharing, or any capability outside this list.
Steps with no catalog capability are unsupported: querying live systems (identity providers, ticketing, cloud
consoles), taking new screenshots, and sending the binder to an auditor.

# Orchestration

Each step uses only the real result of the step before it. Before sending a delegation, the parent appends a
**Scope block** to the instruction: a plain list of the exact values it holds, such as control IDs, requirement text,
folders and dates from Required input, or file paths, hashes and supporting text from an earlier delegation that
returned `completed`. The parent never sends a delegation with an empty Scope block, and never puts a value in a
Scope block that no expert returned and the user did not supply. Receipt fields and the report layout are in
[references/receipt-format.md](references/receipt-format.md).

**Step 0. Read the control list (document-agent). Only when the list is a NAS file.**

`delegate --target document-agent --instruction 'Read the control list file named in the Scope block appended to this instruction and return its full text exactly as written, line by line, with nothing added, removed or reworded. Read only: change nothing. If the file cannot be read, say so and give the reason.'`

The parent turns the text into control rows using
[references/control-list-format.md](references/control-list-format.md), shows the rows to the user, and waits for a
yes. Rows that do not parse are shown and left out until the user fixes them. If more than 50 controls are listed,
ask the user to split the list into runs of 50 or fewer.

**Step 1. Discover candidate evidence files (file-agent).**

`delegate --target file-agent --instruction 'Find candidate audit evidence files. Search only the evidence folders listed in the Scope block appended to this instruction, including their subfolders, for document files and image files. Apply a modification date limit only if the Scope block gives one. For every match return the real full path, the file type, the file size, the modification time and the SHA-256 hash of the file. Read only: change, move, rename or delete nothing. If nothing matches, return an empty list and say so. Do not widen the folders, the dates or the file types.'`

If the result is an empty list, tell the user that there were no results in those folders, and stop. Do not search
other folders. If more than 200 files match, show the count and ask the user to narrow the folders or dates before
Step 2. This file list is the **discovered set**: later steps may cite only files in it.

**Step 2. Shortlist candidate evidence per control (knowledge-agent).**

`delegate --target knowledge-agent --instruction 'Collect candidate evidence for each control in the Scope block appended to this instruction. Each control has an ID and requirement text written by the user. For each control, search only the evidence folders and the files listed in the Scope block, and return the files that may show the requirement is met, with the evidence text you found and its source file path. Return an empty list for a control when nothing relevant is found, and say so. Do not decide whether a control passes, and do not add controls, files or requirement text. Read only: save nothing.'`

The parent keeps only sources in the discovered set. Any other source is dropped and listed under Dropped sources
in the report. A control with an empty list keeps going to Step 4 only if the user named specific files for it in
the control list.

**Step 3. Read text from screenshot evidence (photo-agent). Only when the shortlist has image files.**

`delegate --target photo-agent --instruction 'Read the text in each image file listed in the Scope block appended to this instruction, and in no other file. For each image return the real full path and all the text found in it, exactly as recognised, with nothing summarised or corrected. If an image has no readable text, return an empty result for it and say so. If an image cannot be read, list it under failures with the reason. Read only: change nothing.'`

An image with no readable text cannot support a control. It is reported under Could not be read with the reason
`no readable text`.

**Step 4. Map evidence to controls with receipts (document-agent).**

`delegate --target document-agent --instruction 'Evidence mapping. For each control in the Scope block appended to this instruction, read the candidate files listed for it, and no other file, and decide whether each file shows that the requirement text is met within the audit period in the Scope block. For each control and file return one verdict: meets, partly meets or does not show. For meets and partly meets also return the exact supporting text copied character for character from the file, the page number or other location when your result provides one, any date the file gives for the evidence copied exactly as written, and for partly meets what is missing. For image files the Scope block gives the text the photo expert read from the image: decide from that text only and copy supporting text from it. Do not infer, calculate or fill in anything a file does not state. If a file cannot be read, list it under failures with the reason. Read only: do not translate, rewrite or save anything.'`

The parent builds one receipt per verdict of meets or partly meets, as described in
[references/receipt-format.md](references/receipt-format.md). A receipt returned without supporting text starts as
`unverified` with the reason `no supporting text returned`. Verdicts of does not show are kept as checked files, not
receipts.

**Step 5. Read-back pass (file-agent, photo-agent, then document-agent).**

These are new delegations with fresh instructions. They do not reuse the answers from Step 2, Step 3 or Step 4. The
full rules are in [references/read-back-pass.md](references/read-back-pass.md).

`delegate --target file-agent --instruction 'Return the current SHA-256 hash and modification time of each file path listed in the Scope block appended to this instruction. Read only: change nothing. If a path no longer exists, report it as missing.'`

`delegate --target photo-agent --instruction 'Verification pass. Read the text in each image file listed in the Scope block appended to this instruction again, and in no other file. For each image return the text you read, exactly as recognised, and for each claimed supporting text listed for that image say whether it appears in the text you read, word for word. Report only what each image shows: do not correct or add text. Read only: change nothing. If an image cannot be read, list it under failures with the reason.'`

`delegate --target document-agent --instruction 'Verification pass. For each entry in the Scope block appended to this instruction (control ID, requirement text, file path, claimed supporting text, claimed location, claimed evidence date), read that file again in full and search it for the claimed supporting text. For image files the Scope block gives the text read from the image in this pass: search that text instead of the file. For each entry report whether the supporting text was found character for character, the page or location where it was found when your result provides one, whether the claimed evidence date appears in the file as written, and whether the supporting text on its own supports the requirement text: supports, partly supports or does not support. Also return the page count of each document file. Report only what each file says: do not correct, replace or add text, verdicts or dates. Read only.'`

The photo-agent pass runs only when there are image receipts, and its real result goes into the document-agent
Scope block. The parent then applies the downgrade-only rules in
[references/read-back-pass.md](references/read-back-pass.md). The read-back can keep a receipt `verified` or lower it
to `unverified`. It can never raise a receipt, supply missing text or change a verdict upwards.

**Step 6. Decide each control's status and report.**

Apply [references/control-status.md](references/control-status.md) to every control, then show the report in the
layout from [references/receipt-format.md](references/receipt-format.md). Counts at the top must equal the rows
below. If no control is evidenced, say so plainly before any table. Do not present unverified receipts as evidence.

**Step 7. Copy evidence into the binder (file-agent). Only in `map and build binder` mode.**

Follow [references/binder-and-confirmation.md](references/binder-and-confirmation.md). Show the full plan (the binder
folder, each control subfolder, each source path and its destination path, the index file and, if chosen, the
tagging) and wait for the user to reply with an explicit yes. If the answer is anything else, change nothing and
finish with the report.

`delegate --target file-agent --instruction 'Evidence binder copy that the user has confirmed. Create the binder folder and the control subfolders named in the Scope block appended to this instruction if they do not exist. Then copy each file in the Scope block to the destination path given for it. Copy only: never move. Never overwrite: if a destination file already exists, leave both files untouched and report the conflict. Do not rename, delete or change any other file. For each file return the real destination path and the SHA-256 hash of the destination file.'`

After `completed`, compare each destination hash with the source hash from Step 1. If a hash differs or is missing,
report that copy as failed.

**Step 8. Tag binder copies by control ID (file-agent). Only if the user chose tagging and Step 7 completed.**

`delegate --target file-agent --instruction 'Tagging that the user has confirmed. For each control ID in the Scope block appended to this instruction, find the file tag with exactly that name, and create it only where the Scope block says the user approved creating missing tags. Then add that tag to each binder copy listed for that control in the Scope block, and to no other file. Tag only the binder copies, never the source files. Do not remove or change any other tag, and do not change file content. Report each file as tagged or not tagged, with the reason.'`

Only copies with status `copied` from Step 7 are tagged.

**Step 9. Save the binder index (knowledge-agent). Only in `map and build binder` mode, after Step 7 completed.**

`delegate --target knowledge-agent --instruction 'Save the binder index text in the Scope block appended to this instruction as a new text file in the binder folder named in the Scope block, with the file name hint audit-evidence-index followed by the date in the Scope block. Do not overwrite an existing file. Return the saved file path, its size in bytes and whether the save was verified.'`

The index text uses the layout in [references/receipt-format.md](references/receipt-format.md) and records the real
Step 7 result for every copy. The save counts as done only when the expert returns `completed` with the save
verified and an output file path.

**Step 10. Final binder check (file-agent).**

`delegate --target file-agent --instruction 'Final binder check. For each file path listed in the Scope block appended to this instruction, say whether it exists and return its current SHA-256 hash. Read only: change nothing. If a path does not exist, report it as missing.'`

The Scope block lists every binder copy and the saved index file. A copy whose hash no longer equals its source hash
is reported as failed. The final message gives the index file path and its hash, so the auditor can check the index
too.

Read [references/validation-scenarios.md](references/validation-scenarios.md) when testing this skill on a NAS.
Component, licence and AI-assistance disclosures are in [references/disclosures.md](references/disclosures.md).

# Completion and failure

Handle each delegation state explicitly. A business result is reported only after the expert returns `completed`.

- `completed`: use only the real result returned. An empty result is reported as no results, never filled in.
- `failed`: report which step failed and the reason the expert gave. Stop every later step that depends on it.
  Receipts and controls from earlier completed steps are still reported with their current status.
- `cancelled`: stop. Report what finished before the cancellation and what did not run. Do not retry without being
  asked.
- `waiting_user`: pass the expert's question to the user word for word, and wait. Do not answer it for the user.
- `waiting_approval`: tell the user that the NAS is waiting for approval of that step. Report nothing from that step
  as done until the expert returns `completed`. If approval is refused, treat the step as `cancelled`.

If Step 2 or Step 4 does not complete for a control, that control is `unverified` with the reason
`mapping did not complete`. It is never reported as no evidence found, because the search did not finish. If Step 5
does not complete, every receipt from the affected files is `unverified` with the reason `read-back did not complete`.

Partial results: if some files fail to read, report them under Could not be read and continue with the rest. If
Step 7 completes for some files and not others, list each file as copied, conflict, failed or not copied. Never
describe a partial binder as complete. The final message says what was verified and what was not. It never claims
more than the receipts show.
