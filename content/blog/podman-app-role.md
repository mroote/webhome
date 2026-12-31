---
title: "How the podman-app Ansible role turns variables into running containers"
date: 2026-12-22T10:00:00-05:00
draft: false
description: "A walkthrough of the podman-app role in ansible/cloud-inf: rootless Podman, Quadlet, systemd user services, configuration templates, cleanup, and day-two operations."
tags:
  - ansible
  - podman
  - systemd
  - quadlet
  - homelab
---

Most of the applications in my `ansible/cloud-inf` project run in Podman containers. Rather than repeating the same `podman run` commands and hand-written systemd files in every playbook, they share a role called `podman-app`.

The role is best understood as a **declarative deployment layer**. A service playbook describes the desired application with Ansible variables. The role turns that description into directories, configuration files, Podman Quadlet units, and running systemd services. Podman itself must already be installed and working on the host; the role does not bootstrap the container runtime.

This post walks through that path using the role at cloud-inf commit `2baf8ac`. It explains what the role manages, what it deliberately leaves alone, and how to inspect a deployment after Ansible finishes.

## The short version

A typical service playbook contains three things:

1. An application identity: name, OS user, group, and base directory.
2. A `podman_containers` list describing images, mounts, ports, environment variables, commands, and configuration templates.
3. An invocation of `roles/podman-app`.

The role then:

- creates the application user and group for rootless deployments;
- enables systemd lingering so the user manager survives logout;
- creates the application's data, configuration, key, and systemd directories;
- renders optional application configuration and TLS files;
- generates `.network`, `.pod`, and `.container` Quadlet files;
- reloads systemd so Quadlet generates the corresponding services;
- enables and starts those services; and
- installs a daily maintenance timer.

The important design choice is that **Ansible desired state becomes files, and systemd owns the runtime**. Ansible does not need to keep a long-lived connection to the container or supervise it after the playbook exits.

## A real deployment: VictoriaMetrics

`playbooks/services/victoria_metrics.yml` is a good example because it is mostly declarative. Simplified slightly, its first play looks like this:

```yaml
- name: Deploy VictoriaMetrics
  hosts:
    - backend-2.lan
  become: true
  vars:
    podman_app_user: vicmetrics
    podman_app_group: vicmetrics
    podman_app_name: victoria-metrics
    podman_dir: "/opt/{{ podman_app_name }}"
    podman_data_dir: "{{ podman_dir }}/data"
    podman_conf_dir: "{{ podman_dir }}/conf"

    podman_host_dirs:
      - path: "{{ podman_data_dir }}"
        owner: "{{ podman_app_user }}"
        group: "{{ podman_app_group }}"
        mode: "0755"
      - path: "{{ podman_conf_dir }}"
        owner: "{{ podman_app_user }}"
        group: "{{ podman_app_group }}"
        mode: "0755"

    podman_containers:
      - podman_container_name: victoriametrics
        podman_image_name: docker.io/victoriametrics/victoria-metrics
        podman_image_version: v1.151.0
        podman_container_volumes:
          - "{{ podman_data_dir }}:/storage"
          - "{{ podman_conf_dir }}:/etc/prometheus"
        podman_container_publish_ports:
          - "127.0.0.1:8428:8428"
          - "127.0.0.1:8089:8089"
          - "127.0.0.1:8089:8089/udp"
        podman_container_env:
          - "TZ=America/Toronto"
        podman_container_templates: []
        podman_app_exec: >
          -retentionPeriod=12w
          -storageDataPath=/storage
          -httpListenAddr=:8428
          -influxListenAddr=:8089

  roles:
    - roles/podman-app
```

There is no `podman run` task and no hand-maintained `victoriametrics.service` file. The playbook describes the application; the role supplies the deployment mechanics.

The same file has a second play for `vmagent`. That play adds a `podman_container_templates` entry which renders a Prometheus configuration before the container unit is written. This is a useful distinction:

- **Role defaults** provide common paths and behavior.
- **Playbook variables** describe this particular application.
- **Application templates** render service-specific configuration.
- **Role templates** render the Quadlet and maintenance units.

## What happens during a role run

### 1. Establish identity and persistence

For the default rootless mode, the role looks up the requested user and group with `getent`, creates them if necessary, and sets the application directory as the user's home. Optional supplementary groups are appended rather than replacing existing membership.

It then runs:

```bash
loginctl enable-linger <app-user>
```

Linger is essential. Without it, systemd can stop the user manager when the last login session ends. With it, rootless containers can start at boot and continue running after an administrator disconnects.

The role also records the numeric UID and GID for later tasks. Those values are needed for paths such as `/run/user/<uid>` and for containers that must write to host directories with the correct ownership.

There is a deliberate check-mode safeguard here. A new account does not exist during an Ansible `--check` run, so its UID cannot yet be known. The role fails with an explanation instead of rendering a broken path such as `/run/user/`. The first deployment of a new user therefore needs a real run, not only a check run.

### 2. Create the filesystem layout

The defaults derive a consistent layout from `podman_dir`, normally `/opt/<app>`:

```text
/opt/<app>/
├── data/                         # persistent application data
├── conf/                         # rendered application configuration
├── keys/                         # optional TLS certificate and key
└── .config/
    ├── containers/systemd/       # Quadlet .container/.pod/.network files
    └── systemd/user/             # maintenance service and timer
```

Additional paths can be declared through `podman_host_dirs`, including per-directory owner, group, and mode. This is useful when an application needs storage outside the standard layout.

If `tls_cert` and `tls_key` are defined and non-empty, the role also writes them to the key directory. The private key is mode `0600`; the certificate is `0644`. In the wider project, those values commonly come from HashiCorp Vault lookups rather than files committed to Git.

### 3. Render Quadlet source files

[Quadlet](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html) lets systemd generate and manage Podman resources from small declarative unit files. The role writes these files as the application user in rootless mode, or as root in rootful mode.

For the VictoriaMetrics example, the essential generated container unit is equivalent to:

```ini
[Unit]
Description=victoriametrics podman container

[Container]
Image=docker.io/victoriametrics/victoria-metrics:v1.151.0
ContainerName=victoriametrics
UserNS=keep-id
Volume=/opt/victoria-metrics/data:/storage
Volume=/opt/victoria-metrics/conf:/etc/prometheus
PublishPort=127.0.0.1:8428:8428
PublishPort=127.0.0.1:8089:8089
PublishPort=127.0.0.1:8089:8089/udp
Environment=TZ=America/Toronto
Exec=-retentionPeriod=12w -storageDataPath=/storage -httpListenAddr=:8428 -influxListenAddr=:8089

[Service]
Restart=always
RestartSec=15
TimeoutStartSec=600

[Install]
WantedBy=default.target
```

The actual template supports more than this example shows: custom DNS servers, additional hosts, devices, capabilities, ulimits, extra Podman arguments, stop timeouts, and required mount points. `UserNS=keep-id` is the default outside a pod, which helps the container user map cleanly to the owning host account.

The `[Service]` restart policy belongs to the generated systemd service. If the container exits, systemd restarts it rather than relying on a shell loop or an Ansible task that is no longer running.

### 4. Let systemd generate and start the services

After writing the Quadlet files, the role reloads the appropriate systemd manager. Quadlet turns:

```text
victoriametrics.container
```

into a runtime service named:

```text
victoriametrics.service
```

The role then enables and starts that service. Setting `podman_app_enabled: false` keeps the configuration deployed but stops and disables the services instead.

Changed configuration and container templates notify restart handlers. A second run with no changes should leave the application alone; the role has a Molecule idempotence scenario specifically for this behavior.

One operational consequence is worth remembering: **a restart is tied to rendered changes**. If you edit something out of band without changing the generated files, rerunning Ansible may not restart the process. In that case, restart the service explicitly.

## Rootless is the default, but not the only mode

The default is `podman_rootful: false`. The role uses the application account and its **systemd user manager**. Quadlet files live under `/opt/<app>/.config/containers/systemd`, and services are controlled with `systemctl --user` as that account.

Setting `podman_rootful: true` changes the boundary:

| Concern | Rootless default | `podman_rootful: true` |
|---|---|---|
| Runtime identity | Dedicated application user | root |
| systemd scope | `user` | `system` |
| Quadlet directory | `/opt/<app>/.config/containers/systemd` | `/etc/containers/systemd` |
| Maintenance units | `/opt/<app>/.config/systemd/user` | `/etc/systemd/system` |
| Boot target | `default.target` | `multi-user.target` |
| User runtime environment | Required | Not required |

Rootless mode is the better default for ordinary applications because a compromised container does not automatically become host root. Rootful mode is useful when a workload genuinely needs system-level privileges or integration.

### The non-interactive user-systemd detail

Running `systemctl --user` from root or from CI is not quite the same as running it in an interactive login session. The role supplies both:

```text
XDG_RUNTIME_DIR=/run/user/<uid>
DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/<uid>/bus
```

The first variable locates the user's runtime directory. The second locates that user's D-Bus session socket. Omitting the second commonly produces an error about failing to connect to the user-scope bus.

This is not just an Ansible implementation detail. The same environment is needed when debugging a rootless service manually.

## Pods and networks are optional building blocks

A single container needs only its `.container` file. More complicated applications can add:

- `podman_network_name` to render a `.network` unit, optionally with a subnet, gateway, DNS, driver, and other network settings;
- `podman_pod_name` to render a `.pod` unit and attach every container in `podman_containers` to that pod.

The Forgejo runner deployment is a concrete multi-container example. Its `forgejo-runner` pod contains:

- `forgejo-podman`, which exposes a Podman API service for CI jobs; and
- `forgejo-actions`, which runs the Forgejo Actions runner and connects to that API over the pod's shared localhost network.

That is the main advantage of a pod here: the two processes can communicate through `127.0.0.1` without publishing the API on a host port. The playbook can still give each container its own image, command, mounts, environment, and privileges.

Ports require extra care with pods because members share a network namespace. The role can render `PublishPort` on either a container or a pod, so check the resulting Podman command and avoid two members claiming the same host port. The role's `pod-with-network` and `multi-container-pod` Molecule scenarios cover the basic composition patterns.

## Configuration changes and certificate renewal

Application configuration is rendered through each container's `podman_container_templates` list. Each entry has a `src` and `dest`, so a playbook can generate an `.ini`, YAML, XML, or other service-specific file before starting the container.

TLS has an additional subtlety. Copying a renewed certificate onto disk does not make an already-running process load it. A normal `state: started` task leaves a running service alone, and a restart notification earlier in the run can be lost when later start tasks execute.

The role therefore records when the TLS files changed and performs an explicit restart **after** the units have been started:

- restart the pod service when the application uses a pod; or
- restart each container service when it does not.

That ordering is intentional. It prevents a certificate rollout from appearing successful while the process continues serving the old certificate.

Container units can contain environment secrets, so the container-unit rendering task uses `no_log` by default through `podman_app_no_log: true`. This hides that task's details and diff output. It can be disabled temporarily when debugging a failed render, but should not be left off casually on a shared CI log. The setting is scoped to that task; separate application-configuration templates still need their own secret-handling review.

## Updates, removal, and maintenance

### Removing a container from the desired state

Before rendering new units, the role builds the expected set of `.container`, `.pod`, and `.network` filenames. It compares that set with files already in the Quadlet directory.

For files no longer expected, and when `podman_app_cleanup_old_units` is true, the role attempts to stop and disable the corresponding service, deletes the old Quadlet source file, and reloads systemd. This is intended to converge the generated configuration when a container or network leaves the desired state.

There are two caveats in the current implementation. First, the cleanup task maps every `.container`, `.pod`, and `.network` suffix to plain `.service`. That matches a container such as `redis.container` → `redis.service`, but not the `<pod>-pod.service` and `<network>-network.service` names used by the role's start tasks and current Quadlet. The stop task ignores errors, so a stale pod or network service may need to be stopped explicitly before its source file is removed. Second, several plays can share one OS user and Quadlet directory. The media playbooks disable this cleanup for their standalone qBittorrent and slskd plays so one play's expected-unit list cannot remove another play's units.

This cleanup does **not** provide general data lifecycle management. Application directories, mounted volumes, external databases, and Vault secrets are not automatically erased. That separation is important: deleting a workload definition should not implicitly delete its persistent data.

### Daily cleanup

Each role invocation also writes `app-maint.service` and `app-maint.timer`. The timer runs daily with up to one hour of randomized delay and uses `Persistent=true`, so a missed run can be caught up after downtime. These names are fixed, so applications sharing a systemd user or system scope also share the same maintenance unit names rather than getting an app-specific timer.

The service executes:

```bash
podman system prune -a --force
```

This removes unused Podman resources, including unused images, for that user or system scope. It is convenient, but it is also destructive maintenance rather than a no-op. The randomized delay helps avoid every application on a host pruning at exactly the same time. Because the unit names are shared within a scope, multiple role invocations converge on the same timer rather than creating independent schedules.

### Full teardown is a separate operation

`playbooks/cleanup-podman-app.yml` handles deliberate removal of an entire deployment. It can stop units, remove containers and processes, delete the application directory, and remove the OS user, group, and linger configuration.

It requires an explicit host limit and application name, and supports a dry run:

```bash
make run-playbook playbook=cleanup-podman-app limit=<host> \
  extra_args='-e cleanup_app=<name> -e cleanup_dry_run=true'
```

The real teardown defaults to deleting both data and the OS user. `cleanup_remove_data=false` preserves `/opt/<app>`, and `cleanup_remove_user=false` preserves the account. Vault secrets are not touched. This playbook deserves the same care as any irreversible `rm -rf` operation.

## Inspecting a running application

The project wraps remote inspection in Makefile targets so the builder container and user-systemd environment stay consistent.

Check the generated service:

```bash
make debug-app HOST=backend-2.lan USER=vicmetrics \
  CMD="status --no-pager victoriametrics.service"
```

Inspect containers and recent logs as the same user:

```bash
make debug-podman HOST=backend-2.lan USER=vicmetrics CMD="ps -a"
make debug-podman HOST=backend-2.lan USER=vicmetrics \
  CMD="logs --tail 100 victoriametrics"
```

On the host itself, the equivalent rootless inspection needs the user runtime environment:

```bash
sudo -u vicmetrics -s
cd /tmp
export XDG_RUNTIME_DIR=/run/user/$(id -u)
export DBUS_SESSION_BUS_ADDRESS=unix:path=${XDG_RUNTIME_DIR}/bus

systemctl --user status victoriametrics.service
journalctl --user -u victoriametrics.service -n 100
podman ps -a
podman logs --tail 100 victoriametrics
```

The unit name is the container name plus `.service`, not `podman-<name>.service`. For a pod, inspect `<pod>-pod.service` as well as the individual container services.

## How the role is tested

The role has Molecule scenarios for the behaviors that are easy to regress:

- basic rootless and rootful deployment;
- multi-container pods and custom networks;
- pods combined with networks;
- configuration templates and TLS;
- volumes, environment, devices, and capabilities;
- host networking;
- stale-unit cleanup;
- the maintenance timer;
- disabled applications; and
- second-run idempotence.

A single scenario can be run through the project's builder environment:

```bash
ALLOW_BROKEN_CONDITIONALS=1 \
  make molecule-test-one scenario=multi-container-pod
```

These scenarios are valuable because the role crosses several boundaries at once: Ansible, Unix accounts, filesystem permissions, Podman, Quadlet, and two different systemd scopes. They are a test suite to run and maintain, not proof that every scenario currently passes. At this revision, CI runs only the `podman-app/default` scenario for this role and marks Molecule results as report-only while scenario failures are tracked separately. A syntactically valid playbook alone does not prove that the resulting service can start, and a green CI job does not prove the full Molecule matrix passed.

## The mental model I use

When working on a `podman-app` service, I separate the problem into four layers:

1. **Desired application:** the playbook's `podman_*` variables and `podman_containers` list.
2. **Rendered configuration:** files under `/opt/<app>` and the Quadlet directory.
3. **Generated runtime:** the systemd services Quadlet creates from those files.
4. **Actual container:** what `podman ps`, service status, and logs report.

If a deployment is wrong, those layers give a useful debugging path. Check the variables, inspect the rendered file, check the generated service, then inspect the container. It is usually much faster than treating the whole role as a black box.

That separation is also why the role works well for this project. Application playbooks stay readable, common deployment behavior stays consistent, and systemd remains responsible for keeping the workload running long after Ansible has disconnected.
