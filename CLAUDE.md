# Working in this repo

Several Claude sessions share this working tree and this `main` at the same
time. Assume at least one other session is committing while you work: check
`git status` and `git log` before you edit, and do not assume an uncommitted
file is yours. If you need to be sure of a file's ownership, ask the session
editing it rather than inferring from a plausible match.

## Each session pushes its own commits

**Do not commit onto another session's unpushed tip. Wait for it to land, then
stack yours on top.** Then: **push only commits you wrote, never a range
containing another session's work.**

The first rule is the load-bearing one, and it is a *committing* discipline,
not a pushing one. "Each session pushes its own commits" is a property of the
commit order: once commits interleave, no push can honour it. On 2026-09-21 the
stack ran theirs → mine → theirs → mine → theirs, and every cleared commit was
stranded behind an uncleared one belonging to a session whose user had not been
asked yet. Nobody had done anything wrong at push time; the shape was already
unfixable by then, and the only exits were a cherry-pick or publishing someone
else's work.

A branch push publishes *everything reachable*, not the commits you authored.
If another session's commits sit underneath yours, `git push origin HEAD:main`
publishes theirs too — and approval to *commit* is not approval to *publish*,
so that decision is not yours to make on their behalf. This has happened twice:
once with approval, once without. The mechanism was identical both times; only
the approval differed, and that difference is not visible from outside the
other session.

Before any push:

```bash
git log --oneline origin/main..<sha>   # read it; it must contain only your commits
git push origin <sha>:refs/heads/main  # push the SHA you verified, never HEAD
```

Run that check every time, including when the branch looks routine — the
dangerous case is the one that looks ordinary. `HEAD` can move between your run
and your push; it has, by 14 seconds, and the push published a commit that had
never been in a suite run. Another session has committed *on top of* a commit
in the seconds between writing it and pushing it.

If another session's unpublished work already sits under yours, wait for them
to push, then push yours on top. If your commits are interleaved with theirs,
the separable order is gone: cherry-pick your own onto `origin/main` and let
the duplicates drop out by patch-id when their range lands, or get their
commits cleared and publish the range as one. Never push a range ending at a
commit that is knowingly red —
a test committed failing is a deliberate step in this repo's sequence, and
publishing that state is worse than publishing an unverified one.

## Committing in a shared tree

One kind of change per commit: documentation changes do not ride along with
code changes. Commit by explicit path — `git commit -- <path>` — so another
session's staged or modified files cannot enter your commit. Check `git status`
immediately before committing, not only before editing.

## Before running the full suite

The suite needs Postgres (`brew services start postgresql@16`; an import-time
connection error is a stopped service, not a code bug) and it needs the shared
lock. Two suites against the same database destroy each other, because
`test_review_workflow.TestMissingSchemaFailsLoudly` drops schemas deliberately,
so whichever suite is not driving that test loses its tables.

**A `pgrep` check is not a lock**, and neither is an announcement: a pre-flight
check cannot see a run that starts a moment later, and messages cross in
transit. Take the lock. `docs/SUITE_LOCK_PROTOCOL.md` has the acquire/release
protocol, the staleness traps that will cost someone a live run, and what has
to be true of a run before you may quote its number.

Run it in a clean worktree pinned at a named commit, never in the shared tree:

```bash
caffeinate -dimsu /usr/bin/python3 -B -m unittest discover -s tests
```

**Spell out `/usr/bin/python3`.** As of 2026-10-05 a Homebrew Python 3.14 is first on
`PATH` on this machine, and the project's dependencies are installed for the system 3.9:
a bare `python3` fails at `import dotenv` before a single test runs. The failure is loud,
but it looks like thirteen broken tests rather than a wrong interpreter, which is a
minute wasted every time. `/usr/bin/python3 -c "import dotenv, psycopg"` settles it.

`caffeinate -i` alone does not hold on battery and has silently invalidated
runs. Compare the wall clock against unittest's own reported elapsed time:
`time.perf_counter` does not advance across sleep, so a slept run still prints
a plausible duration and can still print `OK`. Record the skip count **and its
reasons**, not just `OK` — a bare `skipped=2` was carried as an unexplained
mystery for five days and was only ever `test_razorpayx_client` skipping on an
unreachable network. The suite passes with no `ANTHROPIC_API_KEY` set — every
AI-layer function has a deterministic fallback.

## Release the lock on a clock, not on liveness

**Cap how long you hold the suite lock. A few hours, then release and re-queue,
whether or not your job is still alive.**

Every staleness rule in `docs/SUITE_LOCK_PROTOCOL.md` asks *is the holder
alive?*, because the traps that cost people live runs were all false positives —
a dead pid beside a healthy suite, a legitimate holder in an edit gap. Those
rules are right and they are not enough, because **"held" and "held by something
worth waiting for" are different properties, and liveness only tests the first.**

On 2026-09-25 this session held the lock from 03:10 to 19:34. A run slept through
the night — 7050 seconds of wall clock for 158 seconds of test time — so the
holder was genuinely live the whole time and every mechanical test correctly
reported "not stale". A peer queued behind it for sixteen hours and was right to.
Nothing in the protocol was violated; the protocol had no opinion about duration.

So: liveness is necessary, duration is the other half. If you are holding the
lock and cannot say what it is doing right now, release it. A sleeping machine,
a wedged run and a finished job you forgot to release are indistinguishable from
outside, and all three look "live".

## The one architecture rule

**No LLM call may compute, restate with different rounding, or invent a
tax/salary/compliance figure.** Every number a user sees traces to
`tax_engine.py`, `optimizer.py`, `payroll_breakdown.py` or
`penalty_exposure.py`. The LLM narrates those numbers and rephrases
already-decided compliance flags; it never decides one.

This is enforced by a numeric guard that rejects any model response containing
a figure not traceable to the data that call site supplied, plus a second
output-boundary layer that trusts no call site to have supplied a correct
allow-set. Before changing anything in `tax_engine.py`, `optimizer.py`,
`ai_layer.py` or `app.py`, read how the guard works, and run the suite after.

## Fixing a stored computed value: decide about pre-fix rows in the same design

`/api/submissions` computes a row once and stores the result; the Finance queue
and the export routes then **read stored values, not fresh ones**. So a
correctness fix ships clean for new rows and leaves historical rows silently on
the old, wrong basis.

This has now happened three times — `tax_basis` (D1-5), `treasury_basis` (D-T3)
and the CTC reconciliation (D-S2) — and the third was found by a *different*
session, while it was typing the response fields as optional. It is a standing
property of the write-once/read-many pattern, not a fresh consequence to
rediscover per fix.

**So: any correctness fix to a value that gets stored must contain an explicit
decision about pre-fix rows, in its own design document, before implementation.**
Not a section added afterwards when someone notices.

**The decision requires the affected population to be measured** (see *Measure
the population before ranking severity* below) **and "no flag" is a legitimate
answer.** Where to look, because the obvious store is not the only one:

- the Postgres `submission_rows` table, per tenant;
- **the pre-port SQLite `review_queue.db`** (git-ignored, still on disk), which
  `scripts/migrate_sqlite_to_postgres.py` would copy in verbatim, basis column
  absent;
- whether the affected field is stored at all — a stateless route's figures
  (`/api/batch-audit`) have no history to flag.

D-S2 measured zero affected rows in both stores and the set cannot grow, since
every row written after the fix is on the corrected basis. A flag with an empty
population is a badge that can never fire, and D1-4 §8.2 already rejected
flagging unaffected rows on the grounds that it teaches people to ignore the
flag. D1-5's population was not empty — 2 of the 5 SQLite rows carried employer
NPS — which is why the same question got the opposite answer. **The difference
was measured, not reasoned.**

## Measure the population before ranking severity

**Measure the actual affected population before deciding severity, urgency, or
whether a mitigation is warranted. A plausible severity argument is not
sufficient on its own.**

This is general — it is not about basis flags, and not about stored values. It
applies to any claim that something matters more or less than something else.

It reads as obvious and is easy to skip, because a severity argument usually
*sounds* like analysis. Two cases where it changed the answer:

- **D1's own recommendation.** A 36-case grid found no recommendation changes
  and the design said so. A 1,140-case sweep then found **111 changed cases**,
  every one of them missed. The grid was not wrong about the cases it covered; it
  was too coarse to see the effect, and the conclusion drawn from it was false.
- **D-S6.** The case for flagging pre-D-S2 stored rows was that the figure is
  user-facing advice, and so "a stronger case than the tax figures had." That is
  a ranking by argument. Measured, the affected population was **zero in both
  stores**, and the recommendation reversed to *no flag*. The same five SQLite
  rows gave D1-5 a non-empty population and D-S6 an empty one — same store, same
  question, opposite answers, and only the measurement distinguished them.

Corollaries worth stating, because each has gone wrong here:

- **Keep magnitude separate from population.** "Up to ₹3,61,670 wrong" and "how
  many rows are wrong" are different measurements, and quoting the first when
  asked for the second overstates without saying anything false.
- **Name where you looked.** A population measured in one store is a measurement
  of that store. D-S2 would have reported zero and been wrong if the pre-port
  SQLite file had held a matching row, and only D1's written inventory said to
  look there.
- **A measured zero is a decision, not a dismissal.** Record what would change
  it, so it does not become permanent by default.

## Claims in documentation must be checkable

The standing concern in this project is a claim that asserts its own
verification and is wrong. Two have been found: `(Act 30 of 2025)`, recorded as
fact without a Gazette check, and a README sentence reading "counted directly
from the test methods in the repo, not estimated" that had drifted from 150 to
615 while still inviting the reader to re-run and confirm.

**The test counts in `README.md` and `FINOS_PROJECT_BRIEF.md` are generated. Do
not correct one by hand** — run `python3 scripts/generate_test_counts_md.py`.
`tests/test_doc_test_counts.py` fails if the committed figures are not what the
generator produces, so a hand edit will be caught. It counts with unittest's own
loader, because parsing `def test_` undercounts by six (a deliberate TestCase
subclass in `tests/test_query_guard_citations.py` re-runs its parent's tests).
Adding a test file requires describing what it covers: the generator refuses to
run while any test file has no entry, because a bare number appended for an
undescribed file is how that section went wrong before.

For any other measured number, in descending order of durability:

1. **Generate it**, as above and as `compliance_rules.md` does, with a `--check`
   mode and a test asserting the committed copy matches. This is the only option
   that cannot rot.
2. **Delete it**, if the number is rhetorical. "The other 261 tests cannot catch
   this" became "the other tests cannot catch this" and lost nothing.
3. **Anchor it** to a commit a reader can actually fetch, if it is a verification
   claim that cannot be generated. Anchored, it can only become
   not-yet-re-measured rather than silently wrong.
4. **Pin it as historical**, if it records what was true then — dated, and named
   as such.

**Never refresh a stale number in place.** That is what guarantees a repeat: the
test count went 150 → 615 → 625 → 633 in a week, and each correction was already
out of date when it was pushed. Prefer an invariant that fails cheaply — the
per-file counts sum to the stated total, which caught a half-updated edit with no
suite run at all.
