# SKD Houdini Component Publish

This document is the maintenance guide for the unified SKD component publish flow.

## Goals

1. One publish implementation for HDA UI and headless DCC triggers.
2. Deterministic outputs with explicit warnings/errors.
3. Lightweight extension points (hooks) without bloating core publish logic.

## Source Map

1. `pipeline/pipe/h/publish.py`
   - Core publish service.
   - Preflight, HIP snapshot backup, USD export, thumbnail capture, gallery sync, hooks.
2. `pipeline/pipe/h/component_output_hda.py`
   - HDA UI callbacks (Preflight/Publish).
   - Collects UI options and delegates to `publish.py`.
3. `pipeline/pipe/h/assetbuilder.py`
   - Headless entrypoint for Maya/Substance.
   - Ensures `asset_builder.hipnc`, managed SKD builder, optional variant graph rebuild.
4. `pipeline/pipe/h/publish_hooks.py`
   - Hook resolver/registry/runtime.
   - Built-in named hooks are currently stubs (`turnaround`, `turnaround_shotgrid`).
5. `pipeline/pipe/asset/feature_flags.py`
   - Rollout flags for staged adoption.

## Stable Invariants

1. Publish always snapshots the HIP into `.backup` and records manifest history.
2. Publish returns structured payloads with `status`, `warnings`, `errors`.
3. Hook failures are non-fatal by default (`fail_on_hook_error=False`).
4. Gallery policy keeps one current item per policy key, old items are marked for deletion.
5. Thumbnail generation either succeeds or yields explicit warnings.

## Hook Interface

Hook input is a dict of strings with publish context fields (asset, variant, paths, backup version, gallery item id, timestamp).

Hook output can be:

1. `None` or string: treated as `success`.
2. Dict:
   - `status`: `success`, `skipped`, or `failed`.
   - `message`: human-readable result.
   - `payload` (optional): extra key/value details.

Register new named hooks in `pipeline/pipe/h/publish_hooks.py` with `register_hook(name, callback, description=...)`.

## Rollout Flags

Global:

1. `PIPE_HOUDINI_UNIFIED_PUBLISH=1|0`

Per DCC:

1. `PIPE_HOUDINI_UNIFIED_PUBLISH_MAYA=1|0`
2. `PIPE_HOUDINI_UNIFIED_PUBLISH_SUBSTANCE=1|0`

Behavior:

1. Global `0` disables unified publish for all DCCs.
2. DCC flag overrides per integration.
3. Disabled paths report explicit "skipped by rollout flag" messaging.

## QA Matrix

Use `pipeline/tools/houdini/publish_smoke.py` for scripted checks and manual DCC checks for UI integration.

1. Single variant
   - Ensure builder, run publish, verify success + one gallery item.
2. Multi variant
   - Publish two geo variants, verify distinct policy keys and prune behavior per key.
3. Missing geo publish
   - Ensure builder with declared variant missing `_src/<variant>.usd`; verify warnings, no hard crash.
4. Missing texture set
   - Publish with missing texture branch; verify warnings and valid publish output.
5. Existing custom network
   - Run with `--respect-existing`; verify network not overwritten.
6. Headless publish from Maya
   - Publish model from Maya and verify structured status dialog content.
7. Headless publish from Substance
   - Export textures and verify Houdini publish status line in UI.
8. Gallery DB lock contention
   - Run contention smoke script; verify both publishes complete with lock handling.

## Smoke Commands

Run from repo root.

Single-run smoke:

```bash
uv run pipeline houdini -p pipeline/tools/houdini/publish_smoke.py \
  --asset-root /groups/sandwich/05_production/asset/test/pipe_test_shaderball \
  --asset-name pipe_test_shaderball \
  --variant renderman \
  --publish
```

Hook smoke (stub hook should report `skipped` and publish still `success`):

```bash
uv run pipeline houdini -p pipeline/tools/houdini/publish_smoke.py \
  --asset-root /groups/sandwich/05_production/asset/test/pipe_test_shaderball \
  --asset-name pipe_test_shaderball \
  --variant renderman \
  --publish \
  --run-hooks \
  --turnaround
```

Lock contention smoke:

```bash
python pipeline/tools/houdini/publish_lock_contention_smoke.py \
  --asset-root /groups/sandwich/05_production/asset/test/pipe_test_shaderball \
  --asset-name pipe_test_shaderball \
  --variant renderman
```

## Regression Strategy

Keep regression checks simple:

1. Use `compileall` for changed Python files.
2. Run one headless publish smoke before merging.
3. Run one Maya publish and one Substance export publish before rollout changes.
4. Keep hook implementations isolated in `publish_hooks.py` or dedicated hook modules.
5. Do not add DCC-specific logic to `publish.py`; pass context/options instead.
