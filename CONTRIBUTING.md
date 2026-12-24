# Contributing

The branch flow, the hooks, the releases and the house style are in
`home-server/CONTRIBUTING.md`. The rules a service follows are in
`home-server-template/CONTRIBUTING.md`.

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

## Dashboards

- A dashboard is JSON maintained by hand: edit it in Grafana, export it,
  delete its `links`, and commit it.
- The role adds one link bar to every dashboard: this repository's first, then
  `home-server`'s, then each service's in the order of `base_setup_services`.
- A metric query over `| json` aggregates `by (...)`, because every JSON field
  becomes a label.
- An `unwrap` carries `| __error__=""`, so a line without the field drops out.
- Label-less series of several queries share the first legend. Name each one
  with `label_replace`.

## Checking a dashboard before you commit

Join `grafana-image-renderer` to the monitoring pod on the test VM. Set
`SERVER_ADDR=:8082` and a shared `AUTH_TOKEN`. Give Grafana
`GF_RENDERING_SERVER_URL`, `GF_RENDERING_CALLBACK_URL` and
`GF_RENDERING_RENDERER_TOKEN` through a `monitoring-grafana.container.d`
drop-in.

Then request `GET /render/d/<uid>/<uid>?kiosk&width=1600&height=-1` for each
dashboard.

Copy `monitoring/dashboards/` into the VM's `configs/dashboards/monitoring/`.
Grafana reloads them within ten seconds, so one iteration costs less than a
minute. A copied dashboard has no link bar until a deploy that changes this service's
files adds it.

A deploy that changes this service's files removes the drop-in. Otherwise
delete it by hand.

## Checks in this repository

- Hooks: the basics, ansible-lint and commitizen.
- Ansible variables are `<role>_*`.
- Renovate updates the container image tags in the role defaults, through the
  preset that `.github/renovate.json` extends.
- `home-server` checks this repository out at `services/monitoring`. Work on it
  there. `home-server/CONTRIBUTING.md` says how a change here reaches the pin.
