# Binder plan and confirmation

Read this before Step 7, Step 8 and Step 9. These steps change the NAS, so they need the user's explicit yes as well
as any approval the NAS asks for.

## The binder plan

Build the plan from real results only: source paths and hashes from Step 1, verified receipts from Step 5, and the
binder folder from Required input.

- One subfolder per control that has at least one `verified` receipt, named exactly by its control ID.
- Each file with a `verified` receipt for a control is copied into that control's subfolder, under its original file
  name. A file that supports two controls is copied into both subfolders.
- Files with only `unverified` receipts are left out unless the user adds them by name. The index then lists them as
  unverified.
- If two planned copies would land on the same destination path, the plan shows both and asks the user which one to
  keep, before asking for the yes.
- The index file goes into the binder folder, with the file name hint `audit-evidence-index` and the run date.
- If the user chose tagging, the plan lists each control ID tag, the binder copies it goes on, and which tags do not
  exist yet and would be created.

Show the plan as tables: folders to create; source path, destination path and source hash for each copy; the index
file; tags.

## Confirmation

- Ask: "Reply yes to create this binder exactly as listed, or tell me what to change."
- Only a clear yes to the plan as shown counts. Silence, "ok I guess" or a question does not.
- If the user changes anything, rebuild the plan, show it again and ask again.
- The NAS may still ask for approval of each step. A yes from the user does not replace NAS approval, and NAS
  approval does not replace the user's yes.

## What the binder steps never do

- They never move a file. Every binder file is a copy.
- They never overwrite. An existing destination file is reported as `conflict`, and both files stay as they are.
- They never rename, delete or edit a source file or an existing binder file.
- They never tag a source file. Only binder copies are tagged, so the source evidence stays exactly as it was found.
- They never touch files outside the plan, and never share the binder. Sending the binder to an auditor is outside
  this skill.

## After copying (Step 7)

When file-agent returns `completed`, compare each destination hash with the Step 1 source hash:

- Equal: `copied`.
- Different or missing: `failed`, with the reason `hash check failed`.
- Reported conflict: `conflict`.
- In the plan but not in the result: `not copied`.

If the delegation returns `waiting_approval`, nothing is reported as copied until it returns `completed`.

## Tagging (Step 8)

Tags go only on copies with status `copied`. Creating a missing tag is a separate change that the plan lists. The
catalog marks adding a tag to a file as conditional approval without saying when approval is asked, so the skill
always treats it as a change that needs the user's yes. Step 10 re-hashes every copy after tagging, so a tag that
changed file content would show as a failed copy.

## Index and final check (Step 9 and Step 10)

The index records the real Step 7 and Step 8 results. The save counts as done only when knowledge-agent returns
`completed` with the save verified and an output file path. Step 10 then confirms that every copy and the index
exist, and that every copy still matches its source hash. The final message gives the index path and hash.
