# Control list format

Read this when collecting the control list in Required input and when parsing it in Step 0.

## Whose text this is

The user supplies every control ID and every requirement text. The skill ships no control text and never writes
any. It does not quote, paraphrase or fill in wording from ISO 27001, SOC 2, CSA STAR or any other framework or
standard, because that text belongs to its publishers. If a user asks the skill to supply framework wording, say
that it does not, and ask for the organisation's own control descriptions instead. The user is responsible for the
wording they supply.

## One control per line

Each line is one control, with fields separated by a vertical bar. Only the first two fields are required.

| Position | Field | Required | Rule |
|---|---|---|---|
| 1 | Control ID | yes | 1 to 32 characters: letters, digits, hyphen, dot or underscore. Used as the binder subfolder name and the tag name, so it must be unique in the list. |
| 2 | Requirement | yes | The user's own text, up to 500 characters. Passed to the experts exactly as written. |
| 3 | Evidence hint | no | What evidence the user expects, for example "signed review sheet" or "backup job report". Passed to Step 2 to sharpen the search. |
| 4 | Minimum items | no | A whole number, default 1. How many separate verified receipts the control needs to be evidenced, for example 4 for a quarterly activity over a year. |
| 5 | Date rule | no | `in period` (default) or `any`. With `in period`, a receipt counts only if its evidence date is confirmed inside the audit period. Use `any` for standing documents such as a policy. |
| 6 | Named files | no | File names or paths the user already knows are evidence, separated by semicolons. They must also be in the discovered set from Step 1. |

Blank lines and lines starting with `#` are comments. A pasted table with the same columns in the same order is
also accepted.

## Parsing rules

- Trim spaces around each field. Do not change the text inside a field.
- A line with no requirement text, a duplicate control ID or an ID with other characters is not parsed. Show it
  back to the user with the reason and leave it out until the user fixes it.
- Show the parsed rows to the user as a table and wait for a yes before Step 1.
- At most 50 controls per run.

## Invented example

This control set was made up for this skill to show the format. The IDs and wording are invented and do not come
from ISO 27001, SOC 2, CSA STAR or any other framework or standard.

    # Example control list (invented)
    AC-01 | Access to the finance system is reviewed by a manager every quarter | signed access review sheet | 4 | in period
    BK-02 | Nightly backups of the file server complete and a restore is tested twice a year | backup job report; restore test record | 2 | in period
    CM-03 | Changes to production systems have an approved change ticket before release | change ticket export | 1 | in period
    HR-04 | New staff sign the acceptable use policy in their first week | signed policy acknowledgement | 1 | in period
    IR-05 | The incident response plan is reviewed and approved once a year | approved plan with review date | 1 | in period
    PL-06 | A written information security policy exists and is approved by management | approved policy document | 1 | any
    PS-07 | Visitors to the office sign in at reception | visitor log | 1 | in period

In the validation scenarios, PS-07 is the planted control with no evidence in the test folder. It must come back
`no evidence found`.
