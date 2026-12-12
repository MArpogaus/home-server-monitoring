# home-server-monitoring

The monitoring stack in one rootless Podman pod, with an Ansible role that
deploys it. Alloy ships the host journal to Loki, Prometheus and Loki raise
alerts, and Alertmanager sends them to a webhook.

| Container | Job | Default memory ceiling |
|---|---|---|
| monitoring-prometheus | Metrics, metric alert rules | 512M |
| monitoring-alertmanager | Alert routing to the webhook | 128M |
| monitoring-grafana | Dashboards | 512M |
| monitoring-loki | Log store, log alert rules | 512M |
| monitoring-alloy | Host journal to Loki | 256M |
| monitoring-node-exporter | Host metrics, hwmon, textfile metrics | 64M |
| monitoring-blackbox | Probes the public URLs from the host | 64M |

## Configuration

The service follows the configuration interface in
`home-server-template/README.md`, "Configuration interface". It has no public
hostname and no port for the proxy.

| Variable | Default | Controls |
|---|---|---|
| `monitoring_service_grafana_admin_password` | required | Grafana `admin` login; Grafana takes it on its first start only |
| `monitoring_service_config` | `{}` | Grafana's environment (`GF_*`), merged over `monitoring_service_config_defaults`; the role keeps `GF_SECURITY_ADMIN_PASSWORD__FILE` |
| `monitoring_service_memory` | `{}` | Memory ceilings per container |
| `monitoring_service_cpu` | `{}` | CPU quotas per container, such as `{loki: 50%}` |
| `monitoring_service_metrics_retention` | `90d` | How long Prometheus keeps metrics |
| `monitoring_service_metrics_retention_size` | `2GB` | How much disk Prometheus uses at most; it drops the oldest data first |
| `monitoring_service_logs_retention` | `30d` | How long Loki keeps logs |
| `monitoring_service_alert_repeat` | `{}` | How often an open alert repeats, merged over `critical: 4h`, `info: 1h` and `default: 24h`, which covers `warning` |
| `monitoring_service_probe_urls` | `[]` | URLs that blackbox probes |
| `monitoring_service_alert_webhook_url` | empty | Where Alertmanager posts; empty keeps the alerts in Grafana |
| `monitoring_service_alert_webhook_token` | empty | Bearer token for the webhook |
| `monitoring_service_host_ports` | `[]` | Host loopback ports the pod reaches on its own `127.0.0.1`, such as the webhook's |
| `monitoring_service_*_image` | see `defaults/main.yml` | The images |

Grafana keeps the admin password of its first start. To change
`monitoring_service_grafana_admin_password`, give Grafana the new password
first, then set the variable and deploy. `read -s` keeps the password off the
screen and out of the shell history:

```bash
read -rs P && printf '%s\n' "$P" | run0 --user=monitoring podman exec -i \
  monitoring-grafana grafana cli admin reset-admin-password --password-from-stdin
```

## Specifics

- Nothing of this stack is on the host's `127.0.0.1`, so the proxy pod does
  not reach it. An SSH tunnel reaches Grafana: `ssh -L 3000:127.0.0.2:3000`.
- Loki is not published, because every local user could push forged lines.
  Grafana's datasource proxy (`/api/datasources/proxy/uid/loki/`) reads it.
  Loki refuses delete requests.
- Alloy reads `/var/log/journal` as `container_logreader_t`, with the
  `systemd-journal` group. The mount has no `:z`, because a relabel breaks
  journald for the host.
- `container_logreader_t` has no `watch` on the journal directory, and without
  it Alloy reads the journal once and then stays silent. The role loads
  `files/alloy_journal_watch.cil`, its one change outside the service user.
  Alloy sets the watch once at start, so the role restarts the pod in the run
  that loads the module.
- node-exporter mounts `/` with `rslave`, so a backup target that an automount
  mounts later also appears.
- Unit state comes from the journal, because SELinux denies `container_t` the
  system D-Bus that the systemd collector needs.
- Loki has no health check, because its image has neither `wget` nor a shell.
- pasta forwards only the ports in `monitoring_service_host_ports` from the
  pod's `127.0.0.1` to the host's. A webhook on the host, such as
  `home-server-ntfy`, therefore does not depend on the proxy. The pod reaches
  no other host loopback port, such as Nextcloud's.
- Alertmanager groups by every label, so each notification carries one alert
  with all its annotations.
- While `LogShippingStopped` fires, Alertmanager holds back every alert without
  the label `source: prometheus`.
- A notifier on this machine cannot report that the machine is down.

## Monitoring files of a repository

`home-server-template/README.md`, "Monitoring", lists the files that a
repository carries in `monitoring/` and the rules for them. At every deploy the
role collects them from `home-server` and from each `home-server/services/<name>`.

- The rule file, the Loki rule namespace and the Grafana folder carry the
  service name (`home-server` for the host repository). Only this role writes
  rules, so a service cannot change the alerts of another.
- The files go into this pod's Quadlet archive.
- A drop pattern applies only to lines of its own `service` label
  (`home-server`'s: lines without one), so another sender cannot drop them.
  `loki_process_dropped_lines_total` counts the drops per service.
- A redact pattern applies to every line, because another sender can log the
  same value. Alloy replaces every capture group, so a group matches only the
  value, never the quotes around it. It allows whitespace only where the value
  can hold it.
- A scheduled job reports success as a textfile metric: it writes
  `/var/lib/node-textfile/<name>.prom` through a temporary file and a rename.
  A rule compares its timestamp with `time()`.

### Dashboards

- A dashboard is JSON maintained by hand: edit it in Grafana, export it,
  delete its `links`, and commit it.
- The role adds one link bar to every dashboard: this repository's first, then
  `home-server`'s, then each service's in the order of `base_setup_services`.
- A metric query over `| json` aggregates `by (...)`, because every JSON field
  becomes a label.
- An `unwrap` carries `| __error__=""`, so a line without the field drops out.
- Label-less series of several queries share the first legend. Name each one
  with `label_replace`.

## Labels

Alloy sets these labels on every journal line. Rules and dashboards select on
no other label.

| Label | From | Sender can write it |
|---|---|---|
| `job` | always `systemd-journal` | no |
| `unit`, `user_unit` | `UNIT`/`USER_UNIT`, else `_SYSTEMD_UNIT`/`_SYSTEMD_USER_UNIT` | yes |
| `syslog_identifier` | `SYSLOG_IDENTIFIER` if a rule or dashboard selects it, else `other` | yes |
| `container` | `CONTAINER_NAME` | yes |
| `priority` | `PRIORITY` | yes |
| `transport` | `_TRANSPORT` | no |
| `emitter_uid` | `_UID` | no |
| `boot_id` | `_BOOT_ID` | no |
| `service` | the `base_setup_services` name whose uid is `_SYSTEMD_OWNER_UID`, else `_UID` | no |

`service` covers every line of a service user's processes. These are its user
manager, its container output and its containers' `/dev/log`. journald takes
`_SYSTEMD_OWNER_UID` from the cgroup. A container process under a subuid thus
still carries its service.

## Writing a log rule

- A rule that must not be forgeable pins labels that journald sets. It pins
  `emitter_uid="0"` for PID 1 and root daemons and `transport` for kernel and
  audit lines. For a service user's manager, it pins `service` plus
  `transport="journal"`. A container writes as `syslog` or `stdout`, so it cannot pass for
  its manager. A pod with the journald log driver also writes as `journal`, with
  `container` set, so a rule on its lines pins `container`.
- A rule on `syslog_identifier` trusts every container of that service, because
  the sender chooses the identifier.
- The window of a count rule must be longer than its `for:`. One line keeps
  `count_over_time(...[w]) > 0` true for exactly `w`, so it never reaches
  `for: w`.
- Loki's ruler logs the match string of every rule, so `loki.yaml` runs Loki at
  `warn`. Otherwise a rule matches Loki's own log.
- Check a rule file with `promtool check rules` or `lokitool rules lint --dry-run`.

## Loki limits

- Loki keeps at most 5000 streams, one per combination of label values. Above
  the limit it refuses pushes and `LokiDiscardingLogs` fires.
- Alloy therefore rewrites unbounded unit names (`run-*`, `session-*`,
  `libpod-*` and Podman's health check units) to `transient`.
- `syslog_identifier` keeps only the identifiers that a collected rule or
  dashboard selects, as a literal or an `a|b` alternation.
- A query returns at most 5000 series (`max_query_series`).

## Alerts

| Severity | Meaning | Repeats (`monitoring_service_alert_repeat`) | Resolved message |
|---|---|---|---|
| `critical` | Data at risk, or a service is down | `critical`, 4 h | yes |
| `warning` | Needs attention within a day | `default`, 24 h | yes |
| `info` | An event | `info`, 1 h while it fires | no |

| Alert | Severity | Fires when |
|---|---|---|
| `ContainerRestartLoop` | critical | A service's unit restarts more than 5 times in 15 minutes |
| `UserUnitFailed` | warning | A service's unit fails in the current boot, `podman-auto-update.service` included |
| `TargetDown` | critical | A scrape target is down for 5 minutes |
| `HostMemoryPressure` | critical | All tasks stall on memory more than 10 % of the time for 10 minutes |
| `OomKill` | warning | The kernel OOM killer ends a process |
| `ZramFull` | warning | zram swap is more than 80 % full for 15 minutes |
| `HostLowDiskSpace` | critical | `/var` has less than 10 % free for 5 minutes |
| `HostDiskFillsSoon` | warning | The 6 h trend fills `/var` within 3 days, for 6 hours |
| `BtrfsDeviceErrors` | critical | A Btrfs device counts a new error |
| `HostHighTemperature` | warning | A sensor reads above 85 °C for 10 minutes |
| `ClockNotSynchronised` | warning | The clock is not synchronised for 30 minutes |
| `HostBooted` | info | The host booted in the last 15 minutes |
| `PublicUrlDown` | critical | A probe URL fails for 5 minutes |
| `CertificateExpiresSoon` | warning | A probed certificate expires within 14 days |
| `CertificateExpiring` | critical | A probed certificate expires within 3 days |
| `LogShippingStopped` | critical | Alloy sends no line to Loki for 30 minutes |
| `LokiDiscardingLogs` | critical | Loki discards lines at a stream or rate limit |
| `RuleEvaluationFailing` | critical | A Prometheus or Loki rule fails to evaluate |
| `TextfileScrapeError` | critical | node-exporter cannot read a textfile metric |
| `AlertDeliveryFailing` | critical | Alertmanager cannot deliver a notification |

## Role contract

The contract is in `home-server-template/README.md`. The role also needs the
`dir` of every `base_setup_services` entry, which a pre-task in `site.yml` adds.

## LLM coding tools

LLM-based coding tools write most of the code and documentation of this
project. The maintainer sets the goals and the design, reviews every change and
is responsible for it. Each change runs on a VM before it reaches a host.

## License

MIT
