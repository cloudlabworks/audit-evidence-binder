# Read-back pass

Read this before Step 5 and when deciding each receipt's status.

## Why it is a separate pass

Step 4 says what an evidence file shows. Step 5 checks that claim against the file a second time, in new delegations
with their own instructions. The Step 4 answer goes into the Scope block as a claim to test, never as a fact. A
receipt is only as strong as this second read, and an auditor can repeat the same check from the file, the hash and
the supporting text.

## What the parent sends

- To file-agent: every file path from the discovered set that produced at least one receipt.
- To photo-agent: every image file that produced a receipt, with its claimed supporting text.
- To document-agent: one entry per receipt that has supporting text: control ID, requirement text, file path,
  claimed supporting text, claimed location and claimed evidence date. For an image, the entry carries the text the
  photo-agent read in this pass, from its real result.

Receipts without supporting text are not sent. They stay `unverified` with the reason `no supporting text returned`.

## Rules for `verified`

A receipt is `verified` only if every rule below passes. Text comparisons first collapse runs of spaces and line
breaks into one space. No other normalisation is allowed: case, punctuation and digits must match.

1. **Text present**: Step 4 returned supporting text for this receipt.
2. **Text found**: for a document, the Step 5 document-agent result says the text was found character for character
   in that file. For an image, the Step 5 photo-agent result says the text appears in its second reading, and the
   document-agent result agrees.
3. **File unchanged**: the Step 5 file-agent hash equals the Step 1 hash for that file.
4. **Page plausible**: if a page number was claimed and a page count was returned, the page is between 1 and the
   page count.
5. **Support confirmed**: the document-agent result says the text on its own supports the requirement (for meets) or
   at least partly supports it (for partly meets).

Lowering instead of failing:

- If the read-back says partly supports for a meets receipt, the receipt stays `verified` with the verdict lowered to
  partly meets.
- If the claimed evidence date is not found as written, the receipt can stay `verified`, but its date is
  `date not confirmed`.
- If the read-back gives a different page or location, the receipt can stay `verified`, but the location becomes
  `location not confirmed` and both locations are shown.

## Downgrade only

Each rule can keep a receipt where it is or lower it. No rule can raise a receipt, raise a verdict, supply missing
text, supply a date or swap in different text. If the read-back suggests the file says something else, the receipt
becomes `unverified` with the reason `text not found on read-back`, and a person checks the file by hand.

Text read from images can differ between two readings. When it does, the receipt is `unverified`. That is the
correct result, and the validation plan measures how often it happens.

## Reasons

Use these exact reasons: `no supporting text returned`, `text not found on read-back`,
`file changed since discovery`, `file missing on read-back`, `page outside page count`,
`support not confirmed on read-back`, `read-back did not complete`.

## When Step 5 does not complete

If any Step 5 delegation returns `failed` or `cancelled`, every receipt from the affected files is `unverified` with
the reason `read-back did not complete`. The report is still produced, so the user sees the claims and knows none of
them were confirmed.
