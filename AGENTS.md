# Instructions for coding agents

Veritas: a Chrome extension from 2020 that showed how other news sites covered the same story. For any agent (Claude, Gemini, Codex or other) or person picking this up.

## Start here

- Read this file, then the newest entries in `LOG.md`.
- At every stage of work, add an entry to `LOG.md` before you commit. That file is how the next agent knows where things stand.

## Where things are

| Path | What it is |
| --- | --- |
| `MVP Chrome Extension/` | The extension as submitted in 2020, without its main script. It uses Manifest V2, which current Chrome no longer runs. |
| `Future Concepts/` | The design document for later versions. |
| `websites-search-classification.txt` | Example sites for each of the five groups. |

## Rules

- Never open, print or commit a `.env` file or a key.
- No invented numbers. A figure in the docs or on the site needs a run or a source behind it.
- Say plainly what was not checked.
- Ask the owner before adding a dependency, changing the licence or rewriting history.
- If this is rebuilt, use Manifest V3 and call outside services from a small server, never straight from the extension.
- The work was done by a team in 2020. Do not add, remove or reword credits without asking the owner.
