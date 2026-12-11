# percona-server-mirror

Mirror of Percona Server `audit_log.so` plugin tarballs used by `ansible-mysql`.

## Why Repackaged
Upstream Percona Server binary tarballs are `1.44 GiB - 1.83 GiB`, while `ansible-mysql` (`tasks/audit-log.yml`) only extracts one file (`lib/plugin/audit_log.so`) and discards the rest. Downloading the full 1.5+ GiB archive over NAT-throttled VM links (~80 KB/s) caused 60-minute pod timeouts in Argo workflows.

## How Repackaging Works
The GitHub Actions workflow (`.github/workflows/mirror.yml`, triggered via `workflow_dispatch`) downloads each upstream tarball from `downloads.percona.com` on a GitHub-hosted runner, extracts only `*/lib/plugin/audit_log.so`, and re-archives it under the **exact same filename** and **top-level directory structure** (`Percona-Server-<version>-Linux.x86_64.<glibc>/lib/plugin/audit_log.so`).

Because both the filename and internal path are preserved, `ansible-mysql` (`ansible.builtin.unarchive` with `extra_opts: ['--strip-components=1']`) works without any extraction changes.

## Releases & Sizes

| Release Tag | Asset | Repackaged Size | Upstream Size | Target OS |
| --- | --- | --- | --- | --- |
| `Percona-Server-8.4.7-7` | `Percona-Server-8.4.7-7-Linux.x86_64.glibc2.31.tar.gz` | 253,962 B (~248 KB) | 1.51 GiB | Ubuntu 20.04 (`focal`) |
| `Percona-Server-8.4.7-7` | `Percona-Server-8.4.7-7-Linux.x86_64.glibc2.35.tar.gz` | 253,700 B (~248 KB) | 1.51 GiB | Ubuntu 22.04 (`jammy`) / 24.04 (`noble`) |
| `Percona-Server-8.0.45-36` | `Percona-Server-8.0.45-36-Linux.x86_64.glibc2.31.tar.gz` | 523,674 B (~511 KB) | 1.83 GiB | Ubuntu 20.04 (`focal`) |
| `Percona-Server-8.0.45-36` | `Percona-Server-8.0.45-36-Linux.x86_64.glibc2.35.tar.gz` | 230,267 B (~225 KB) | 1.44 GiB | Ubuntu 22.04 (`jammy`) / 24.04 (`noble`) |

## Adding a New Version
1. Add the `base` and `full` version to the matrix in `.github/workflows/mirror.yml`.
2. Trigger the workflow: `gh workflow run mirror.yml -R gopaytech/percona-server-mirror`.
