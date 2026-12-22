# v1.0.2 release notes

A corrective patch release. It repairs published decimal values that their
witness points did not certify as upper bounds, clarifies two pieces of
descriptive prose, and strengthens the verification and integrity checking
around the corpus.

## Corrective patch boundary

This release changes published decimals and repository tooling.

It does not change the fixed configurations, certified lower bounds, upper
witness points, certifier sources, branch-and-bound method, or Taylor bounds. It
corrects decimal presentations of upper witness enclosures, the interval widths
derived from them, and related descriptive prose.

Only two kinds of value are arithmetically corrected: `rigorous_upper_witness`
and the `interval_width` derived from it. Nothing else in the result tables is
touched.

## Upper-witness decimal corrections

The published `rigorous_upper_witness` decimals had been rounded to nearest.
What an upper witness point certifies is that the minimum is at most the exact
potential at that point. Rounding that potential to nearest can move the decimal
*below* it, and that is what had happened: for eighteen of the forty-four
configurations the published decimal was smaller than the exact potential at
that configuration's own upper witness point, so the point did not certify the
decimal as an upper bound. `docs/errata-v1.0.1.md` says what is and is not known
about those decimals.

Those decimals are now rounded outward. Each correction is `+1` in the final
published digit — the smallest change at that precision that puts the decimal
at or above the exact witness potential. The
`interval_width` of the same rows follows from the corrected value and is
recomputed accordingly.

The affected configurations are:

```text
n=8   n=15  n=18  n=19  n=20  n=24
n=26  n=27  n=29  n=30  n=32  n=35
n=36  n=39  n=43  n=45  n=46  n=47
```

The remaining twenty-six published decimals were already at or above the exact
witness potential and are unchanged. They came from the same round-to-nearest
pipeline; in those rows the nearest-rounded result happened to lie above the
exact value. They were not produced by an outward-rounding procedure.

## Provenance wording corrections

The descriptive `symmetry_or_family` field of two configurations, n=15 and n=16,
did not match the exact symmetries of the published finite decimals. That field is
non-normative provenance prose; no bound depends on it, and no number changes
as a result of this correction. The exact invariance of every configuration
under the eight symmetries of the square is now computable directly with
`certificate_lib.exact_square_symmetries`.

`docs/errata-v1.0.1.md` keeps this clarification separate from the arithmetic
correction above, because they are defects of different kinds.

## Verification and integrity hardening

- A frozen corpus of 531 files, pinned to the objects of the `v1.0.1` release
  commit, is checked before anything else in both workflows. Inside a Git
  repository the authority is the release commit itself, read raw, with object
  replacement disabled on every read.
- One shared proof-output contract now governs live runs, the replay validator,
  the stored historical evidence and saved replays. A status-only or
  structurally incomplete stdout no longer qualifies as a successful run. A
  source-level proof-skipping rewrite that emits internally consistent fake
  measurements is prevented by the frozen-corpus Git-object anchor below; the
  output contract alone does not prove that `certify()` performed valid
  mathematics.
- The certifier entry-point check is structural rather than a count of calls.
- The result tables are build products of a single deterministic generator.
- Every upper witness point is checked to lie in the unit square.
- Replay output is re-derived from its own files, including per-record script
  digests and recomputed aggregates.
- Verification gates found weak by two independent reviews in October 2026
  were closed, merged at `4a8eb084eafb099952b3b9efb799e1208e74302e`: the
  release check inspects every stored replay record, `--expect-all` requires
  all 88 verifiers to certify, the proof counters must describe one bisection
  tree, and the asset builder requires both archive self-checks.
- The frozen certifiers are unchanged; three findings that would require
  changing them are recorded as proposals in
  `docs/certifier-change-proposals.md`.

`CHANGELOG.md` lists what a user has to do differently.

## Mathematical and claim boundary

Unchanged from `v1.0.1`:

- the certified lower bounds of all forty-four configurations;
- the fixed configuration coordinates, which remain exact finite decimals;
- the upper witness points;
- the exact certifier sources, all eighty-eight of them;
- the branch-and-bound method and the Taylor bounds it uses;
- the preserved historical replay evidence.

What this release establishes is what its certificates establish: for each
fixed configuration, a certified lower bound on the minimum potential over the
unit square, together with an upper witness value at a stated point. It does
not claim global optimality of any configuration, it is not an official record
of the underlying problem, and it makes no claim of exhaustive novelty.

Before publication, all eighty-eight exact certifiers are replayed in fresh
processes and the resulting artifact is independently validated. That full
replay is a precondition of the release, not a post-hoc check.

## Canonical assets

This release carries two canonical distribution assets.

```text
square-riesz-polarization-certificates-v1.0.2.zip
square-riesz-polarization-certificates-v1.0.2.zip.sha256
```

The `.sha256` companion records the canonical ZIP digest. GitHub's
automatically generated "Source code" archives are convenience downloads and
are not the canonical deterministic release assets.

The ZIP is produced by `scripts/build_release_assets.py` from the exact tag
target, uploaded to a draft Release, and downloaded again and checked before
publication. A publication attestation, a third asset recording the commit, the
CI runs and the digests, is postponed to a later version.

**Which builder counts.** A release build is valid only when the script that
executes is byte-identical to `scripts/build_release_assets.py` inside the exact
commit being archived. The builder reads that blob out of the target tree,
hashes it and hashes the file it is itself running from, and refuses before
producing anything if the two differ. Recording a blob id and a file digest is
not the same as requiring them to describe the same bytes.

**The digest is agreed before the tag exists.** A `v*` tag cannot be moved once
it is created, so the final tagged build is required to reproduce a digest
measured by an earlier build of the same commit made without the tag. A tagged
build with no expected digest is refused.

**The build record stays local.** The builder also writes `build-record.json`
beside the ZIP. It is not a release asset: it names the Git, Python and platform
versions of the machine that ran the builder.

**Delivery states.** The builder distinguishes a refusal from a durability
question. Exit `2` means this run published no output; a destination that was
already there is left as it was. Exit `3` means that an error or an interruption
occurred and that afterwards the destination exists, or that whether it exists
could not be determined; it is not something to retry automatically, and the
destination has to be checked by hand. Once the tag
exists, a defect in the content or the digest is repaired by a new patch
version, never by moving the tag.

**The draft's contents are counted, not assumed.** The draft Release must carry
exactly the two assets above before it is published.

**Where the commit point actually is.** `os.rename` finishes inside the C call,
and an interruption can arrive before the next Python statement records that it did. Wrapping the call alone is not enough: the
statement after the guard, and the success report after the helper returns, are
both after the output exists. The transaction therefore runs from the syscall to
the command's return, and the outcome is decided by inspecting the filesystem
rather than by a flag that may never have been set: only a definite absence is
reported as an absence, and an inspection that cannot answer is treated as
published.

**What is not claimed.** The builder is not interruption-proof. `SIGKILL`, a
process crash and a loss of power cannot be caught by any handler, and no code
here pretends otherwise. What is bounded is the *reporting*: no path prints
that nothing was published when something may have been.

**Where the digests live.** The distribution asset digests and sizes are
recorded in GitHub's own Release asset metadata, which you can confirm by
downloading the assets. They are not recorded in `PUBLICATION_STATUS.md`, and
not in these notes: an archive's digest
cannot be stated by a file inside that archive.

**What is authoritative, and what is not.** GitHub's generated Release
attestation binds the tag, the release commit and both assets, and the
release assets are what immutability protects. The release title and these notes
remain editable after publication, so they are human-readable description and
carry no integrity authority.
