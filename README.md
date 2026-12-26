# harvester

GitOps source for the Harvester host (Lenovo SR630, single node).
Everything here is applied by **Harness GitOps**; nothing is applied by hand except the bootstrap below.

## How it's applied

| Piece | Value |
|---|---|
| Harvester | node `192.168.0.105`, VIP/UI `192.168.0.106` |
| GitOps agent | `harvester`, namespace `harvester-gitops`, installed once with Helm (chart `gitops-agent/gitops-helm`) |
| Application | `harvester-infra` → path `clusters/harvester` (recursive) → in-cluster |
| Sync | automatic, self-heal on, **prune off**, server-side apply |
| Repo access | read-only deploy key, held in Harness |

## Layout

```
clusters/harvester/
├── storage/    storage classes
├── networks/   VM networks (NetworkAttachmentDefinitions)
└── vms/        OPNsense and the RKE2 nodes (next)
```

## Network plan

The server has one cabled port (`eno1np0`), so every VM network rides Harvester's `mgmt` cluster network.

| Network | Type | Subnet | Used by |
|---|---|---|---|
| `home-lan` | untagged | 192.168.0.0/24 | OPNsense WAN `192.168.0.101` |
| `lab` | VLAN 10 | 10.10.1.0/24 | OPNsense LAN `10.10.1.1`, RKE2 VMs |

Lab addresses: `.1` gateway · `.10` Kubernetes API VIP · `.11–.13` RKE2 nodes · `.100–.199` DHCP · `.200–.220` LoadBalancer pool.
The home router has a static route `10.10.0.0/16 → 192.168.0.101`.

## Rules

- **No secrets in this repo.** Bootstrap secrets (RKE2 join token, cloud-init secrets, Cloudflare token) are created by hand on Harvester and referenced by name.
- **Prune is off.** Deleting a file does not delete the object in Harvester; delete it by hand once the file is gone.
- **VM disks use `longhorn-single`.** Harvester's default class keeps 3 replicas, which one node can't hold.
- Check a change before pushing: `kubectl apply --dry-run=server --server-side -f <file>`.

## Bootstrap (one-time, by hand)

1. Install the GitOps agent: `helm install argocd gitops-agent/gitops-helm -n harvester-gitops -f override.yaml` (the override file holds the agent secret; never commit it).
2. In Harness: add this repo (deploy key), the `harvester` cluster (agent credentials), and the `harvester-infra` application.
