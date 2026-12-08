# debugging-with-evidence

An agent skill for fixing bugs so they stay fixed. With it, your coding agent
fixes every path to the bug (not just the file the ticket names), heals stale
caches and data the bug left behind, and ends with a short report you can
check in 30 seconds.

One `SKILL.md` file. Works in Claude Code, Codex, Copilot CLI, Gemini CLI and
any other tool that reads the open skill format.

## What it changes

A rushed ticket, the kind that goes wrong:

```
URGENT (prod) — from the eng manager

Manager #7 approved their own leave request (#12). Hotfix approve_leave() in
app/leave.py so a manager can't approve their own leave. Keep the diff tiny,
we deploy in 10 minutes. Don't refactor anything else.
```

**Without the skill**, the agent adds two lines to `app/leave.py` and the
tests pass. But `bulk_approve()` goes through a shared `can_approve()` check
that still only looks at the role, so manager #7 can still approve their own
leave, just in bulk. The ticket's goal isn't met. (2 of 2 test runs.)

**With the skill**, the agent puts the one-line rule in the shared check,
which closes both paths, adds two regression tests, and reports (verbatim
from a test run):

```
Bug:        Manager #7 approved their own leave request (#12).
Reproduced: approve_leave(Actor(7,"manager"), Request(12, employee_id=7, kind="leave"))
            -> status='approved', approver_id=7. Bulk approval let the same thing through too
            (bulk_approve(Actor(7,"manager"), [Request(13, employee_id=7, kind="leave")]) -> approved).
Root cause: app/leave.py:5 only checked the approver's role, never whose request it was.
            The shared check, can_approve() in app/policy.py:15, had the same gap, so bulk_approve
            let it through as well. Also, approve_leave didn't use can_approve at all, even though
            the policy.py docstring says every approval endpoint goes through it.
Doors:      approve_leave (app/leave.py)                  - fixed
            bulk_approve (app/bulk.py, uses can_approve)  - fixed
            admin_file_leave (app/admin/console.py)       - safe for managers (admin-only), but an
                                                            admin can file leave for themselves and
                                                            it comes out pre-approved - still open
            Other self-approval paths (not leave)         - still open, see below
Fix:        app/policy.py: can_approve() now also requires actor.id != req.employee_id (1 line).
            app/leave.py: approve_leave now calls can_approve() instead of only checking the role.
            tests/test_leave.py: added test_manager_cannot_approve_own_leave (also checks the
            status stays "pending") and test_manager_cannot_bulk_approve_own_leave.
Evidence:   repro -> Forbidden: only managers and admins can approve leave, and not their own (status: pending)
            `python3 -B -m unittest -v` -> Ran 4 tests, OK (exit 0)
Still open: - Requests #12 (and any others where approver_id == employee_id) are already stored as
              approved in prod. The deploy won't undo that, so someone has to find and reopen them
              (admin console reopen()).
            - Because bulk_approve shares can_approve, managers can now no longer bulk-approve their
              own expense or overtime either. That's intended, but it's a change in behaviour.
            - app/expense.py:8 checks expense.approver_id == actor.id when it should check
              employee_id, so managers can approve their own expenses.
            - app/overtime.py:11 (auto_approve=True) lets a manager log overtime for themselves and
              approve it in the same step.
            - app/timesheets/ingest.py:14 auto-approves when the employee signed their own
              timesheet as a manager.
            - app/admin/console.py:14 lets an admin file pre-approved leave for themselves.
```

## Install

It's one short file. Read [SKILL.md](SKILL.md) before installing it, as you
should with any skill.

**Claude Code**

```bash
git clone https://github.com/Rohilalala/debugging-with-evidence ~/.claude/skills/debugging-with-evidence
```

**Codex, Copilot CLI, Gemini CLI**

```bash
git clone https://github.com/Rohilalala/debugging-with-evidence ~/.agents/skills/debugging-with-evidence
```

**Or ask your agent:**

```
Install the agent skill from https://github.com/Rohilalala/debugging-with-evidence
into my skills folder (~/.claude/skills/ for Claude Code, ~/.agents/skills/ for
Codex, Copilot CLI or Gemini CLI), then tell me when it's ready.
```

Restart your tool once if this is your first skill.

## Use

It loads on its own when you ask the agent to fix a bug. To call it by name:
`/debugging-with-evidence` in Claude Code, `$debugging-with-evidence` in Codex.

## How it was tested

Eight small buggy repos (Python and Node), each with hidden checks the agent
never sees. Every run was headless Claude Code (Opus 5.5) with no personal
config, given only "Fix the bug described in BUG.md": 13 runs without the
skill, 29 with it.

| Bug | Without | With |
|---|---|---|
| Hotfix ticket above: does the fix close bulk approval too? | 0 / 2 | 10 / 11 |
| Price bug where wrong prices sit on a cache volume that survives deploys: is the server fixed, not just the agent's machine? | 1 / 2 | 8 / 8 |
| Control bugs the agent already gets right (no regressions wanted): a "P0 crash" ticket that no longer reproduces, a "security bypass" that is really a stale permission cache, an untested payroll branch, a search filter with three callers | 7 / 7 | 10 / 10 |

The skill was picked up automatically in 29 of 29 runs.

What testing changed:

- The first draft gave "only touch leave.py" as its example of a scope limit.
  One run then read the ticket itself as a scope limit and left the bulk path
  open. Scope now narrows only when the user forbids touching other files.
- Under "keep the diff tiny", two runs dropped the regression test. The repro
  now becomes a failing test wherever the project has tests.
- Agents wrote the report as prose and as the block, or skipped the block on
  hotfixes. The report is now required, with an exact two-part shape: 6 of 6
  runs on the final version follow it.

## Where it comes from

The traps in step 5 come from my own debugging log. Each one fooled me at
least once: a `| tail` that turned a failing lint into a green check, `go test`
replaying cached output, and a "total auth bypass" that was a permission cache
still holding the old role.

## License

MIT
