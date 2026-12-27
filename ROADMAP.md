# docker-trusted-kernel-builder roadmap

> **Status: REFERENCE** · Last verified: 2026-12-27
> Changes are proposed by docs-only PR.

## Mission

Trusted kernel builder image, in the build layer.
Builds a FIPS-enabled Linux kernel with TPM 2.0 and VirtIO from verified kernel.org source.
Ships the kernel image and modules as checksummed artifacts for go-trusted-platform.

## Current milestone

None. Target kind RC, no projected date.

## Now

- [#6](../../issues/6) Trivy image verdict independent of the building runner — blocked: see issue
- [#23](../../issues/23) handbook conformance: CI, review and scan workflows, `docs/SPEC.md` — open
- [#28](../../issues/28) CI template files at the handbook's current version — in review

## Next

Nothing queued.

## Later

- readiness: release artifacts signed before the first RC ([#11](../../issues/11), closed as deferred) — open

New work arrives as issues.

## Dependencies

- Up: none; no go.mod, no in-house module pins.
- Down: go-trusted-platform is the intended consumer; its FIPS images use the kernel of its own `build/docker/fips-kernel-builder`.

## Non-goals

- Kernel source and upstream patches; kernel.org owns them.
- Booting, attesting or running the kernel; go-trusted-platform owns that.
- Ownership boundaries: [docs/00](../handbook/software/docs/00-ownership-and-sdk-boundary.md).
