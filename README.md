# Reporting

Written-up analyses. Two of the five folders (`compas/` and `model_probe/`) carry code to reproduce them. The other three (`watcher_providers/`, `wrap_up_2026-11-14/` and `followups_2026-12-30/`) are written records with no code in this repository.

| Folder | What it is |
|---|---|
| [`compas/`](compas/README.md) | ProPublica's public COMPAS recidivism data run through the `interconnected_zeta`, `interconnected_beta` and `interconnected_delta` pipeline, with delta's four-fifths screen checked against explicit reference groups and matched flag rates. Includes what the screen does and does not show. |
| [`model_probe/`](model_probe/README.md) | A test harness that sends ASSAY's specimens to models from Groq, Gemini and Cloudflare and scores each answer against the answer ASSAY already records. Not part of the stack. |
| [`watcher_providers/`](watcher_providers/README.md) | A live test of the Watcher's Groq, Gemini and Cloudflare narrators on one record with a trap in it, and what each model did. |
| [`wrap_up_2026-11-14/`](wrap_up_2026-11-14/README.md) | The day's work in one place: what was asked, built, reverted, learned and left open, with pointers to the evidence. |
| [`followups_2026-12-30/`](followups_2026-12-30/README.md) | Design notes (`observe-perceive` pins, the Watcher port, open questions on signed approvals) and loose threads closed out. |

Each folder has its own README with run instructions, results and limits.

## Role Within ≡TACK

- **What it is.** A collection of written analyses, two of them with code to reproduce them (see the top of this file), not a library and not part of the stack's runtime.
- **Authority matrix.** Evaluation, and in part policy definition, evidence generation and evidence verification, all inside its own analyses: `compas/` applies a hand-chosen rule and delta's four-fifths screen to a public dataset, and `model_probe/` scores model answers against the answers ASSAY records, saves each run, and can score saved answers again. None of this gates, enforces or authorizes anything in ≡TACK. A text search of local clones of the library's other repositories (their `main` branches as last fetched, searched 2026-12-10) found no code that imports or runs anything here; the mentions found are prose in BURNISH, OBSERVE (`RECONCILE_UPSTREAM_PLAN.md`), WATCHER_MCU and p3-2-governance-research docs and in saved chat histories, plus one string label in `burnish/criteria.py`. It consumes other repositories (the interconnected_zeta, beta and delta packages, ASSAY's specimens) as inputs to its analyses. No code here reads WATCHER_MCU: `watcher_providers/` is a written record of a test of it.
- **Does not own.** Any of those repositories' behavior. Findings here describe one run of one analysis and are not guarantees about them.
- **Depended on by.** No importer found (see the search above). Not a proof that no private consumer exists.
- **Verified versus declared.** `compas/` and `model_probe/` have test suites that were run for this README (REPORTED: run 2026-11-15 at `a6c77aa`, no stored output, Python 3.13: `compas` 62 passed, 2 skipped, which matches its own README for a run without the cached dataset; `model_probe` 6 passed). The live model results in `model_probe/` and `watcher_providers/` were not re-run (they need provider keys that are not available here), so they are REPORTED only. `wrap_up_2026-11-14/` is a narrative and was not re-checked.
- **Pins (moved 2026-12-28).** `compas/requirements.txt` pins interconnected_delta, interconnected_zeta and interconnected_beta at `b9d4d09`, `4435b10` and `781a816`, the heads of those repositories' `main` branches on 2026-12-28 (each commit is dated 2026-12-23). With the dataset downloaded once, on Python 3.11, 3.12 and 3.13, the example prints the figures in `compas/README.md` and its 64 tests pass (EXECUTED 2026-12-28). Later commits in the three repositories are not checked. History: until that day the file pinned commits dated 2026-09-28 (150, 77 and 98 commits older), and code changed in all three since (VERIFIED from their histories). On 2026-12-10 those pins were 146, 70 and 94 commits behind the heads of that day (`fd00b0f`, `76ce1e3`, `62723fd`). The comment in that file once said later commits were README-only, which was false. The example printed the same report, and its 64 tests passed, at the old pins and at the latest versions of 2026-11-18 (REPORTED, with the dataset downloaded once; no stored output). Since 2026-11-22 (`3f16145`) interconnected_beta has refused lock results evaluated outside its engine, which is what the example handed it, so at these same three heads the example stopped with an error, while at the old pins it printed the figures and its 64 tests passed (EXECUTED 2026-12-23, with the dataset), and this note said to use the old pins. On 2026-12-28 the example was changed to let beta evaluate the locks itself and the pins moved; its report is byte-identical to the report at the old pins (EXECUTED). The commits between the old and new pins were not read for the move; the evidence is those runs.
- **Data source.** The COMPAS file is not in this repository. `compas/compas_data.py` downloads it from ProPublica's public `compas-analysis` repository on GitHub the first time the example runs, checks it against a pinned SHA-256, and caches a reduced copy that git ignores. The Apache-2.0 license here covers this repository's code and text, not that data. The source repository has no license file in its top folder (INSPECTED 2026-11-18), and the terms for reusing the data are UNKNOWN. The raw file holds personal details of real people; `compas/README.md` says how that is handled.
- **Other file.** `MOVED_Elegant_v1.md` is a pointer note: the Elegant criteria moved to the Streamline repository, and the change governor lives in the Elegant (Warden) repository.

## Quick start

Checked 2026-12-09 in a fresh Python 3.13 environment. Each folder's own README has the full instructions.

```bash
pip install --no-deps -r compas/requirements.txt   # pinned delta, zeta, beta
pip install pytest                                  # only to run the tests
python compas/run_compas_audit.py                   # downloads the data once (needs network), prints the report
python -m pytest compas/tests                       # 62 passed, 2 skipped without the cached dataset
python -m pytest model_probe/tests                  # 6 passed
python model_probe/probe.py --controls --assay PATH_TO_ASSAY   # no model, no network
```

`PATH_TO_ASSAY` is a checkout of the ASSAY repository (`git clone https://github.com/wking53214/ASSAY`). `probe.py` also reads it from the `ASSAY` environment variable, and otherwise looks in `../../ASSAY` from the current directory.

## Evidence by folder

| Folder | Reproducible here | Status |
|---|---|---|
| `compas/` | Yes, with network for the first dataset download | REPORTED (tests and example run 2026-12-09, no stored output) |
| `model_probe/` scorer and controls | Yes, with an ASSAY checkout | REPORTED (tests and controls run 2026-12-09, no stored output) |
| `model_probe/` live model results | No, needs provider keys | REPORTED |
| `watcher_providers/` | No, needs provider keys and the Watcher | REPORTED |
| `wrap_up_2026-11-14/` | No, a narrative | REPORTED |

## Secrets and network

No key is stored in this repository. `model_probe/probe.py` reads `GROQ_API_KEY`, `GEMINI_API_KEY`, or `CLOUDFLARE_API_TOKEN` with `CLOUDFLARE_ACCOUNT_ID` from the environment, and only for a live run (the `--controls` run needs none). It contacts `api.groq.com`, `generativelanguage.googleapis.com` and `api.cloudflare.com`. `compas/compas_data.py` contacts `raw.githubusercontent.com` once, to download ProPublica's file. That URL names the `master` branch, which can change; a changed file fails the pinned SHA-256 check and the run stops with nothing saved. A live `model_probe` run writes its rows and raw answers to `runs/` under the current directory (`--out` changes this); `runs/` is not git-ignored. The tests make no network calls.

## CI

`.github/workflows/tests.yml` runs the `compas/` and `model_probe/` tests on Python 3.11, 3.12 and 3.13 for every pull request and every push to `main`. It does not download the COMPAS dataset (two tests skip without it), run the audit example, or call a live model. `watcher_providers/` is not tested.
