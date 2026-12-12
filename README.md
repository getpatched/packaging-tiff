# TIFF packaging

The current Bookworm recipe targets Debian 12 amd64 security source `4.5.0-6+deb12u5`, with candidate version `4.5.0-6+deb12u5+getpatched1`. It retains the existing GetPatched CVE-2025-61144 backport. The vendor source now carries the CVE-2026-12912, CVE-2026-18495, and CVE-2026-52490 fixes. The new candidate requires fresh verification of the exact installed baseline, patched package, and scans. [DLA-4964-1](https://security-tracker.debian.org/tracker/DLA-4964-1)

## Historical verification

Bookworm `+getpatched5` is a hosted-verified development candidate for CVE-2026-18495 on Debian Bookworm amd64. Run [41604393283](https://github.com/getpatched/platform/actions/runs/41604393283) passed the exact installed baseline and patched regressions, 99 upstream tests, the package-aware before/after scan, consumer check, advisory comparison, and isolated signed APT client. The candidate is verified, but no repository publication is enabled. Raw Trivy 0.70.0 still reports the four configured TIFF CVEs after patching because its database lacks GetPatched fixed-version data; this remains a production release blocker. Evidence and limitations: [EVIDENCE.md](EVIDENCE.md). No Trixie, Ubuntu, or arm64 claim is made.

These are unreleased development candidates, not production release claims. Focal `+getpatched2` has hosted evidence for CVE-2025-61144. Bookworm `+getpatched4` passed run 41584790178 for CVE-2026-12912. Bookworm `+getpatched5` passed final hosted run 41604393283 for CVE-2026-18495. In that run, the exact installed baseline reproduced the truncated-allocation invalid read under Memcheck; the patched package rejected the oversized allocation before reading with zero Memcheck errors. The Debian upstream suite passed 99 tests, and the consumer check, isolated signed APT client, advisory comparison, and package-aware scan passed. The TIFF-only scan cleared the four configured Bookworm TIFF CVEs; the full package scan retained unrelated Expat CVE-2026-117610. Raw Trivy 0.70.0 still reports all four TIFF CVEs after patching, so production release remains blocked pending reconciliation. The final report sets `candidateVerified=true`, `verificationChecksPassed=true`, and `releaseEligible=false` because publication is disabled. Bookworm's advisory mapping is CVE-2025-61144, CVE-2026-52490, and CVE-2026-18495 to `libtiff-tools`, and CVE-2026-12912 to `libtiff6`. Debian Bookworm amd64 is the only target added for CVE-2026-18495; no Trixie, Ubuntu, or arm64 claim is made. Prior Debian `+getpatched3` and Trixie candidates have their own run evidence and retain the same raw Trivy caveat.

The Focal build also produces `libtiff5` so `libtiff-tools` can install with its matching, versioned runtime dependency. The historical Bookworm advisory scan scoped CVE-2025-61144, CVE-2026-52490, and CVE-2026-18495 to `libtiff-tools` and CVE-2026-12912 to `libtiff6`.

CVE-2025-61143 is not selected for these pinned targets. The exact hosted baselines failed `loadImage` and exited before the debug cleanup marker, with zero Memcheck errors. Upstream's v4.5.0 and v4.7.0 `tiffcrop` sources call `exit(EXIT_FAILURE)` at that failure site before cleanup. Ubuntu and Debian trackers still list the source versions as affected, so this is an applicability conflict, not a claim that the CVE is fixed or not affected. The reference patch remains in `patches/` for review, but no target applies it; re-enable it only after an exact package baseline reproduces the CVE path.

## Repository structure

- `package-manifest.json` indexes separate target recipes.
- `targets/<distribution>/<codename>-<architecture>.json` pins the distro source descriptor and archives, exact source and output versions, changelog, binaries and patch selection.
- `patches/` holds DEP-3 backports. `patches/metadata.json` records target applicability, upstream commit, CVE, patch checksum and regression evidence. The active recipes apply the CVE-2025-61144 fix that bounds the debug sample dump loop. The CVE-2025-61143 guard remains an unselected reference candidate because its failure path has not reproduced on these exact package baselines.
- `tests/fixtures/` contains a one-pixel, nine-sample separate-planar TIFF used for the CVE-2025-61144 sample-bound check. The malformed-input probe for CVE-2025-61143 is retained as an applicability investigation, not as passing regression evidence.
- `LICENSES/` preserves upstream and distro copyright and license notices.

Each target has an independent pinned build container, archive snapshot and scanner ecosystem (`Debian:12` or `Debian:13` for Debian) in `getpatched/platform/packages.json`. Debian profiles are currently build/scan candidates only; platform repository publication remains off. The descriptor and source payload hashes were checked against signed distro source indexes, but individual `.dsc` uploader signatures have not been separately verified.

## Patch and version policy

The active recipe backports upstream [commit 88cf9db](https://gitlab.com/libtiff/libtiff/-/commit/88cf9dbb48f6e172629795ecffae35d5052f68aa), which caps a level-2 debug dump loop at `MAX_SAMPLES`, matching the fixed capacity of its sample-buffer array (CVE-2025-61144). Trixie and the historical Bookworm `+deb12u4` recipe carry target-specific backports of the `tiffcrop` subdivision-count guards from upstream security-fix [commit b04e935](https://gitlab.com/libtiff/libtiff/-/commit/b04e935cb6242f22cc8b63c99a372cf3ea825e4e) for CVE-2026-52490. The active Bookworm recipe inherits this fix from Debian. The CVE-2025-61143 reference patch guards `TIFFFileName(out)` in a later cleanup path and remains unselected.

The output preserves the complete distro source version and appends `+getpatchedN`, where `N` is the target's release serial. Focal uses `+getpatched2` for CVE-2025-61144, and Trixie uses `+getpatched3` for CVE-2025-61144 and CVE-2026-52490. Bookworm starts at `+getpatched1` on the new `+deb12u5` base. Each further patch on the same base increments that target's serial. A changed distro source requires a separately pinned target and fresh applicability evidence.

## Build and verification

[Package CI](https://github.com/getpatched/packaging-tiff/actions/workflows/package-ci.yml) runs on pushes to `main`, `getpatched/focal`, `getpatched/debian-bookworm`, and `getpatched/debian-trixie` and builds the targets pinned at the pushed branch tip. It runs the configured tests, verifies exact binary installation and source retrieval through a temporary signed APT repository, and retains build inputs and paired scan evidence. Release verification and publication use the separate Platform workflow.

The platform build runner downloads the exact `.dsc` and source archives, applies the selected backports to distro packaging, and builds target-specific Debian source and binary packages. Historical runs on Bookworm `+deb12u4` and Trixie recorded the installed baseline and patched checks, including the `tiffinfo` consumer check. Raw Trivy findings still block release of the previously tested candidates. The `+deb12u5` Bookworm candidate needs its own build, installed checks and scans. See [EVIDENCE.md](EVIDENCE.md) for run links and scanner details.

Local Platform verification for Focal and Trixie (from a checkout with the platform repository alongside it):

```sh
python3 platform/scripts/build-package.py --source packaging-tiff --target ubuntu-focal-amd64 --output build/tiff-focal
python3 platform/scripts/build-package.py --source packaging-tiff --target debian-trixie-amd64 --output build/tiff-trixie
```

Bookworm uses Package CI with the two exact archive imports in `ci/debian-bookworm-amd64/archive-snapshots.json`. Platform verification requires the proposed Bookworm source version and archive imports to be reflected in Platform policy first. These checks do not publish packages.

## Licensing

GetPatched-authored recipe metadata, patches, tests and documentation are MIT-licensed. Upstream TIFF and distribution packaging retain their own copyrights and licenses; preserve the notices in `LICENSES/` in every source and binary distribution.
