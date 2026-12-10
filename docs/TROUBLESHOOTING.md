# Troubleshooting

Common issues and how to resolve them.

---

## Table of Contents

- [Token / auth errors](#token--auth-errors)
- [Rate limits](#rate-limits)
- [Idempotency issues](#idempotency-issues)
- [Teardown safety errors](#teardown-safety-errors)
- [Offline testing with molecule](#offline-testing-with-molecule)
- [Useful commands reference](#useful-commands-reference)

---

## Token / auth errors

### `hcloud_api_token is empty`

**Symptom:** The role aborts with:
```
ASSERT FAILED: hcloud_api_token is empty. Export HCLOUD_TOKEN or inject from Vault.
```

**Cause:** `hcloud_provision: true` but no token was provided.

**Fix:** Export the token before running, or pass it via HashiCorp Vault / Ansible Vault:

```bash
# Option 1: environment variable
export HCLOUD_TOKEN="your-api-token"
ansible-playbook site.yml

# Option 2: Ansible extra-vars (only for testing, not recommended for production)
ansible-playbook site.yml -e hcloud_api_token="your-api-token"
```

For production, use a lookup at consume time:
```yaml
hcloud_api_token: "{{ lookup('community.hashi_vault.vault_kv2_get', 'hetzner/token').secret.value }}"
```

### `401 Unauthorized` from Hetzner API

**Symptom:** Module fails with an authentication error even though `HCLOUD_TOKEN` is set.

**Causes:**

| Error | Cause | Fix |
|---|---|---|
| Token has been deleted or rotated | Old token in environment | Generate a new token in Hetzner Cloud console under Security > API Tokens |
| Token has insufficient permissions | Read-only token used | Create a Read & Write token |
| Wrong project token | Token belongs to a different Hetzner project | Verify you are using the token for the correct project |

### `check_mode` unexpectedly hits the API

**Cause:** `hetzner.hcloud.*` modules query the live API even under `--check` to compute diffs. This is a known limitation of the collection.

**Fix:** For offline runs, use `hcloud_provision: false` instead of `--check`:
```bash
ansible-playbook site.yml -e hcloud_provision=false
```

The offline molecule scenario (`molecule test -s default`) uses this approach and requires no token.

### `could not resolve the module_defaults group hetzner.hcloud.all`

**Symptom:** The play fails before any task runs with `Error loading module_defaults: could not resolve the module_defaults group hetzner.hcloud.all`.

**Cause:** The `hetzner.hcloud` collection is not installed (or not on `ANSIBLE_COLLECTIONS_PATH`). Ansible resolves the role's `module_defaults` group when it loads the play, so this happens before the role's preflight check can run.

**Fix:** `ansible-galaxy collection install -r requirements.yml`.

### `hetzner.hcloud X found; this role needs >=6.9.0,<8.0.0`

**Cause:** The preflight check found a collection version outside the supported range (`0.0.0` means `ansible-galaxy collection list` did not find it). The check reads the first match in collection search path order, which is the version Ansible loads, and also runs under `--check`.

**Fix:** `ansible-galaxy collection install -r requirements.yml --force` (or remove the older copy that shadows it).

The message says `>=7.1.0` when a load balancer service sets `health_check`: older collection versions re-send the health check on every run, so the role refuses them for it.

---

## Rate limits

**Symptom:** Tasks fail intermittently with `429 Too Many Requests`.

**Cause:** Hetzner Cloud API limits requests per second per project. Creating many resources in quick succession (e.g. 10+ servers in one play) can hit the limit.

**Fix:**

- The `hetzner.hcloud` collection handles most rate limit retries transparently.
- If you are creating large numbers of resources, introduce delays using `loop_control.pause`:

```yaml
# In your custom task (not this role's internals)
loop_control:
  pause: 1   # seconds between iterations
```

- For very large infrastructure, provision resources in batches across multiple plays.

---

## Idempotency issues

### Server already exists with different attributes

**Symptom:** Changing `server_type`, `image`, or `location` on an existing server has no effect, or a resize warns `You can not upgrade a running instance`.

**Cause:** `image` and `location` are create-time only; the `hetzner.hcloud.server` module never recreates a server. A `server_type` change needs the server powered off.

**Fix:**

- To resize: change `server_type` and set `force: true` on that `hcloud_servers` entry so the module may power the server off (add `upgrade_disk: true` to grow the disk too; such a server can no longer be downgraded).
- To rebuild with a new image: not wrapped by this role (per-server `state` is only `present` or `absent`); call `hetzner.hcloud.server` with `state: rebuild` directly.
- To change location: destroy and recreate (set `state: absent` with `hcloud_allow_teardown: true`, then `state: present`).

### SSH keys not appearing on an existing server

**Cause:** `ssh_keys` is a creation-time-only attribute. Adding or removing keys from the list has no effect on a running server.

**Fix:** Manage SSH keys at the OS level (`authorized_keys`) for existing servers.

### Changed SSH public key is not applied

**Symptom:** After changing `public_key` of an `hcloud_ssh_keys` entry the run is green but warns "has a different public key than the one provided. Use the force=true argument", and new servers still get the old key.

**Cause:** `hetzner.hcloud.ssh_key` does not replace a stored key unless asked to.

**Fix:** Set `force: true` on that entry. The role then deletes and recreates the key, so servers created afterwards get the new one. Existing servers keep their `authorized_keys`; push the new key to them at the OS level.

### Firewall rules reordering

**Symptom:** The task reports `changed` every run even though rules look the same.

**Cause:** The Hetzner API may return rules in a different order. The `firewall` module compares the full list declaratively.

**Fix:** This is typically harmless (idempotent effect, just reports changed). If it is disruptive, ensure your rule order in `hcloud_firewalls[].rules` matches the canonical order returned by the API.

---

## Teardown safety errors

### `A resource is set to state=absent but hcloud_allow_teardown is false`

**Symptom:** The role aborts during `validate.yml` with this message.

**Cause:** `hcloud_allow_teardown: false` (the default) prevents any accidental destruction.

**Fix:** Always pass teardown permission explicitly on the CLI - never set it to `true` in a vars file committed to the repo:

```bash
ansible-playbook teardown.yml \
  -e hcloud_allow_teardown=true \
  --tags servers,server_networks   # scope to specific resources
```

### Resources not deleted after teardown

**Symptom:** Resources still appear in the Hetzner Cloud console after running with `state: absent`.

**Cause:** The resource is missing from the teardown vars, or its entry does not resolve to `state: absent` (per-item `state` overrides `hcloud_state`).

**Fix:** List every resource to remove with `state: absent` (or set `hcloud_state: absent`). The role runs present items first, then deletes absent items in reverse dependency order:
1. `load_balancers` (deleting the LB removes its services, targets and network attachment)
2. `volumes`
3. `floating_ips` (unassigned first)
4. `server_networks` (detach before deleting servers)
5. `servers`
6. `primary_ips` (after the servers: Hetzner only unassigns a Primary IP from a powered-off server, and deleting the server releases it)
7. `placement_groups`
8. `firewalls` (removed from remaining label selectors first)
9. `subnetworks`
10. `networks`
11. `ssh_keys`

Deleting a subnet or attachment whose parent is already gone is treated as done, so a teardown can be re-run. `examples/teardown.yml` removes everything in one pass.

---

## Offline testing with molecule

### `molecule test -s default` works without HCLOUD_TOKEN

The `default` molecule scenario is deliberately offline-safe. It sets `hcloud_provision: false`, which stops the role before any `hetzner.hcloud.*` module is invoked. No token is needed.

Do not attempt to use `--check` mode as an offline substitute - the collection still authenticates and queries the live API even under `--check`.

### `molecule test -s live` requires a real token

The `live` scenario creates actual Hetzner Cloud resources. It is not part of the default CI pipeline; CI runs it only when started by hand (the `Live` workflow, `workflow_dispatch`, with the `HCLOUD_TOKEN` repository secret). To run it locally:

```bash
export HCLOUD_TOKEN="your-throwaway-project-token"
molecule test -s live   # always destroys resources at the end
```

Use a dedicated throwaway Hetzner project for this. Resources are automatically destroyed at the end of `molecule test` even if verify fails.

### `MOLECULE_IMAGE` variable

The `default` scenario uses `geerlingguy/docker-debian12-ansible:latest` by default. To test on a different distro:

```bash
MOLECULE_IMAGE="geerlingguy/docker-ubuntu2404-ansible:latest" molecule test -s default
```

---

## Useful commands reference

```bash
# Offline validate + lint (no token needed)
export PATH="$HOME/.venvs/ansible-roles/bin:$PATH"
yamllint .
ansible-lint --profile production .
ansible-playbook --syntax-check molecule/default/converge.yml

# Offline molecule (no token needed)
molecule test -s default

# Live molecule (token required, creates billable resources)
export HCLOUD_TOKEN="your-token"
molecule test -s live

# Validate YAML parses correctly (CI test)
python3 -c "import yaml; yaml.safe_load(open('.github/workflows/ci.yml'))"

# Count argument_specs entries vs defaults entries
grep -c '^\s\{6\}hcloud_' meta/argument_specs.yml
grep -c '^hcloud_' defaults/main.yml

# Teardown (scoped to servers only)
ansible-playbook examples/teardown.yml \
  -e hcloud_allow_teardown=true \
  --tags servers,server_networks
```
