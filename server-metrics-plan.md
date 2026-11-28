# Linux server metrics → Home Assistant: plan so far

Status: design discussion. Nothing is built or configured yet.

Source labels: **docs** (official docs), **code** (source read), **knowledge** (not checked),
**inferred** (derived from other facts).

## Requirements

1. Values must be Home Assistant entities, usable in automations and dashboards.
2. The server pushes to HA. HA does not poll the server.
3. Metrics: SMART data matters most, then disk usage. More can be added later.

## Decided design

```
Telegraf inputs (disk, smart, ...)
  → outputs.execd (data_format = "influx")
    → our program: a fork of Telegraf's MQTT output, run through the Execd Go Shim
      → MQTT broker on HA
        → HA MQTT integration (entities from discovery)
```

### Telegraf side

1. **Collectors:** Telegraf inputs: `inputs.disk`, `inputs.smart` and others.
2. **SMART input (`inputs.smart`)** (docs):
   1. a. Runs `smartctl` and `nvme` via sudo (`use_sudo = true`), with a sudoers rule for
      those two binaries only. Telegraf itself stays unprivileged.
   2. b. Per-attribute data (`attributes`) is off by default. `smart_device` gives health,
      temperature, power-on hours, wear and error counters.
   3. c. SATA and NVMe fields differ. nvme-cli is needed for vendor-specific NVMe data.
   4. d. Disks in standby are skipped (`nocheck = "standby"`), so polling doesn't wake them.
   5. e. Each smartctl / nvme call has a `timeout` (default 30 s).
   6. f. Give it a long interval of its own, for example 30 min.
3. **Output:** `[[outputs.execd]]` starts our program and feeds it every metric on stdin
   (docs). Telegraf restarts the program if it exits (`restart_delay`) (docs). Delivery is
   fire-and-forget: metrics written while the program is down are lost, which only delays
   values by one interval (docs, inferred).

### Our program: forked MQTT output

4. **What it is:** a copy of Telegraf's MQTT output plugin with HA discovery added. It is
   built as a standalone program with the Execd Go Shim (docs, code).
   1. a. The shim reads stdin only as Influx line protocol, so the execd block must use
      `data_format = "influx"` (code).
   2. b. The shim never gives the plugin a serializer, so the fork must create its own JSON
      serializer (code, inferred).
   3. c. Its options live in its own `plugin.conf`, outside Telegraf's config directory, not
      in `telegraf.conf` (docs).
5. **It publishes both state and discovery.** No separate `outputs.mqtt` instance.
6. **Discovery** (HA MQTT docs):
   1. a. Device-based discovery: one config per device at `homeassistant/device/<id>/config`,
      sensors listed under `cmps`.
   2. b. Required: `device`, `origin`, and `platform` plus `unique_id` per sensor.
   3. c. IDs allow only `[a-zA-Z0-9_-]`. `/` in mount paths (and other characters) must be
      replaced.
   4. d. The config is the entity's definition: name, unit, device class, state class,
      state topic, value template, availability, `expire_after`. HA doesn't keep it across
      its own restarts. Entities stay unavailable until a config arrives again.
   5. e. **Discovery messages are retained**, so the broker hands them back to HA right
      after an HA restart.
   6. f. Sent the first time a metric or field is seen. After a restart of the program,
      metrics are rediscovered as they arrive. An identical config is ignored by HA
      (code: "Non-empty, unchanged payload: Ignore").
   7. g. HA metadata that Telegraf metrics don't carry (unit, device class, state class,
      name) comes from a mapping in `plugin.conf`, for example `used_percent` → `%`.
7. **State messages:** not retained. HA restores state itself when `expire_after` is used
   (docs).
8. **Availability:**
   1. a. A device-wide availability topic, with the program's MQTT connection registering a
      last will of `offline` (retained). The fork has to add this. Telegraf's MQTT output
      has no will option (docs). The Paho client supports one (knowledge).
   2. b. Publish `online` (retained) on connect, and `offline` on clean shutdown, because
      the broker sends the will only on an unclean disconnect (knowledge, MQTT spec).
   3. c. The broker notices a dead connection after about 1.5 × keep-alive (knowledge).
   4. d. No separate liveness metric is needed.
9. **`expire_after` per sensor:** a long default, for example one day. It is only a timer,
   so it doesn't store anything extra (docs). The recorder decides what is stored
   (knowledge). It catches "connected, but this input stopped producing".

### HA side

10. MQTT broker (Mosquitto add-on). Give the server a broker user with an ACL limited to its
    topics (`telegraf/...`, `homeassistant/...`) (docs: ACL via the add-on's `customize`
    option).

## Deferred

11. **Removing stale sensors** (mount or disk gone). The program never sees a metric
    disappear. For now, delete stale sensors by hand by publishing an empty retained
    message on the discovery topic (docs).
12. **Inferring each metric's interval** to set `expire_after` automatically. Not needed for
    now: the last will covers dead connections, and the long default covers stopped inputs.

## Open notes

13. **A failing SMART read leaves a stale value (code).** Its HA sensors keep showing the
    last value until `expire_after` (one day).
    1. a. **Timeout:** Telegraf kills smartctl and returns a "command timed out" error. The
       per-disk read (`gatherDisk`) logs the error and adds no `smart_device` metric for that
       disk (code: `plugins/inputs/smart/smart.go`, `internal/exec_unix.go`).
    2. b. **Non-zero smartctl exit:** the metric is still produced, with smartctl's exit code
       in `exit_status`. So `exit_status` covers problems the disk reports, not timeouts
       (code).
    3. c. **Device scan timeout** (`smartctl --scan`): the whole gather fails, and no SMART
       metrics arrive for any disk that interval (code).
    4. d. **Telegraf's built-in signal:** the internal metrics input (`inputs.internal`, not
       on by default) produces `internal_gather` metrics, which flow to all outputs like any
       metric (docs). For the SMART input:
       1. `errors`: errors the plugin logged. A per-disk timeout lands here.
       2. `gather_errors`: failed collection runs. A scan timeout lands here.
       3. `gather_timeouts`: runs longer than the input's interval. This is not smartctl's
          timeout.
       4. `metrics_gathered`: metrics produced. A drop shows that a disk is missing.
    5. e. **Limits of that signal:** counts are per plugin type (`input=smart`), not per
       disk; which disk failed is only in the log. The counters probably accumulate since
       Telegraf started (knowledge, not checked), so an HA automation would trigger on an
       increase rather than on a value.
14. **Not checked yet:** whether an MQTT broker is already running on HA.

## Rejected options

15. **Glances:** HA polls it.
16. **HA set-state REST API:** entities lost on HA restart, needs a full-access token, and
    one fixed URL per Telegraf output can't address many entities.
17. **node_exporter, Grafana Alloy, OpenTelemetry Collector:** can't push to HA directly.
18. **Metrics database (VictoriaMetrics) + HA polling it:** HA would poll, against
    requirement 2.
19. **collectd:** plain `time:value` payloads, the whole daemon as root for SMART, slow
    maintenance.
20. **Second `outputs.mqtt` instance publishing discovery via templates:** works, but HA
    metadata and ID cleanup would live in Go templates, and there is no last will.

## Sources

1. [Telegraf MQTT output](https://github.com/influxdata/telegraf/blob/master/plugins/outputs/mqtt/README.md)
2. [Telegraf execd output](https://github.com/influxdata/telegraf/blob/master/plugins/outputs/execd/README.md)
3. [Telegraf external plugins](https://github.com/influxdata/telegraf/blob/master/docs/EXTERNAL_PLUGINS.md)
4. [Telegraf Execd Go Shim](https://github.com/influxdata/telegraf/tree/master/plugins/common/shim)
5. [Telegraf SMART input](https://github.com/influxdata/telegraf/blob/master/plugins/inputs/smart/README.md)
6. [HA MQTT integration (discovery)](https://www.home-assistant.io/integrations/mqtt/)
7. [HA MQTT sensor](https://www.home-assistant.io/integrations/sensor.mqtt/)
8. [HA MQTT discovery code](https://github.com/home-assistant/core/blob/dev/homeassistant/components/mqtt/entity.py)
9. [Mosquitto add-on docs](https://github.com/home-assistant/addons/blob/master/mosquitto/DOCS.md)
