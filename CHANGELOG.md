# Changelog

## Unreleased

## 1.0.2 — 2026-12-22

What a user of the results or the scripts has to know. No configuration, certifier, lower bound, witness point or stored replay changed. The development history is in pull requests #10, #11 and #14.

### Results

- The `rigorous_upper_witness` decimal of 18 of the 44 rows of `data/certified-results.csv` and `data/certified-results.json` is one unit larger in the last digit, and `interval_width` follows it. The earlier decimals had been rounded to nearest and lay below the exact value, so they were not upper bounds. If you copied these columns from v1.0.0 or v1.0.1, copy them again; `docs/errata-v1.0.1.md` lists the rows.
- The `symmetry_or_family` text of `n=15` and `n=16` no longer claims exact symmetries that the published decimals do not have. No number depends on it.

### Running the scripts

- Do not run the certifiers under `python -O` or with `PYTHONOPTIMIZE` set: it disables the `assert` statements they check themselves with. `verify_one.py` and `verify_all.py` now refuse to start that way.
- `verify_all.py --output-dir` needs a directory that is empty or does not exist yet.
- `verify_one.py` and `verify_all.py` count a run as certified on its complete proof output, not on a `CERTIFIED` line alone.
- `validate_replay_output.py --expect-all` fails unless every verifier in the replay is certified.
- The counter `certifier_assertions_verified` is now called `certifier_module_assertions_evaluated`.

### Editing the repository

- The two result tables are generated. Change their inputs and run `regenerate_certified_results.py --write`; edits by hand fail `--check`.
- The 531 files listed in `data/frozen-corpus-v1.0.1.sha256` must stay as they were in v1.0.1. `check_frozen_corpus.py` fails otherwise; `docs/frozen-corpus.md` says how to propose a change.
- `.gitattributes` turns line-ending conversion off, because `SHA256SUMS` is checked against the bytes of the working tree.

### Downloads

- The Release has a third asset, `square-riesz-polarization-certificates-v1.0.2.publication-attestation.json`. It records the commit, the CI runs and the digests of the ZIP and its `.sha256` file, and contains the record of the build. You do not need it to use the results.

## 1.0.1 — 2026-07-30

- Preserve all 44 fixed configurations, 88 exact certifiers, certified lower bounds, and existing mathematical replay evidence from v1.0.0 without change.
- Correct and clarify publication dates, citation metadata, claim boundaries, local-minimum data scope, and the distinction between certificate reproduction and exploratory-search reproduction.
- Add the original problem statement, primary-source attribution to Erich Friedman's record board, non-affiliation language, and the distinct `n=36` external-submission and `n=52` public-corpus scope boundaries.
- Add methodology, references, security guidance, Issue and PR templates, and Dependabot configuration.
- Introduce a scoped 545-file integrity manifest for the exact certificate and reproducibility corpus, with deterministic regeneration and strict completeness checks; protect the complete published snapshot separately with the Release ZIP SHA-256.
- Harden permanent GitHub Actions workflows and update `actions/checkout` and `actions/setup-python` to v7.
- Keep the README attribution under the GitHub handle rather than displaying a real name.

## 1.0.0 — 2026-07-29

- Published the canonical public structure for 44 certified fixed configurations.
- Included two exact-rational certifiers per configuration, for 88 certifiers total.
- Completed a fresh clean-room replay of the public repository: 88/88 `CERTIFIED`.
- Added complete replay logs, machine-readable summaries, provenance, licenses, and release checks.
- Kept official/submitted/internal states distinct and excluded private correspondence and third-party images.
