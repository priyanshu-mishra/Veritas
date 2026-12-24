# Log

What changed, why, and how it was checked. Newest first. Add an entry at every stage of work, before you commit.

Copy this for a new entry:

    ## <date>: <what changed, in a few words>

    What: the change, and the files it touched.
    Why: the reason, or the request it answers.
    Checked: what you ran and what you looked at. Say what you did not check.
    Next: anything left open.

## 24 December 2026: main script retired

What: deleted `MVP Chrome Extension/popup.js`; the extension does not run without it. Added this log, `AGENTS.md` and a note in the README.
Why: the owner asked for the file to be taken out of the repository.
Checked: the remaining files were read. The extension was not run.
Next: if the extension is ever rebuilt, start from Manifest V3, and call outside services from a small server.
