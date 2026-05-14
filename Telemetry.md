characorder
# Telemetry

Telemetry gives us a simple, reliable view of pipeline health without getting in artists' way.

## Why we have this

We use telemetry to answer practical questions fast:

- Are publishes succeeding?
- Are render jobs healthy?
- Is the farm under pressure?
- Where is storage growing?

Design principles:

- Fail-open: telemetry never blocks normal work.
- Low overhead: async local spool writer.
- Stable contract: consistent event names + error codes.

## Where telemetry lives in code

- `pipeline/pipe/telemetry/`
- Storage category rules: `pipeline/pipe/telemetry/rules/storage_categories.v1.json`

## Events at a glance

Schema version:

- `1.0`

Status values:

- `success`
- `error`
- `warning`
- `info`

Event groups:

- Launch: `dcc.launch`
- Publish: `publish.asset.usd`, `publish.anim.usd`, `publish.camera.usd`, `publish.customanim.usd`, `publish.previs_asset.usd`
- Build/Texture: `build.houdini.component`, `texture.export.substance`, `texture.convert.tex`
- File lifecycle: `file.open`, `file.create`, `shot.setup`, `playblast.create`
- Farm/Render: `tractor.job.spool`, `tractor.farm.snapshot`, `render.stats.summary`
- Storage: `storage.scan.summary`, `storage.scan.bucket`

For the exact up-to-date field contract generated from code:

```bash
PYTHONPATH=pipeline python -m pipe.telemetry.docs
```

## Collectors and cadences

### Farm pressure (`tractor_poll`)

Emits:

- `tractor.farm.snapshot`

Recommended cadence:

- every 5 minutes

One-shot:

```bash
PYTHONPATH=pipeline python -m pipe.telemetry.tractor_poll \
  --engine-url https://tractor-engine.cs.byu.edu \
  --once --print-events
```

### Render diagnostics (`render_harvest`)

Emits:

- `render.stats.summary`

Recommended cadence:

- every 15 minutes

One-shot:

```bash
PYTHONPATH=pipeline python -m pipe.telemetry.render_harvest \
  /groups/sandwich \
  --once --print-events
```

Useful flags:

- `--lookback-hours` (default 72)
- `--settle-seconds` (default 300)
- `--max-jobs`
- `--no-state` (re-emit everything in range)

### Storage scanner (`storage_scan`)

Emits:

- `storage.scan.summary`
- `storage.scan.bucket`

Recommended cadence:

- daily (off-hours)

One-shot:

```bash
PYTHONPATH=pipeline python -m pipe.telemetry.storage_scan \
  /groups/sandwich \
  --scope-type show --scope-code sandwich \
  --print-events
```

Optional custom rules override:

```bash
PIPE_TELEMETRY_STORAGE_RULES_FILE=/path/to/rules.json \
PYTHONPATH=pipeline python -m pipe.telemetry.storage_scan ...
```

## Scope fields

When available, events can include:

- `show`, `sequence`, `shot`, `asset`, `department`, `task`

## Key environment variables

- `PIPE_TELEMETRY_ENABLED` (`1` or `0`)
- `PIPE_TELEMETRY_LEVEL` (`minimal`, `standard`, `verbose`)
- `PIPE_TELEMETRY_SPOOL_DIR`
- `PIPE_TELEMETRY_QUEUE_MAX`
- `PIPE_TELEMETRY_FLUSH_MS`
- `PIPE_TELEMETRY_MAX_EVENT_BYTES`
- `PIPE_TELEMETRY_ROTATE_MB`
- `PIPE_TELEMETRY_RETENTION_DAYS`
- `PIPE_TELEMETRY_INCLUDE_STACKTRACE`

## Operations quick checks

Print generated contract:

```bash
PYTHONPATH=pipeline python -m pipe.telemetry.docs | head -n 40
```

Run telemetry tests:

```bash
PYTHONPATH=pipeline python -m unittest discover -s tests/telemetry -t .
```

Run unknown event-literal guard:

```bash
PYTHONPATH=pipeline python -m pipe.telemetry.checks --check-emit-literals
```

## Troubleshooting

No events:

1. Confirm `PIPE_TELEMETRY_ENABLED=1`.
2. Run collector with `--print-events`.
3. Verify scope and path arguments.

Storage categories look wrong:

1. Check `pipeline/pipe/telemetry/rules/storage_categories.v1.json`.
2. Override with `PIPE_TELEMETRY_STORAGE_RULES_FILE` for show-specific rules.

Render harvest mostly zeros:

1. Confirm `*_submission.json` exists under job telemetry directories.
2. Confirm husk `*.stderr.log` and/or RenderMan `*.stats.json` exist.
3. Tune `--lookback-hours` and `--settle-seconds` to fit farm timing.

## CI guardrails (main repo)

Linux CI currently enforces:

- telemetry tests (`tests/telemetry`)
- unknown event-literal guard (`pipe.telemetry.checks`)
- telemetry contract generation smoke check (`pipe.telemetry.docs`)
