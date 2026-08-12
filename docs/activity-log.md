# Activity log

One line per completed change, newest last: the date, then a summary of about ten
words. It exists to answer "what was done and why" after context is lost, so the
summary names the decision, not the file list.

```text
YYYY-MM-DD  Ten-word summary of what changed and why it changed.
```

Rules:

- append when a change is complete, not while it is in progress;
- one line per change, however many files it touched;
- never rewrite an existing line — the log is append-only history;
- do not commit this file unless asked.

## Log

```text
2026-08-13  Structure documented; SUMMARY and INSTRUCTIONS added, inconsistencies resolved.
2026-08-13  Graphify and serena wired into CLAUDE.md; ignore rules added.
```
