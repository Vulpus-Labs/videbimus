---
id: "0019"
title: "A gc command: delete the builds no config reaches"
priority: high
created: 2026-12-09
epic: E001
depends: []
---

## Summary

`Store::gc` (ADR 0003 §6) had no caller, so a store only grew. The vxn-3
reel's reached 16 GB on a laptop with 12 GB free: every edit to a shot
leaves its old build behind (Blender frames at 0.6–1 GB a shot,
faceplate exports at 0.65 GB).

`gc` on the command line: keep what the config reaches, as `status`
computes its keys, and each name's newest unreached build; delete the
rest. Configs that share a store (a project's 16:9 and square cuts) are
named together, so one doesn't collect the other's assets.

## Acceptance criteria

- [x] `gc [CONFIG…] [--keep N] [--dry-run]`: the reachable keys are
      `status`'s for this config and each CONFIG; `--keep` (1) unreached
      builds per name stay.
- [x] `--dry-run` lists each build it would delete (key, size, name)
      and the total, and deletes nothing; `Store::gc_plan` is what
      `Store::gc` then does.
- [x] A build holding the store's lock refuses gc; a CONFIG with another
      store is a usage error.
- [x] `--keep 0` is refused while an asset's key waits on an unbuilt
      input, since its last build may be its current one.
- [x] Tests: the store's plan matches its gc; the command keeps what
      another config reaches, and the next build is still cached.

## Close-out (2026-12-09)

`Store::gc` split into `gc_plan` (read-only, usable during a build) and
the deletion. `cli.rs` gained `gc` with `--keep` and `--dry-run`; the
names of deleted builds come from their manifests. Tests in
`videbimus-store/tests/store.rs` (plan equals result) and
`videbimus/tests/app.rs` (`gc_deletes_what_no_config_reaches`).
