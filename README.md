# GetPatched recipe: TIFF

GetPatched maintains selected, tested public Ubuntu and Debian package updates. This repository contains recipe metadata, patches, and regression inputs; it does not duplicate the full upstream source tree.

Package CI tests the target distribution and architecture in Linux containers. The containers share the runner kernel. This recipe has no kernel-specific test matrix. [GetPatched support scope](https://github.com/getpatched/platform/blob/main/docs/project-policies.md#support-scope)

[Package manifest](package-manifest.json) · [Patch metadata](patches/metadata.json)

## Public amd64 releases on 14 December 2026

| Target | Public binaries | Evidence | Fixed in `libtiff-tools` |
| --- | --- | --- | --- |
| Ubuntu Focal | [`4.1.0+git191117-2ubuntu0.20.04.14+getpatched2`](https://github.com/getpatched/packaging-tiff/releases/tag/getpatched/ubuntu-focal-amd64/4.1.0+git191117-2ubuntu0.20.04.14+getpatched2) | [Recipe](https://github.com/getpatched/packaging-tiff/tree/274ab555ed19a9afe95bc93c30067a1b1e02c0f1) · [OpenVEX](https://getpatched.dev/vex/49071853680.json) | CVE-2025-61144 |
| Debian Bookworm | [`4.5.0-6+deb12u5+getpatched1`](https://github.com/getpatched/packaging-tiff/releases/tag/getpatched/debian-bookworm-amd64/4.5.0-6+deb12u5+getpatched1) | [Recipe](https://github.com/getpatched/packaging-tiff/tree/ea3b6a4d6cd41f670d9326a528bfecfccf567237) · [OpenVEX](https://getpatched.dev/vex/49081658157.json) | CVE-2025-61144 |
| Debian Trixie | [`4.7.0-3+deb13u3+getpatched3`](https://github.com/getpatched/packaging-tiff/releases/tag/getpatched/debian-trixie-amd64/4.7.0-3+deb13u3+getpatched3) | [Recipe](https://github.com/getpatched/packaging-tiff/tree/40971b7eb8064d613aa3ab5ebf9658969253824f) · [OpenVEX](https://getpatched.dev/vex/49071861821.json) | CVE-2025-61144, CVE-2026-52490 |

All three releases passed [installation and source retrieval from signed public APT](https://github.com/getpatched/platform/actions/runs/49378175449).
Use the [release directory](https://getpatched.dev/releases) for current availability and install instructions. The linked recipe commits identify the exact inputs used for each build. Files on the default branch may describe an earlier revision.

The claims apply to `tiffcrop` in `libtiff-tools`. Matching runtime packages (`libtiff5` on Focal and `libtiff6` on Debian) are shipped to satisfy dependencies. No library fix or fix for CVE-2025-61143 is claimed. Bookworm moved to Debian's `4.5.0-6+deb12u5` base. Its current claim covers only CVE-2025-61144.

[Verify the signed assessments](https://github.com/getpatched/platform/blob/main/docs/scanner-assessments.md) with the [signature bundle](https://getpatched.dev/vex/bundle.json). The reviewed Debian builds retain two and four raw matches respectively for the selected advisories. The [Bookworm](https://github.com/getpatched/platform/pull/425) and [Trixie](https://github.com/getpatched/platform/pull/426) promotions each required an exact review, installed checks and signed vendor comparison. Earlier development runs [41553176585](https://github.com/getpatched/platform/actions/runs/41553176585) and [41554198692](https://github.com/getpatched/platform/actions/runs/41554198692) predate those releases.

## Repository structure

- `package-manifest.json` indexes separate target recipes.
- `targets/<distribution>/<codename>-<architecture>.json` pins the distro source descriptor and archives, exact source and output versions, changelog, binaries and patch selection.
- `patches/` holds DEP-3 backports. `patches/metadata.json` records target applicability, upstream commit, CVE, patch checksum and regression evidence. The active recipes apply the CVE-2025-61144 fix that bounds the debug sample dump loop. The CVE-2025-61143 guard remains an unselected reference candidate because its failure path has not reproduced on these exact package baselines.
- `tests/fixtures/` contains a one-pixel, nine-sample separate-planar TIFF used for the CVE-2025-61144 sample-bound check. The malformed-input probe for CVE-2025-61143 is retained as an applicability investigation, not as passing regression evidence.
- `LICENSES/` preserves upstream and distro copyright and license notices.

Each target has an independent pinned build container, archive snapshot and scanner ecosystem (`Debian:12` or `Debian:13` for Debian) in `getpatched/platform/packages.json`. The descriptor and source payload hashes were checked against signed distro source indexes, but individual `.dsc` uploader signatures have not been separately verified.

## Patch and version policy

The exact release commits above record the selected patches. All three builds include a backport of [the upstream CVE-2025-61144 change](https://gitlab.com/libtiff/libtiff/-/commit/88cf9dbb48f6e172629795ecffae35d5052f68aa). Trixie also includes a backport of [the CVE-2026-52490 change](https://gitlab.com/libtiff/libtiff/-/commit/b04e935cb6242f22cc8b63c99a372cf3ea825e4e).

Preserve the complete distribution source version and append `+getpatchedN`. Increment the serial for further changes on the same base. A changed distribution source needs a new pin and fresh evidence. Confirm scope for every new version.

## Build and verification

[Package CI](https://github.com/getpatched/packaging-tiff/actions/workflows/package-ci.yml) runs on pushes to `main`, `getpatched/focal`, `getpatched/debian-bookworm`, and `getpatched/debian-trixie` and builds the targets pinned at the pushed branch tip. It runs the configured tests, verifies binary installation through a temporary signed APT repository, and retains build inputs and paired scan evidence. Release verification and publication use the separate Platform workflow.

The Platform build runner checks the source, builds the target packages and verifies the installed result. For a new release, follow [release on merge](https://github.com/getpatched/platform/blob/main/docs/release-on-merge.md) and review any scanner discrepancy against the new build. Earlier decisions apply only to their exact evidence.

Local recipe validation (from a checkout with the platform repository alongside it):

```sh
python3 platform/scripts/build-package.py --source packaging-tiff --target ubuntu-focal-amd64 --output build/tiff-focal
python3 platform/scripts/build-package.py --source packaging-tiff --target debian-bookworm-amd64 --output build/tiff-bookworm
python3 platform/scripts/build-package.py --source packaging-tiff --target debian-trixie-amd64 --output build/tiff-trixie
```

The output is a local candidate only; this recipe does not enable or perform publication.

## Licensing

GetPatched-authored recipe metadata, patches, tests and documentation are MIT-licensed. Upstream TIFF and distribution packaging retain their own copyrights and licenses; preserve the notices in `LICENSES/` in every source and binary distribution.

[![advertisement](https://ads.servead.net/i/350f5002-627f-4faa-9b98-e465ea76fa4c.svg)](https://ads.servead.net/c/350f5002-627f-4faa-9b98-e465ea76fa4c)
