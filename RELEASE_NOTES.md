# authentik 2026.8.7 — ReadyStack release `2026.8.7-CE-ubuntu24.04-r4`

Generated 2026-12-09 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/authentik:2026.8.7-CE-ubuntu24.04-r4` (linux/amd64). Index digest `sha256:17754911affab9a3854966f4cd936445550e4069297bfca8d943b8f279dcd233` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:da2554f3dd66e36d34d0398f85faf608a195736f600aeb6ace6fea22179bd7aa` [`TARGET_DIGEST.txt`].
- **Upstream:** authentik 2026.8.7 built from source at `version/2026.8.7` of https://github.com/goauthentik/authentik — upstream notes: https://github.com/goauthentik/authentik/releases/tag/version/2026.8.7 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `authentik`.
- **Build:** `source-rebuild-python`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `2026.8.7-CE-ubuntu24.04-r3`.

## What changed in this release

- Upstream version unchanged (2026.8.7); ReadyStack rebuild.
- authentik 2026.8.7 is unchanged from the release this supersedes (2026.8.7-CE-ubuntu24.04-r3); this release rebuilds it. Changes: CPython moves from 3.14.10 to 3.14.11 (retiring the 3.14.10 CVE-2026-119170 patch) and the Go builder moves from 1.27.4 to 1.27.5; libc6 moves from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.13 (CVE-2026-136270); libexpat1 moves from 2.6.1-2ubuntu0.8 to 2.6.1-2ubuntu0.9 (CVE-2026-141595, UBUNTU-CVE-2026-139881, UBUNTU-CVE-2026-141595, UBUNTU-CVE-2026-141596, ...); libicu74 moves from 74.2-1ubuntu3.2 to 74.2-1ubuntu3.3 (UBUNTU-CVE-2025-5222, USN-9584-1); libpq5 moves from 16.15-0ubuntu0.24.04.1 to 16.16-0ubuntu0.24.04.1 (CVE-2026-116307, CVE-2026-116309, CVE-2026-116315, CVE-2026-116325, ...). Settings, ports and data volumes are those of 2026.8.7-CE-ubuntu24.04-r3: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-09)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `1000` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/authentik:2026.8.7-CE-ubuntu24.04-r4` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Until akadmin has a password, anyone who can reach /if/flow/initial-setup/ can set it: set AUTHENTIK_BOOTSTRAP_PASSWORD at first start, or finish that setup before exposing the instance.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:da2554f3dd66e36d34d0398f85faf608a195736f600aeb6ace6fea22179bd7aa`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 3 of 3 use cases passed (3 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /-/health/live/` (200), `GET /-/health/ready/` (200), `GET /api/v3/root/config/` (200); the suite checks nothing else.

## Known issues

- **high** (upstream): First visitor can claim the administrator account until setup is completed [`RSD-authentik-9f1b0ba59c`]

## Defects fixed

- 4 problems found before release and fixed before it shipped (4 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/authentik:2026.8.7-CE-ubuntu24.04-r4
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

