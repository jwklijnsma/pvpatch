# Integrations

| Path | What |
| --- | --- |
| `checkmk/pvpatch` | Checkmk local check (`/usr/lib/check_mk_agent/local/`): OK, WARN on reboot recommended or no livepatch, CRIT on failure or expiry, with metrics |
| `hooks/90-notify` | Hook that posts every load to a webhook (ntfy, Matrix, Slack, …) |
| `ansible/roles/pvpatch` | Installs and configures the agent |
| `ansible/rollout.yml` | One node at a time, canary group first, stops at the first unhealthy node |
| `prometheus/pvpatch.rules.yml` | Alerting rules: failed apply, stuck transition, interrupted operation, quarantine, stale metrics, expiry |
| `demo/demo.sh` | Terminal demo for recordings (test nodes only) |

Prometheus: the agent writes `pvpatch.prom` for the node_exporter textfile
collector (`textfile_dir`) when `apply`, `boot`, `revert` or `status`
finishes, not during a transition. On canary nodes, run `pvpatch status`
every few minutes (timer or cron) so the values stay current.

| Signal | Meaning | Operator? |
| --- | --- | --- |
| `pvpatch_failed == 1` | last operation failed; the agent backed out to the previous level | yes, read `pvpatch status` (last error) |
| `pvpatch_transition_in_progress == 1` for minutes | the reversal of a stalled transition stalled too; the agent stopped | yes, never force |
| `pvpatch_info{state=~"fetched\|verified\|loading"}` for minutes | an operation was interrupted; the level gets quarantined | look why (crash, kill, reboot) |
| `pvpatch_quarantined > 0` | a level is not loaded again automatically | decide: `pvpatch apply` or wait for a fixed level |
| exit code of `pvpatch status` | 0 ok, 10 reboot required, 11 not active, 12 expired, 20 failed or in progress | for scripts and Checkmk |

Validate the rules with `promtool check rules contrib/prometheus/pvpatch.rules.yml`.

Ansible example:

```yaml
# group_vars/pvpatch_nodes.yml
pvpatch_repository: https://klp.example.org
pvpatch_manifest_key: files/manifest.pub
pvpatch_ring: stable
pvpatch_settings:
  delay_hours: 24
```

```bash
ansible-playbook -i inventory site.yml          # applies roles/pvpatch
ansible-playbook -i inventory contrib/ansible/rollout.yml
```
