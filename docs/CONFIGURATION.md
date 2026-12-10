# Configuration Reference

Full variable reference for the `ansible-role-hetzner-cloud` role. All variables are defined with defaults in [`defaults/main.yml`](../defaults/main.yml). Every variable listed here has a corresponding entry in [`meta/argument_specs.yml`](../meta/argument_specs.yml).

---

## Table of Contents

- [Auth](#auth)
- [Global behaviour](#global-behaviour)
- [SSH Keys](#ssh-keys-hcloud_ssh_keys)
- [Networks](#networks-hcloud_networks)
- [Subnetworks](#subnetworks-hcloud_subnetworks)
- [Firewalls](#firewalls-hcloud_firewalls)
- [Placement Groups](#placement-groups-hcloud_placement_groups)
- [Servers](#servers-hcloud_servers)
- [Server-Network Attachments](#server-network-attachments-hcloud_server_networks)
- [Primary IPs](#primary-ips-hcloud_primary_ips)
- [Floating IPs](#floating-ips-hcloud_floating_ips)
- [Volumes](#volumes-hcloud_volumes)
- [Load Balancers](#load-balancers-hcloud_load_balancers)

---

## Auth

| Variable | Type | Default | Required | Description |
|---|---|---|---|---|
| `hcloud_api_token` | str | `$HCLOUD_TOKEN` | No | API token for the Hetzner Cloud API. Resolved from the `HCLOUD_TOKEN` environment variable when not set. Source from HashiCorp Vault or Ansible Vault. Never hardcode. |

Token resolution order (first non-empty wins):
1. `hcloud_api_token` explicitly passed (e.g. from `lookup('community.hashi_vault.vault_kv2_get', ...)`)
2. `HCLOUD_TOKEN` environment variable

An empty token aborts the role with a clear error when `hcloud_provision: true`.

---

## Global behaviour

| Variable | Type | Default | Required | Description |
|---|---|---|---|---|
| `hcloud_provision` | bool | `true` | No | Master kill-switch. Set `false` to skip all `hetzner.hcloud.*` API tasks (offline/validate-only mode). The offline molecule scenario relies on this. |
| `hcloud_state` | str | `present` | No | Global default state for all resources. `present` or `absent`. Per-resource `state:` overrides this. |
| `hcloud_allow_teardown` | bool | `false` | No | Hard guard against accidental destruction. Any resource with `state: absent` aborts unless this is `true`. Pass as `-e hcloud_allow_teardown=true` on CLI. |
| `hcloud_no_log` | bool | `true` | No | Suppress task output that may contain the API token or cloud-init join tokens. Set `false` temporarily for debugging. |
| `hcloud_default_location` | str | `nbg1` | No | Fallback Hetzner Cloud location slug for servers, primary IPs and load balancers when not specified per-resource. Subnetworks without `network_zone` get its network zone. Server types sold differ per location and change over time; check the Hetzner Console. |
| `hcloud_default_image` | str | `debian-12` | No | Fallback OS image for servers when not specified per-resource. |
| `hcloud_managed_label_key` | str | `managed-by` | No | Label key stamped on every created resource to identify what this role owns and enable dynamic inventory grouping. |
| `hcloud_managed_label_value` | str | `ansible-hetzner-cloud` | No | Label value paired with `hcloud_managed_label_key` on all created resources. |
| `hcloud_write_inventory` | bool | `false` | No | When `true`, renders `templates/hcloud_inventory.yml.j2` to `hcloud_inventory_path`. Useful for pipelines without a dynamic inventory plugin. |
| `hcloud_inventory_path` | str | `""` | No | Destination file path for the rendered static inventory. Required (non-empty) when `hcloud_write_inventory: true`. |
| `hcloud_inventory_groups` | dict | `{server_nodes: control-plane, agent_nodes: worker, proxy_hosts: proxy, vault: vault}` | No | Static inventory groups as group name -> value of the servers' `role` label. Servers whose role label matches no value, or that have none, are written under `ungrouped`. |

---

## SSH Keys (`hcloud_ssh_keys`)

List of SSH public key dicts to upload to Hetzner Cloud.

```yaml
hcloud_ssh_keys:
  - name: ops-key
    public_key: "{{ lookup('ansible.builtin.file', '~/.ssh/ops.pub') }}"
    labels:
      team: platform
    state: present
```

| Sub-key | Type | Required | Description |
|---|---|---|---|
| `name` | str | Yes | SSH key name (unique identifier in Hetzner Cloud). |
| `public_key` | str | No | SSH public key string. Required when `state: present`. |
| `labels` | dict | No | Arbitrary key/value labels. |
| `force` | bool | No | Default `false`. Recreate the key in Hetzner Cloud when `public_key` differs from the stored one. Without it the module only warns and the old key stays. Existing servers keep their `authorized_keys` either way; only servers created afterwards get the new key. |
| `state` | str | No | Per-resource state override. Defaults to `hcloud_state`. |

---

## Networks (`hcloud_networks`)

Private RFC1918 networks for node-to-node traffic and pod/CNI networking.

```yaml
hcloud_networks:
  - name: prod-net
    ip_range: "10.0.0.0/16"
    labels:
      cluster: prod
    state: present
```

| Sub-key | Type | Required | Description |
|---|---|---|---|
| `name` | str | Yes | Network name. |
| `ip_range` | str | No | CIDR block for the network. Required when `state: present`. |
| `expose_routes_to_vswitch` | bool | No | Expose routes to the vSwitch connected to this network. Only relevant when subnets of type `vswitch` are attached. |
| `delete_protection` | bool | No | Prevent accidental deletion of this network. |
| `labels` | dict | No | Arbitrary key/value labels. |
| `state` | str | No | Per-resource state override. |

---

## Subnetworks (`hcloud_subnetworks`)

Subnets within private networks. Parent network must already exist.

```yaml
hcloud_subnetworks:
  - network: prod-net
    type: cloud
    network_zone: eu-central
    ip_range: "10.0.1.0/24"
    state: present
```

| Sub-key | Type | Required | Description |
|---|---|---|---|
| `network` | str | Yes | Parent network name. |
| `type` | str | Yes | Subnet type: `cloud`, `server`, or `vswitch`. `server` is deprecated by Hetzner (removed 2027-04-15); use `cloud`, which is functionally equivalent. |
| `network_zone` | str | No | Network zone (e.g. `eu-central`). Defaults to the zone of `hcloud_default_location`: `eu-central` for `fsn1`, `nbg1` and `hel1`, `us-east` for `ash`, `us-west` for `hil`, `ap-southeast` for `sin`. Required for any other location. |
| `ip_range` | str | Yes | CIDR block for this subnet. |
| `vswitch_id` | int | No | vSwitch ID (required when `type: vswitch`). |
| `state` | str | No | Per-resource state override. |

---

## Firewalls (`hcloud_firewalls`)

Firewall resources with embedded rules and optional bindings to servers or label selectors.

```yaml
hcloud_firewalls:
  - name: k8s-cp-fw
    rules:
      - direction: in
        protocol: tcp
        port: "6443"
        source_ips:
          - "0.0.0.0/0"
          - "::/0"
        description: kube-apiserver
    apply_to:
      - label_selector: "role=control-plane"
      - server: bastion-01
    labels:
      cluster: prod
    state: present
```

| Sub-key | Type | Required | Description |
|---|---|---|---|
| `name` | str | Yes | Firewall name. |
| `rules` | list[dict] | No | List of firewall rule dicts (see below). |
| `apply_to` | list[dict] | No | Bindings to servers or label selectors (see below). Label selectors are bound before the servers are created, so a matching new server has the firewall from the start; `server` entries are bound after the servers, so a server created in the same run can be bound. |
| `labels` | dict | No | Arbitrary key/value labels. |
| `state` | str | No | Per-resource state override. |

Firewall rule sub-keys:

| Key | Values | Description |
|---|---|---|
| `direction` | `in` / `out` | Traffic direction. |
| `protocol` | `tcp`, `udp`, `icmp`, `esp`, `gre` | Protocol. |
| `port` | `"443"` / `"1024-5000"` | Port or range (for `tcp`/`udp`). |
| `source_ips` | list[str] | CIDR list (for `in` rules). |
| `destination_ips` | list[str] | CIDR list (for `out` rules). |
| `description` | str | Human-readable label. |

`apply_to` entry sub-keys (each entry needs exactly one of `label_selector` or `server`; unknown keys are rejected):

| Key | Type | Description |
|---|---|---|
| `label_selector` | str | Label selector to bind, e.g. `role=control-plane`. |
| `server` | str | Server name to bind. |
| `state` | str | `present` (default) or `absent`. |

Bindings are additive: deleting an entry from `apply_to` does **not** unbind the firewall, so its rules keep applying. To remove a binding, keep the entry with `state: absent` (this requires `hcloud_allow_teardown: true`), run the role, then delete the entry.

A `server` entry must agree with that server's own `firewalls` list in `hcloud_servers`, if the server sets one: `hetzner.hcloud.server` enforces that list as complete, so a firewall bound through `apply_to` but missing from the list would be removed and re-added on every run (and the server would briefly lose its rules). Validation fails on a mismatch: list the firewall in the server's `firewalls` (or drop `firewalls` from that server) for a present binding, and remove it from the list for a binding set to `absent`.

---

## Placement Groups (`hcloud_placement_groups`)

Anti-affinity groups for HA control-plane nodes.

```yaml
hcloud_placement_groups:
  - name: cp-spread
    type: spread
    labels:
      cluster: prod
    state: present
```

| Sub-key | Type | Required | Description |
|---|---|---|---|
| `name` | str | Yes | Placement group name. |
| `type` | str | Yes | Placement strategy. Only `spread` is available. |
| `labels` | dict | No | Arbitrary key/value labels. |
| `state` | str | No | Per-resource state override. |

---

## Servers (`hcloud_servers`)

Compute instances. SSH key, firewall, and network resources must be created before servers.

```yaml
hcloud_servers:
  - name: cp-01
    server_type: cx33
    image: debian-12
    location: nbg1
    ssh_keys:
      - ops-key
    firewalls:
      - k8s-cp-fw
    placement_group: cp-spread
    enable_ipv4: true
    enable_ipv6: false
    backups: false
    labels:
      role: control-plane
      cluster: prod
    state: present
```

| Sub-key | Type | Default | Required | Description |
|---|---|---|---|---|
| `name` | str | - | Yes | Server name (unique in the project). |
| `server_type` | str | - | No | Server type slug (e.g. `cx23`, `cx33`, `cx43`). Required when `state: present`. |
| `image` | str | `hcloud_default_image` | No | OS image slug. |
| `location` | str | `hcloud_default_location` | No | Location slug. Placement is by location only (Hetzner removed `datacenter` on 2026-07-01). |
| `ssh_keys` | list[str] | `[]` | No | SSH key names to associate at creation time (create-time only). |
| `firewalls` | list[str] | `[]` | No | Firewall names to apply. When set, the module enforces it as the server's complete list and removes any other firewall, so it must include every firewall that binds this server through `apply_to` `server` (validation rejects a mismatch). |
| `placement_group` | str | - | No | Placement group name for anti-affinity scheduling. |
| `volumes` | list[str] | `[]` | No | Volume names/IDs to attach at creation time. `hcloud_volumes` entries without `server` are created before the servers, so they can be listed here in the same run. |
| `user_data` | str | - | No | Cloud-init user-data string. May contain join tokens; protected by `no_log`. |
| `enable_ipv4` | bool | `true` | No | Assign a public IPv4 address. |
| `enable_ipv6` | bool | `false` | No | Assign a public IPv6 address. |
| `backups` | bool | `false` | No | Enable automatic backups. |
| `ipv4` | str | - | No | Primary IP name/ID (from `hcloud_primary_ips`, created before servers) to use as the public IPv4. Changing it later needs `force: true`. |
| `ipv6` | str | - | No | Primary IP name/ID to use as the public IPv6 (needs `enable_ipv6: true`). |
| `private_networks` | list[str] | - | No | Networks attached at creation, e.g. for private-only servers (`enable_ipv4: false`, `enable_ipv6: false`). Authoritative when set: networks not listed are detached, so do not mix with `hcloud_server_networks` for the same server unless every network is listed. |
| `force` | bool | - | No | Let the module power the server off for changes that need it (`server_type` resize, placement group, Primary IP). |
| `upgrade_disk` | bool | - | No | Grow the disk on a `server_type` change (the server can then not be downgraded). |
| `image_allow_deprecated` | bool | - | No | Allow creating from a deprecated image. |
| `delete_protection` | bool | - | No | Protect from deletion. Must be set together with `rebuild_protection`. |
| `rebuild_protection` | bool | - | No | Protect from rebuilds. Must be set together with `delete_protection`. |
| `labels` | dict | `{}` | No | Labels, merged over the managed-by label (a user label with the same key overrides it). Use `role`/`cluster` labels for dynamic inventory grouping. |
| `state` | str | `hcloud_state` | No | Per-resource state override (`present` or `absent`). |

Power states (`started`, `stopped`, `restarted`, `rebuild`) and rescue mode are not wrapped by this role; use `hetzner.hcloud.server` directly for those.

---

## Server-Network Attachments (`hcloud_server_networks`)

Attach servers to private networks with optional fixed private IPs.

```yaml
hcloud_server_networks:
  - server: cp-01
    network: prod-net
    ip: "10.0.1.11"
    alias_ips: []
    state: present
```

| Sub-key | Type | Required | Description |
|---|---|---|---|
| `server` | str | Yes | Server name to attach. |
| `network` | str | Yes | Network name to attach to. Both must already exist. |
| `ip` | str | No | Fixed private IP within the subnet. |
| `alias_ips` | list[str] | No | Additional private IPs aliased to this attachment. |
| `state` | str | No | Per-resource state override. |

---

## Primary IPs (`hcloud_primary_ips`)

Pre-created stable public IPs that survive server rebuild/deletion.

```yaml
hcloud_primary_ips:
  - name: cp-01-ipv4
    type: ipv4
    location: nbg1
    auto_delete: false
    state: present
```

| Sub-key | Type | Required | Description |
|---|---|---|---|
| `name` | str | Yes | Primary IP name. |
| `type` | str | Yes | IP version: `ipv4` or `ipv6`. |
| `location` | str | No | Location slug. Defaults to `hcloud_default_location` unless `server` is set. Placement is by location only (Hetzner removed `datacenter` on 2026-07-01). |
| `server` | str | No | Name of an existing, powered-off server to assign the IP to. When omitted, the current assignment is left unchanged. |
| `auto_delete` | bool | No | Delete this IP when unassigned from its server. |
| `delete_protection` | bool | No | Prevent accidental deletion. |
| `labels` | dict | No | Arbitrary key/value labels. |
| `state` | str | No | Per-resource state override. |

---

## Floating IPs (`hcloud_floating_ips`)

Location-scoped floating IPs, e.g. the HA VIP managed by an external load balancer (e.g. keepalived).

```yaml
hcloud_floating_ips:
  - name: ingress-vip
    type: ipv4
    home_location: nbg1
    labels:
      role: vip
      cluster: prod
    state: present
```

| Sub-key | Type | Required | Description |
|---|---|---|---|
| `name` | str | Yes | Floating IP name. |
| `type` | str | Yes | IP version: `ipv4` or `ipv6`. |
| `home_location` | str | No | Location slug to anchor the IP to. Required when `state: present` unless `server` is set. |
| `server` | str | No | Server name to assign the floating IP to. When omitted, the current assignment is kept: runtime assignment is owned by keepalived (or another external load balancer), and the role never detaches the IP on re-runs. |
| `unassign` | bool | No | Set `true` to detach the floating IP from its current server. Default `false`. |
| `description` | str | No | Human-readable description. |
| `delete_protection` | bool | No | Prevent accidental deletion. |
| `labels` | dict | No | Arbitrary key/value labels. |
| `state` | str | No | Per-resource state override. `absent` unassigns the IP first, then deletes it (Hetzner rejects deleting an assigned IP). |

---

## Volumes (`hcloud_volumes`)

Persistent block storage volumes.

```yaml
hcloud_volumes:
  - name: vault-data
    size: 20
    location: nbg1
    format: ext4
    automount: false
    state: present
```

| Sub-key | Type | Required | Description |
|---|---|---|---|
| `name` | str | Yes | Volume name. |
| `size` | int | No | Volume size in GB. Required when `state: present`. |
| `location` | str | No | Location slug. Required when `state: present` and `server` is not set. Such location-only volumes are created before the servers; volumes with `server` after them. |
| `server` | str | No | Server name to attach this volume to. Omitting it never detaches; use the `hetzner.hcloud.volume_attachment` module (not wrapped by this role) to detach. |
| `format` | str | No | Filesystem to format at creation time (`ext4` or `xfs`). Applied once only. |
| `automount` | bool | No | Automatically mount the volume on the server. |
| `delete_protection` | bool | No | Prevent accidental deletion. |
| `labels` | dict | No | Arbitrary key/value labels. |
| `state` | str | No | Per-resource state override. |

---

## Load Balancers (`hcloud_load_balancers`)

Managed load balancers - an alternative to a self-hosted load balancer. Off by default.

```yaml
hcloud_load_balancers:
  - name: api-lb
    load_balancer_type: lb11
    location: nbg1
    network: prod-net
    labels:
      cluster: prod
    services:
      - protocol: tcp
        listen_port: 6443
        destination_port: 6443
    targets:
      - type: label_selector
        label_selector: "role=control-plane"
        use_private_ip: true
    state: present
```

A private API load balancer, reachable only on the private network at a fixed address, with health checks:

```yaml
hcloud_load_balancers:
  - name: api-lb
    load_balancer_type: lb11
    location: nbg1
    network: prod-net
    network_ip: "10.0.1.5"
    disable_public_interface: true
    services:
      - protocol: tcp
        listen_port: 6443
        health_check:
          protocol: tcp
          port: 6443
          interval: 5
          timeout: 3
          retries: 2
    targets:
      - type: label_selector
        label_selector: "role=control-plane"
        use_private_ip: true
```

Hetzner creates every load balancer with a public interface and refuses to disable it before the load balancer is on a network. On a new load balancer the role therefore attaches the network first and disables the public interface right after, in the same run. To make an existing public load balancer private, it must already be attached to `network`, and its existing targets must already use the private IP. The role disables the public interface before it reconciles targets and does not change `use_private_ip` on a target that already exists, so Hetzner refuses the change while a target still uses the public IP. Remove those targets and add them again with `use_private_ip: true` (or recreate the load balancer) first.

| Sub-key | Type | Required | Description |
|---|---|---|---|
| `name` | str | Yes | Load balancer name. |
| `load_balancer_type` | str | No | Type slug (e.g. `lb11`). Required when `state: present`. |
| `location` | str | No | Location slug. Defaults to `hcloud_default_location` unless `network_zone` is given. With `network`, it must be in the network zone of that network's `hcloud_subnetworks` entries; validation refuses a mismatch. |
| `network_zone` | str | No | Network zone slug (e.g. `eu-central`). Alternative to `location` for placing the load balancer. |
| `algorithm` | str | No | Load balancing algorithm: `round_robin` (default) or `least_connections`. |
| `delete_protection` | bool | No | Prevent accidental deletion of this load balancer. |
| `network` | str | No | Private network name to attach the load balancer to for private IP routing. |
| `network_ip` | str | No | Fixed address on `network`. Set when the load balancer is attached; changing it later does not move it. Hetzner picks a free address when omitted. Requires `network`. Refused when an `hcloud_server_networks` entry on the same network has this `ip`. |
| `disable_public_interface` | bool | No | `true` runs the load balancer without a public interface (default `false`). Requires `network` and `use_private_ip: true` on every `server` and `label_selector` target. |
| `labels` | dict | No | Arbitrary key/value labels. |
| `services` | list[dict] | No | Service definitions (protocol, listen_port, destination_port, proxyprotocol, health_check). For `tcp`, `destination_port` defaults to `listen_port`. `health_check` takes `protocol` and `port` (both required), `interval`, `timeout`, `retries` and `http`, as in `hetzner.hcloud.load_balancer_service`; Hetzner's defaults apply when it is omitted. Health checks need `hetzner.hcloud >= 7.1.0`. Each service becomes a `load_balancer_service` task. |
| `targets` | list[dict] | No | Target definitions (type, label_selector/server, use_private_ip). Each becomes a `load_balancer_target` task. |
| `state` | str | No | Per-resource state override. |
