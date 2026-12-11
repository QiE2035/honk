Changed

- `global.check_interval: 0` now disables every automatic node measurement — the periodic probe cycle, the dead-node recovery retries, emergency probes, and the startup and coordinator warm-ups — instead of failing validation; nodes are then measured only when a probe is requested.
