# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.9.0] - 2026-11-30

### Added

- `node` role: `rke2_audit_policy` (+ `rke2_audit_policy_path`, `rke2_audit_log_path` / `_maxage` / `_maxbackup` / `_maxsize`) — kube-apiserver audit policy as a dict. Written on servers before `rke2-server` starts; the role adds `audit-policy-file` and `audit-log-*` to `config.yaml` itself.
- `node` role: `rke2_pss_config` (+ `rke2_pss_config_path`) — Pod Security Admission `AdmissionConfiguration` as a dict, wired through `pod-security-admission-config-file` in place of RKE2's `rke2-pss.yaml`.
- `node` role: `rke2_server_files` — arbitrary files on servers (dict → YAML, string as is, `state: absent` to remove), placed before the first start.
- A change to any of these files restarts `rke2-server` through the existing handler (one restart per run, rolling with `reconfig`); `{}` removes keys and files. Structure, path collisions and duplicates in `rke2_extra_config` / `rke2_kube_apiserver_arg` are refused before the host is touched. With everything empty `config.yaml` is byte-identical to 1.8.1 — upgrading is a no-op.
- Molecule scenario `security` (in CI): apiserver args and mounts, an audit event for `secrets`, PSA baseline verdicts, exactly one restart per change, switch-off and re-run without restart. `airgap` checks rendering against the 1.8.1 output and every guard.
- README "Audit and Pod Security": RKE2 behaviour without the role (audit off, level-None policy file created when missing, PSA defaults and CIS exemptions), example policies, staged PSA rollout.

## [1.8.1] - 2026-11-16

### Fixed

- `node` role: registry credentials, mirror endpoints and component args (`rke2_*_arg`, `rke2_etcd_snapshot_schedule_cron`, `rke2_write_kubeconfig_mode`) are serialized with `to_json` in `registries.yaml` / `config.yaml` instead of being pasted into a double-quoted YAML string. A value ending in `\` or containing `"` or an unknown escape (`\q`) produced an unparsable file and the first server hung in `activating` on `yaml: ... found unexpected end of stream`. Output for ordinary values is byte-identical, so upgrading the collection does not restart RKE2. The `airgap` scenario now round-trips such strings through the templates. Consumers who worked around it with `(pw | to_json)[1:-1]` must drop the workaround — it is now double-escaped.

## [1.8.0] - 2026-10-09

### Added
- Graceful node shutdown: `rke2_shutdown_grace_period` / `rke2_shutdown_grace_period_critical_pods` (seconds, default 0 = off) configure kubelet `shutdownGracePeriod*` through the kubelet drop-in **and** pin systemd-logind `InhibitDelayMaxSec` in `zz-rke2-kubelet-shutdown.conf` (`rke2_logind_conf_path`). kubelet's own `99-kubelet.conf` loses to later-sorting distro drop-ins (Ubuntu `unattended-upgrades-logind-maxdelay.conf` = 30s) and systemd < 254 ignores kubelet's SIGHUP — the node shutdown manager then fails at startup and graceful shutdown is silently off. The role reloads logind (SIGHUP on systemd ≥ 254, restart below) before kubelet starts or restarts, refuses `shutdownGracePeriod*` set directly in `rke2_kubelet_config`, and after start / `reconfig` asserts the inhibitor is present in `systemd-inhibit --list` (`rke2_shutdown_verify_inhibitor`, entry point `shutdown_check`). `uninstall` removes both logind drop-ins.

## [1.7.0] - 2026-10-08

### Added

- `fleet` role: `fleet_agent_namespace` — local-cluster agent namespace/`AGENT_SCOPE` (`bootstrap.agentNamespace`); set `cattle-fleet-local-system` when Rancher Manager will take Fleet over, otherwise every object deployed before Rancher becomes "not owned by us".
- `fleet` role: `fleet_rancher_managed` (`auto`/`true`/`false`) — the chart install is skipped once Rancher Manager owns Fleet (auto: `cattle-system/rancher` exists); the GitRepo part still runs.
- `fleet` role: `fleet_gitrepo_force_sync` — bump `forceSyncGeneration` to redeploy a stalled GitRepo.

### Fixed

- `fleet` role: `--check` on a node without helm no longer fails on `helm repo add` — chart steps are skipped with a notice.
- `fleet` role: the GitRepo auth secret is rendered as `data` instead of `stringData` — `kubectl apply` no longer reports it changed on every run.
- Docs: the testing instructions exported the checkout's own collections root before `molecule test` — molecule's `ansible-galaxy collection install --force` into that path deletes the checkout. README, CONTRIBUTING and CLAUDE.md now use a throwaway first path and carry a warning.

## [1.6.0] - 2026-10-05

### Added
- Wait for the registration endpoint: when `rke2_server_url` is set, the role waits for TCP connect on it before a node joins and after the first server bootstraps (`rke2_server_url_wait`, `rke2_server_url_wait_timeout`, default 300s). A kube-vip VIP delivered through `rke2_manifests`, a load balancer or a DNS RR record comes up well after the bootstrap server itself; joiners started earlier spun on connection retries and failed with an opaque `rke2_api_wait_timeout`. New entry point `wait_server_url` for custom playbooks. Skipped in `--check` (nothing was started, so the endpoint may legitimately be down). Verified on a 3-server stand with a kube-vip ARP VIP: single `deploy` run without a manual pause, re-run `changed=0`.

## [1.5.2] - 2026-10-03

### Added
- README: "Adding a node" section — `deploy --limit <NEW_NODE>` and why token/URL derivation over delegation works outside the limit; the node role README points to it.
- README "Monitoring control-plane components": opt-in `bind-address=0.0.0.0` for kube-controller-manager / kube-scheduler via `rke2_kube_controller_manager_arg` / `rke2_kube_scheduler_arg` so in-cluster Prometheus can scrape them (`KubeControllerManagerDown` / `KubeSchedulerDown`), with the CIS 1.3.7 / 1.4.2 caveat; same block commented in the example inventory. Role defaults stay on `127.0.0.1`.

## [1.5.1] - 2026-09-06

### Fixed
- Changelog and README for 1.5.0 claimed that inventories setting `rke2_kubelet_arg` themselves "keep working". They do not: the new non-empty default `rke2_kubelet_config` overlaps with the GC/eviction flags most inventories copied from the old role default, and the conflict guard fails the role. The 1.5.0 entry below now states the breaking change and both ways out. No code changes.

## [1.5.0] - 2026-09-06

### Added
- `rke2_kubelet_config`: `KubeletConfiguration` fields written as a drop-in (`rke2_kubelet_config_name`, default `10-ansible`) into the `--config-dir` RKE2 passes to kubelet (`rke2_kubelet_config_dir`), next to RKE2's own `00-rke2-defaults.conf`. Verified on a live node: files apply in lexical order, maps merge by key, scalars override, RKE2-set keys can be overridden but not removed. Enables config-only settings such as `imageMaximumGCAge`. An empty dict removes the drop-in; changes go through the `Restart rke2` handler, so `reconfig` rolls them out with cordon/drain as usual.
- Guard against a kubelet setting present both as a flag in `rke2_kubelet_arg` and as a field in `rke2_kubelet_config`: the flag silently overrides every drop-in, so the role fails instead of leaving a dead-weight config.

### Changed
- Default kubelet image GC / eviction profile moved from `rke2_kubelet_arg` (deprecated `--image-gc-*` / `--eviction-*` flags, warnings on every kubelet start, slated for removal upstream) to `rke2_kubelet_config` with the same values; `rke2_kubelet_arg` now defaults to `[]`. **BREAKING for inventories that set GC/eviction flags in `rke2_kubelet_arg`** (typically a copy of the old role default): those fields overlap with the new default `rke2_kubelet_config`, so the conflict guard fails the role before touching the node. Two ways out:
  - immediate, no cluster impact: `rke2_kubelet_config: {}` in group_vars — the guard passes, no drop-in is written, no restart (the removal task is a no-op on nodes that never had one);
  - migration: move the flag values to `rke2_kubelet_config`, set `rke2_kubelet_arg: []` (keep only flags without a config-file field such as `node-ip`) and run `reconfig` once — both files land on disk before the single per-node restart, no intermediate state; check `/api/v1/nodes/<node>/proxy/configz` after each node.

  Requires an RKE2 release that starts kubelet with `--config-dir` (v1.32+).

## [1.4.4] - 2026-09-01

### Fixed
- `--check` mode support: read-only probes (installed RKE2/helm version, deployed Fleet releases, current node-role labels) and tempfile scaffolding (install script, Fleet values, GitRepo manifests — created and cleaned up in the same run) now carry `check_mode: false`, so check runs no longer skip them and fail on undefined registered results. Everything that actually changes the system (install script run, helm binary install, helm upgrades, kubectl apply) is still held by check mode. The `default` molecule scenario gained a `side_effect` phase that replays both roles with `check_mode: true` on the converged host to keep this class covered in CI.

## [1.4.3] - 2026-08-13

### Added
- EL 10 declared as a supported platform (`meta/main.yml`, README) and covered by the `el` molecule scenario as a third instance. Verified on a live Rocky Linux 10.2 cluster: the RPM layout is identical to EL 8/9, so the 1.4.2 binary-detection fix applies unchanged. Upstream has no geerlingguy image for EL10 yet; `rockylinux/rockylinux:10-ubi-init` ships python3 and systemd and works as-is.

## [1.4.2] - 2026-08-06

### Fixed
- Detection of an already installed RKE2 no longer assumes the tarball layout. The role probed `/usr/local/bin/rke2` only, while `install.sh` switches to the RPM method whenever `yum` is present (all RHEL-family hosts) and installs to `/usr/bin/rke2` — and falls back to `/opt/rke2/bin/rke2` even with the tar method when `/usr/local` is read-only or a separate mount point (common with CIS disk layouts). On those hosts the role reported "not installed" on every run, so the install script was re-executed and `rke2-server` restarted on each converge, and the downgrade guard — gated on `rke2_needs_upgrade` — never fired at all. The binary is now located through `rke2_binary_search_paths` (new variable, extend it for custom `INSTALL_RKE2_TAR_PREFIX` values).

### Added
- `el` molecule scenario (Rocky Linux 8 and 9 — both EL versions listed in `meta/main.yml`) covering the RHEL-family install path, wired into the CI matrix. Guards the RPM-layout regression above: with a broken probe the idempotence step fails.

## [1.4.1] - 2026-08-04

### Changed
- Documentation overhaul: the collection is positioned as CNI-agnostic (Cilium is a tuned default, not a requirement) in README and galaxy tags; new Quickstart and Dynamic inventories sections; variables grouped by area with `argument_specs` as the canonical reference; the outdated standalone-role migration section removed; release tags documented as annotated (signed optional).
- Examples rewritten from real stand experience: fully annotated static inventory (`examples/inventory/`) covering registries, air-gap, kubelet production profile, etcd snapshots, CIS, sysctl-vs-image conflicts and Fleet; new dynamic KubeVirt/Harvester example (`examples/inventory-kubevirt/`) with label-driven topology and the bootstrap-ordering / label-scoping / inventory-merge caveats.

## [1.4.0] - 2026-08-03

### Added
- `maksimrudakov.rke2.fleet` role and playbook: Rancher Fleet standalone (no Rancher Manager) — installs the `fleet-crd`/`fleet` charts from charts.rancher.io via node-local helm/kubectl, waits for the fleet-controller rollout and optionally registers a `GitRepo` with a basic-auth secret (empty token — public repo, no secret). Helm binary is installed automatically with checksum verification and amd64/arm64 detection (`fleet_helm_install: false` to skip, `fleet_helm_url` for air-gapped mirrors). Tags `install` / `gitrepo` allow token rotation and path updates without touching the installation. Re-runs with a pinned `fleet_version` are idempotent (the deployed chart is compared and the upgrade is skipped; `fleet_force_upgrade` pushes values changes); manifests with credentials go through mkstemp'ed files, never predictable `/tmp` paths. Covered by the `default` molecule scenario (install + idempotence guard + controller/agent verify); chart upgrades verified end-to-end (see TESTING.md).

## [1.3.0] - 2026-08-03

### Added
- `maksimrudakov.rke2.clustermesh_connect` playbook: connect two RKE2 clusters into a Cilium ClusterMesh — collects kubeconfigs from both server nodes (cluster names derived from the rendered HelmChartConfig, immune to two-inventory group_vars merging), merges contexts and drives `cilium clustermesh connect` / `status --wait` with the RKE2 specifics baked in (`rke2-cilium` helm release name, `--allow-mismatching-ca` by default). Requires the cilium CLI on the controller.

## [1.2.0] - 2026-07-31

### Fixed
- `rke2_cis_profile` was unusable: RKE2 in CIS mode requires the `etcd` system user and the shipped CIS sysctl profile, so `rke2-server` failed to start with `missing required: user: unknown user etcd`. When the profile is set, the role now creates the etcd user/group on servers and applies `rke2-cis-sysctl.conf` (tar and rpm layouts) before the service starts.
- Standalone `tasks_from: config` (the `reconfig` playbook path) rendered agent configs with an empty `server:` / `token:` — the join-parameter derivation lived only in `main.yml`, so the rke2-agent service failed to restart with "--server is required" (additional servers silently lost the `server:`/`token:` lines instead). Derivation is extracted to `join_params.yml` and included from both `main.yml` and `config.yml`.

### Added
- `maksimrudakov.rke2.remove_node` playbook with two explicit paths: graceful (`-e rke2_remove_hosts=<pattern>`: cordon → drain → delete the Node object → wipe the host with `rke2-uninstall.sh`; refuses to remove the kubectl delegate) and dead-host (`-e rke2_remove_dead_nodes=<name,...>`: delete Node objects from a live server when the VM is already gone — works even with a broken dynamic inventory via an inline `-i '<SERVER_IP>,'`). Building blocks available as role entry points `delete_node` and `uninstall`.
- etcd snapshot settings (servers only): `rke2_etcd_snapshot_schedule_cron`, `rke2_etcd_snapshot_retention`, `rke2_etcd_snapshot_dir`. Empty values keep RKE2 defaults; S3 upload via `rke2_extra_config`.
- `rke2_node_roles`: node roles for the ROLES column (`node-role.kubernetes.io/<role>` labels), e.g. `["worker"]`. Kubelet may not self-assign these (NodeRestriction), so the role reconciles them with kubectl over delegation after the node joins — missing roles are added, roles absent from the list are removed (RKE2-managed `control-plane`/`etcd`/`master` are never touched); also available standalone as the `node_roles` entry point.
- Role entry points `stop` / `start`: stop or start the `rke2-server` / `rke2-agent` service on a node. `rke2_stop_killall: true` additionally runs `rke2-killall.sh` after the stop — a plain service stop leaves pods and containers running by RKE2 design.

## [1.1.1] - 2026-07-30

### Fixed
- Examples and the `ha` molecule scenario used `node-role.kubernetes.io/runner=true` in `rke2_node_labels` — kubelet refuses to self-assign labels in that namespace (NodeRestriction) and crash-loops. Replaced with a plain label; the restriction is now documented for `rke2_node_labels`.

## [1.1.0] - 2026-07-30

### Added
- `rke2_manifests`: deploy arbitrary manifests to the server manifests directory (HelmChartConfig for any packaged component, HelmChart, plain resources) — the role is no longer Cilium-only for component tuning.
- Molecule `ha` scenario: 1 server + 1 agent deployed by the real `deploy` playbook — covers bootstrap, automatic token/URL derivation, agent join and runner labels/taints. 3-server etcd does not survive docker fsync latency; test additional-server joins on real hosts.

### Changed
- `rke2_disable_kube_proxy` default is now derived: `true` only when `rke2_cni` is `cilium`. Non-Cilium CNIs keep kube-proxy instead of silently losing service routing.

## [1.0.0] - 2026-07-30

Initial collection release. Supersedes the standalone `maksimrudakov.rke2` role (v1.1.0), which is included as `maksimrudakov.rke2.node`.

### Added
- Playbooks: `deploy`, `upgrade` (rolling, cordon/drain/wait/uncordon), `reconfig` (rolling, no drain), `rotate_certs`.
- Inventory contract `rke2_servers` / `rke2_agents`: the first server auto-bootstraps, joining nodes derive `rke2_server_url` and fetch the token from the bootstrap host automatically.
- Role entry points for day-2 operations: `token`, `cordon`, `drain`, `uncordon`, `wait_ready`, `rotate_certs`.
- Path variables `rke2_data_dir` / `rke2_kubectl` / `rke2_kubeconfig` instead of hardcoded paths.
- Example inventory: 3 servers + 3 workers + dedicated GitLab runner node.
- CI: ansible-lint, molecule matrix (`airgap` + `default`), collection build; release workflow with tag/version check and optional Galaxy publish.

### Changed
- `tasks_from: config` populates the restart-guard fact itself, so config-only runs restart a running service correctly.
- `config-server.yaml.j2` omits `server:` on the bootstrap node — `rke2_server_url` is safe to set cluster-wide.

[Unreleased]: https://github.com/MaksimRudakov/ansible-collection-rke2/compare/v1.4.3...HEAD
[1.4.3]: https://github.com/MaksimRudakov/ansible-collection-rke2/compare/v1.4.2...v1.4.3
[1.4.2]: https://github.com/MaksimRudakov/ansible-collection-rke2/compare/v1.4.1...v1.4.2
[1.4.1]: https://github.com/MaksimRudakov/ansible-collection-rke2/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/MaksimRudakov/ansible-collection-rke2/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/MaksimRudakov/ansible-collection-rke2/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/MaksimRudakov/ansible-collection-rke2/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/MaksimRudakov/ansible-collection-rke2/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/MaksimRudakov/ansible-collection-rke2/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/MaksimRudakov/ansible-collection-rke2/releases/tag/v1.0.0
