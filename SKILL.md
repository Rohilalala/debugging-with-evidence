---
name: debugging-with-evidence
description: Use when fixing a bug, crash, wrong output, failing test or security report, especially under time pressure ("hotfix", "keep the diff small"), when the report names a single function, file or endpoint, when it claims a severity, or when a fix works locally but the bad result may live on elsewhere (caches, stored data, other servers).
---

# Debugging with evidence

A bug is fixed when the reporter would stop seeing it, through every path, on
the machine where they saw it, and you can show output that proves it.

## 1. Reproduce the report as written

Run the exact repro, or the closest command, before editing. Keep the command
and its output. Where the project has tests, the repro becomes a test that
fails now and passes after the fix.

If it does not reproduce, check what changed since the report date (`git log`)
and report what you measured, not the ticket's claim. Then probe the nearest
state the reporter could have hit: empty vs. everything filtered out, another
role, another type.

## 2. Find every door to the bad state

Name the state that ends up wrong: a record marked approved, a price shown, a
permission granted. Then search for every place that writes or decides that
state, not only callers of the function the report names:

- twins: admin/client, single/bulk, create-and-approve-in-one-step, import and sync jobs
- other branches of the same switch or enum (pay type, role, plan)
- caches and stored copies of the result

A comment saying "everything goes through X" is a claim. Check it with grep.

## 3. Fix where the doors meet

The goal in the request defines done. A file or function the request names is
where the bug was seen, not where every path runs. If a shared check exists, or
one line can create it, fix it there; that is usually also the smallest diff.

"Hotfix", "keep the diff small" and "don't refactor" set the size of the
change. A one-line fix at the shared check meets all three, so close every
path to the stated goal. If the user forbids touching any other file, stay
inside that file and list every door you left open under **Still open**.

## 4. Make sure the old wrong state can't survive the deploy

Code fixes don't repair what the old code already produced: disk or Redis
caches, persistent volumes, in-memory permission caches, and records the bug
already wrote. Deleting your local copy fixes only your machine.

If your code reads that state, make the fix heal it: version the cache key,
invalidate on write, migrate. Otherwise the cleanup goes under **Still open**.

## 5. Distrust convenient evidence

Before a pass or fail counts, ask whether it could be stale or masked:

- `cmd | tail` returns tail's exit code. Use `set -o pipefail` or `${PIPESTATUS[0]}`.
- Test runners cache results (`go test` needs `-count=1`).
- Stale build output, or a dev server still running old code.
- A cached identity or permission set after a direct DB edit. Bust it before calling something a bypass.
- Identical output on two runs means: check the side effect (row, file, response).

Verify at the source of truth (DB row, HTTP response, file), not a UI label or
log line.

## Report (required)

Every run ends with this, hotfixes and non-reproducing bugs included. The final
message has two parts: one headline sentence, then this block. Explanations go
inside the fields.

```
Bug:        one line, in the reporter's words
Reproduced: `<command>` -> <output before the fix>   (or: did NOT reproduce, with what you ran and saw)
Root cause: <file:line> and why it produces the symptom
Doors:      every path to the same state, each marked fixed / already safe / still open
Fix:        what changed, where, including the new test
Evidence:   `<command>` -> <output after the fix>; `<test command>` -> <result>
Still open: doors, stored data or deploy steps not handled, or "none"
```

## Red flags

| Thought | Reality |
|---|---|
| "The ticket names one file, so I fix that file" | It names where the bug was seen, not every path to it. |
| "Tiny diff, so patch the reported line and skip the test" | The shared check is just as small, and the test is how the fix stays fixed. |
| "Works after I deleted the cache" | The server still has its copy. |
| "P0 crash, per the ticket" | Re-run it. The code may have moved. |
| "Everything returns 200, auth is broken" | Suspect a stale cached identity first. |
