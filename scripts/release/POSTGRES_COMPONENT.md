# PostgreSQL component qualification

Application releases use the reviewed native digests in
`infra/images/postgres-component-lock.json`. They do not rebuild or republish
PostgreSQL. Both PostgreSQL and the pgBackRest repository host use this runtime.
A release never recreates them: until the running digest changes, the executor
refuses a release that carries another digest, even when application changes are
limited to documentation or tests.

The selector fingerprints the closed PostgreSQL Dockerfile/input tree, executable
bits and build-context policy. It refuses mutable bases, unsupported build args,
external COPY inputs, symbolic links, unknown metadata and unexpected platforms.
It also refuses recipe text whose instruction boundaries BuildKit could read
differently: parser directives, heredocs, control or invisible characters
(including CR, so the recipe is LF only), a continuation token that does not
follow whitespace, and COPY words that carry quotes or escapes.
The composite action verifies the successful source run and its exact retained
native artifact through authenticated GitHub APIs. A sparse checkout of the
source commit must produce the same fingerprint as the current inputs. Registry
pull, native platform inspection and OCI transport must retain the locked digest.
AMD64 additionally exercises the existing receiver import and sender selection;
the production receiver remains AMD64-only.

Current scanners, SBOM/license checks, privilege tests and restore/PITR drills run
on the selected runtime in each native image job. Reuse does not waive those
checks. A fixed vulnerability can block the selected image; update and qualify
the component explicitly rather than suppressing the result.

## Initial baseline and updates

The initial lock is anchored to publication39885198914, commit
`ebad1ec9c272d3631fed4207f65e5edf3ceb86a0` (#228). Its AMD64 digest is
`d32f8c4408e804bf8b57583c6fdfb8935380e6326bcc7ccb7397b1f386ada06c`.
The hub observed that digest on the current VPS. This records the source of the
candidate pin; it is not authorization to change a running service. A fresh
runtime/configuration preflight must still establish that the pin matches the
actual database and backup at rollout time. Never recreate them to return to an
older diagnostic baseline.

To update a component, qualify its exact native image digests and authenticated
source inputs first, then review a lock update with the applicable DB/pgBackRest
compatibility, backup/WAL/restore evidence and coordinated maintenance decision.
The running digest changes only through the administrative swap in
`docs/operations/deploy.md` ("Troca do digest do PostgreSQL"), for the same major,
catalog, pgBackRest and collation. Production and the lock must change in the same
window, because each side refuses the other's digest.
Changing runtime inputs makes application publication fail before transport;
there is no fallback build. A cache hit is not component identity.

## Qualification record — 2026-12-03

Candidate `ddd6c2b7dc957823eb1d748dc923953cc2102781` updates only the existing
Kerberos and zstd distribution packages, preserving PostgreSQL 18.6, pgBackRest
`2.59.3-1.pgdg13+1`, the immutable base and the other reviewed runtime inputs.
Both native SBOMs contain `libgssapi-krb5-2`, `libk5crypto3`, `libkrb5-3` and
`libkrb5support0` at `1.21.3-5+deb13u2`, and `libzstd1`/`zstd` at
`1.5.7+dfsg-1+deb13u1`.

[Qualification 47090524954, attempt 1](https://github.com/BipoXDXD/duora/actions/runs/47090524954/attempts/1)
completed successfully in `qualify` mode. The workflow and scripts came from
main `428be17a0839b14ea060b8d510b85e6926cdd2ba`, with `workflow_dispatch`; the
publication commit is the candidate above. The recorded runtime fingerprint is
`sha256:839ae2ad261e311eb1a02fc68e93e52d0e6a3ae352fcc84b5e446d8167a7b740`.

| Native platform | Locked image digest | Retained artifact ID | Artifact ZIP SHA-256 |
|---|---|---|---|
| `linux/amd64` | `sha256:25c3903b48cd621311dbd09ef8efde5fe48c300eda621b8ed31d11c5a1e8ed34` | `15712540112` (`release-amd64-1`) | `dc55b7e8c5031573d797c201b78a32300f4ddbb425bb80735a2851c08127d7d9` |
| `linux/arm64` | `sha256:3d389fb31c0f0bc84fd94d46b84737f4c02aaddfb40115c62387eea83e53912a` | `15711421052` (`release-arm64-1`) | `394b18c5b5d5e1c999451c3b5f280cc3ace4aab8c9f60149d5d225f63a00e063` |

Both artifacts expire at **2027-03-03 10:53:24 UTC**. Their authenticated ZIP
digests, publication identities and fingerprints were checked, and registry
metadata confirmed single native manifests, the expected platforms and the
repository source label. Each ZIP retains `candidate-recipe.json`,
`publication.json`, `restore-drill.txt` and `sbom-postgres.cdx.json`.
The successful native job logs establish pgBackRest 2.59.3, four observer tests
per architecture, restore/PITR and the fixable HIGH/CRITICAL Trivy gate without
an ignorefile. They are not a separate image license audit. The retained drill
receipts record timeline 2 without a repository gap; observed RPO/RTO were
55.9/12.7 seconds on AMD64 and 55.2/13.6 seconds on ARM64, for those drills only.

The final lock commit must descend from this exact candidate, and the PR must
use a **merge commit**, never squash or rebase. Qualification does not replace
the lock PR's application-image gates. Recording these reviewed digests does
not change a running database or backup service: runtime and operational lock
replacement remain subject to the separate coordinated administrative swap.

## Qualification workflow

`.github/workflows/qualify-postgres.yml` is the only workflow that builds this
component. It accepts only `workflow_dispatch` from `main`, with the full SHA in
`candidate_commit` and `mode` set to `qualify` or `renew`. Workflow code, scripts
and the compose file come from `main`. The candidate contributes a credential-free
sparse checkout of `/.dockerignore` and `/infra/images/postgres/`. Candidate code
runs in two ways only: its Dockerfile inside `docker buildx build`, and the
resulting image, which the gates start as containers.

- `qualify` validates the candidate recipe, builds with `--provenance=false
  --sbom=false`, because an attestation would produce an index that the transport
  refuses, and pushes one native manifest under a `qualify-*` tag. The digest is
  referenced through the lock only; failed runs can leave an unusable tag behind.
- `renew` never builds. It requires `candidate_commit` to equal the lock's
  `source_commit`, then pulls and verifies the locked digest.
- Both modes run `pgbackrest version`, `DatabaseObserverImageTests`, the restore
  drill, Trivy and the SBOM, then retain `release-<arch>-<attempt>` for 90 days.
  `candidate-recipe.json` holds the fingerprint for the lock update.

In `qualify`, Trivy runs without `--ignorefile`, so a `.trivyignore` exception on
`main` cannot hide a finding in a new image. In `renew`, Trivy reads the reviewed
`.trivyignore` of the `main` checkout, never a file from the candidate, so a
running digest can be renewed under a valid exception, as a release would accept
it. There is no separate license evaluation of the image SBOM in this workflow.

`AppRolePrivilegesTests`, `MigratorPayloadImageTests` and
`RuntimeContinuityLabTests` need application images, so they do not run here. The
`images` job of the lock pull request runs all three, with different reach:
`AppRolePrivilegesTests` is the only one that exercises the locked digest,
`MigratorPayloadImageTests` inspects only the migrator image, and the continuity
lab builds its v1 phase on the frozen digests of `runtime_guard.py`, then ends by
swapping to the reviewed target in `scripts/deploy/fixtures/postgres-swap-target.json`
through the real executor command. The fixture preserves the historical swap
pair; its target was qualified from candidate `a7c1f9f1` in publication run
`43372869832`. Its origin, target and publication metadata are independent of the
current component lock. Advancing that lock does not update the frozen pair,
requalify its images or extend its recorded proof retention.

`scripts/backup/restore_drill.py` runs its main restore/PITR drill with the image
supplied via `--image`. After a successful run and cleanup without `--keep`, it
invokes `scripts/deploy/postgres_swap_bench.py` with `--mode pitr`. That separate
swap/PITR stage starts from the current lock and selects a different digest from
the frozen fixture: its target, or its origin when the lock already names the
target. It fails if there is no different digest. The continuity lab
still exercises the legacy-to-fixture path above. These checks establish the
paths they actually exercise in disposable infrastructure; the historical proof
does not establish an operational swap to a newly qualified component. A new
qualification and lock selection do not replace the separately reviewed
compatibility evidence and coordinated administrative swap required above.

The lock binds this path differently from a release publication. The run's
`head_sha` is the `main` commit, so `validate_origin` requires `head_branch ==
main` and `workflow_dispatch`, and binds through `publication.commit`. The
publication holds only `postgres`, has no `ciRun`, and `select-proof` receives
`--run-json` to compare the artifact with the authenticated run. On this path
only, the composite action also asks GitHub whether the run's `head_sha` is in the
history of `refs/heads/main`, because `head_branch` alone cannot tell a tag named
`main` from the branch, and whether `source_commit` is in the history of the
checkout, so the lock never depends on a commit that can be collected. On AMD64 the
transport still exercises the receiver import, but `send.requested` needs five
roles and stays out: the evidence records
`receiver_import_and_sender_selection_verified: false` with `sender_scope`.

Merge the lock PR with a merge commit, never by squash or rebase. The candidate
commit lives only on the PR branch, so either of those drops it from the history
of `main`. The PR stays green, because its merge ref still contains the commit,
and every `images` job on `main` then fails closed. `main-protegida` allows all
three methods, so this depends on the person merging.

Re-run all jobs, never only the failed ones. The lock names one attempt, so a
partial re-run leaves one architecture without its artifact and fails closed.

## Retained proof expiry

Native publication artifacts have 90-day retention. The selector refuses missing,
expired, duplicate or incomplete source proof even if GHCR still holds the image.
This keeps production unchanged but blocks a new publication. Review the source
artifact expiry before planned releases and qualify renewal at least 14 days
before expiry. Renewal uses `mode: renew` above and must again bind source commit,
runtime fingerprint, native digest/platform, scans, SBOM and restore/PITR evidence.
It does not permit an unreviewed digest change or an automatic runtime replacement.
Record renewed source/run/artifact identities in the reviewed lock; do not bypass
expiry or silently select the latest successful workflow.

## Limits and pending executor work

This component change does not by itself prove an interruption-free application
deployment. The current executor still pauses the worker and replaces application
containers. The separate reviewed executor/payload work must prevent DB/backup
mutations, deliver the current reconciliation SQL independently of the frozen
runtime, and qualify runtime continuity, failure/retry and a concrete compatible
application rollback artifact in disposable Actions infrastructure. #226 stays
held until those prerequisites, the installed executor rollout and the explicit
coordinator handoff have passed. No local Docker, production installation,
OpenClaw action, data restore or old-VPS removal is part of this PR.
