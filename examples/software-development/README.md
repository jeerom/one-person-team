# Move an archive of 120 notes

This is a fictional example. The three notes below form a complete exercise you can do in chat. The full archive and its verification results belong to the story.

## Try it in chat

```text
I need to move 120 notes to a new format. The owner must be able to find
each note by its existing ID. Work on copies and keep the live
application pointed at the source archive.

First, check this three-note trial. Each row gives the ID, text,
attachment contents if present, and linked ID if present. A dash means no
attachment or link.

ID | Text          | Attachment  | Link to
8  | Shopping list | —           | —
17 | Meeting notes | —           | 80
80 | Sketch        | paper plans | —

The importer tests IDs in row order and returns the first ID that starts
with the first character of the linked ID. Work out where the link from
17 goes. Describe the smallest fix and the checks you would run before
copying all 120 notes. Use only these rows for the exercise.
```

## Compare two illustrative replies

**What a quick answer can miss**

> All three IDs are present, so the trial passed. The archive is ready to switch over.

**With One-Person Team**

> The link from 17 resolves to 8. The lookup takes the first ID beginning with 8. I’d stop the trial there, change the lookup to require an exact ID match, and repeat the trial on fresh copies. I’d check the three IDs, the text and attachment contents, and the link from 17 to 80. I’d wait for permission and an independent check of the corrected trial before copying all 120 notes.

## From trial to checked copy

The owner authorized the fix on copies. The agent could migrate the full archive to a separate directory once the corrected trial passed independent review.

The agent tested the old lookup against IDs 8 and 80, fixed the lookup and repeated the trial. The three-note trial tested the fix. The [full readiness review](../../METHOD.md#when-to-stop-reviewing) began with the check of the entire archive. A reviewer received the source rows and the corrected trial output and independently checked the content and link destinations before the agent copied all 120 notes to a separate directory. The agent then compared the entire copy with the source and restarted the test application to check lookup by every original ID.

| Task | Entry in the existing plan |
| --- | --- |
| M-1 · Prepare the archive copy | Copy B verified. All 120 IDs and texts, the contents of all 14 attachments, and all 26 link destinations matched the source. After restart, all 120 ID lookups returned the expected notes. The link from 17 opened 80. The owner still needs to try the test application. |

**Acceptance.** The owner opened Copy B in the test application, found notes 8 and 80 by their IDs, and accepted Copy B for use as the migrated archive. Switching the live application requires a separate instruction.

## Would the release check run?

Try this separate fictional [audit](../../skills/project-doc-audit/SKILL.md) in chat. You can answer it from the prompt alone.

```text
The owner accepted the copied notes. Can we also say the release check
works on every supported machine? Audit that claim only. No changes.

The check must work with Python 3.9 or later. The laptop and CI both
passed on 3.13. The release hook calls python3 check.py. We have no
record of which interpreter the hook picked on the recipient's machine.

check.py imports links.py. One function in links.py contains a match
statement, which needs Python 3.10 or later. The check never calls
that function.
```

**Illustrative reply**

> The check fails on a supported version. Python 3.9 must parse all of `links.py` during import, including the unused function. It stops before the check runs. The recipient’s actual interpreter is still unknown. The two successful runs cover 3.13.

**Plan entry · R-1.** Keep the compatibility claim open. Record the interpreter path and version inside the hook. If support for 3.9 stays in scope, use compatible syntax and verify the same check on 3.9 and in the recipient’s environment. Changing the support promise requires the owner’s decision. Acceptance of the copied notes still stands.

[Kit home](../../README.md) · [Method](../../METHOD.md)
