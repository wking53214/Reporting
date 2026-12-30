# Follow-ups, 2026-12-30

Three read-only design notes and some loose threads left over from the STACK integration work. No code was changed in any
repository, and nothing here is approved for building. Labels: EXECUTED (run here), INSPECTED (read), UNKNOWN.

## Note 1: `observe-perceive` is behind on the gates it calls

**Update, 2026-12-30: option A was done and merged (`observe-perceive` #136).** The adapter now refuses to be built without
an authority check unless the caller passes a named demo switch, and the Gateway, Kernel and CCC pins moved. GEMS was not
moved (its newest commit requires an older kernel), nor was `requirements-demo.txt`, and the two examples use the demo
switch. The rest of this note describes the repository before that change.

Read at `observe-perceive` `a94976c`. Its test suite was not run for this note.

| Dependency | Pinned | Commits behind main | What changed in source (INSPECTED) |
|---|---|---|---|
| Governance_Gateway | `c507be7` | 75 | authority verifier hooks, PRODUCTION profile, errors refused instead of raised |
| Conservation_Kernel | `22764a4` | 18 | `verifier.py` only, plus CNS pin moves and docs |
| CCC | `3fbb480` | 3 | refuses a save over a changed state file, refuses removed text at machine write doors |
| CCCb | `9419341` | 19 | not reviewed (UNKNOWN) |
| GEMS | `f7d40fc` | 45 | not reviewed (UNKNOWN) |
| fortress-kernel | `d5a373c` | 0 | current |

**The finding.** `GatewayAdmissionAdapter()` builds `GovernanceGateway()` with no arguments, and `vertical_slice.py` and
`demo_why.py` use it that way. The pinned gateway predates both the verifier hook and the PRODUCTION profile, so it
has no way to check who granted an authority (INSPECTED). Run at both `c507be7` and current main `70092f9`, a default
gateway accepted an artifact with execute scope and a made-up authority (EXECUTED). Moving the pin alone fixes
nothing.

**Options.**

- **A (recommended).** Move the pins one repository per commit, running the suite each time. Then make the adapter
  require either a gateway the caller built or a named development flag, the way `make_ccc_system` records its choice.
  Cost: a breaking change to the adapter's constructor, and both examples need the flag.
- **B.** Move the pins only and document the open default. Cheaper, but the front door still accepts any authority.
- **C.** Leave it. These are examples and no running service is wired to them, so the risk today is that someone copies
  the pattern.

## Note 2: should WATCHER_MCU's model port move to UAI-2's provider clients?

Read at `WATCHER_MCU` `aa4802b` and `uai-2` `67b90f4`.

**Recommendation: no, not now.**

| The port needs | UAI-2 offers (INSPECTED) |
|---|---|
| optional system instructions | none: one user message |
| a model and output limit per call | front door fixed at 512 output tokens; the lower-level client sets its limit once, when built |
| an effort setting | none |
| model reported, finish reason, usage, refusal | all available |

Moving would first mean widening UAI-2's deliberately narrow interface, its specification, its conformance suite and
both implementations. The only gain is one fewer provider SDK. A code search found no importer of `watcher.port` outside
WATCHER_MCU (a search is not proof of none), which is a further reason not to spend on it. Revisit if UAI-2 adds system
instructions and a per-call limit for its own reasons.

## Note 3: signed approvals

See [signing_gaps.md](signing_gaps.md).

## Loose threads

- **Lasting record of spent one-time approvals: closed.** UAI-2 has file, SQLite and Postgres ledgers for decisions
  carried between processes, and refuses the two single-host ones under its production profile. 33 tests for the ledger,
  redemption and that refusal passed here (EXECUTED; the Postgres tests were not run). CNS's in-process `DecisionGuard`
  keeps its spent set in memory, and does not need more: a decision is proved by a random key made at process start, so
  after a restart an old decision is refused as not issued (EXECUTED with CNS main `40d7d92`: authorized in one
  process, pickled, refused in a second).
- **Production profiles: the `observe-perceive` adapter above does not use one.** A search of the repositories cloned
  for this note also found gateway constructions in a CNS chain script and an `observe-perceive` demo fixture. It is not
  an owner-wide check: most repositories were not cloned, and GitHub code search missed the adapter itself.
- **A revocation note for CNS, and a "scratch copy" answer: dropped.** Neither can be traced to anything concrete.
