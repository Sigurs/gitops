# Sigurs' GitOps

Two Kubernetes clusters, one at home and one in the cloud, defined in Git and deployed with Argo CD.

I run these for services I use daily, and treat them the way I would treat production: least privilege, tight network policies and changes tracked in Git.

```mermaid
flowchart LR
    git["GitHub<br/>this repo + a private one"]
    lan(["Home network"])
    web(["Internet"])
    cf["Cloudflare"]

    subgraph home["home-k8s · k3s on Raspberry Pi 5"]
        hargo["Argo CD"]
        htraefik["Traefik<br/>+ cert-manager"]
        happs["Apps"]
        pg[("PostgreSQL<br/>CloudNativePG")]
    end

    subgraph proxima["proxima · k3s on Hetzner Cloud"]
        pargo["Argo CD"]
        tunnel["cloudflared"]
        papps["Apps"]
    end

    git -. pulled by .-> hargo
    git -. pulled by .-> pargo
    lan -->|HTTPS| htraefik --> happs --> pg
    web --> cf -->|tunnel| tunnel --> papps
```

## Highlights

- **Root in a container is not root on the host.** Every Deployment here runs in its own [user namespace](https://kubernetes.io/docs/concepts/workloads/pods/user-namespaces/), so even software that insists on root, like [Home Assistant](home-k8s/apps/hass/base/deployment.yaml), is unprivileged on the node.
- **Network access is explicit.** Almost every app starts from default-deny in both directions, then gets only the connections it needs ([example](home-k8s/apps/open-webui/netpol.yaml)). On proxima, Cilium also limits Argo CD's outbound traffic [by domain name](proxima/infra/argocd/cilium-network-policy.yaml).
- **No load balancer to pay for.** Proxima's apps are published through an outbound [Cloudflare Tunnel](proxima/infra/cloudflared/deployment.yaml) instead of a Hetzner load balancer.
- **Real certificates on a private network.** cert-manager uses DNS-01 challenges, so home services get Let's Encrypt certificates without being exposed to the internet.
- **Databases as code.** CloudNativePG manages PostgreSQL, and the move from the old server was itself [declared in the manifest](home-k8s/apps/postgres-cnpg/cluster.yaml).
- **Controlled updates.** Third-party images on home-k8s are pinned by digest, while k3s [upgrades itself](home-k8s/admin/system-upgrade/server-plan.yaml) from the stable channel.

## Clusters

| | [home-k8s](home-k8s/) | [proxima](proxima/) |
|---|---|---|
| **Runs on** | Raspberry Pi 5 | Hetzner Cloud |
| **Reachable from** | Home network only | Internet, through Cloudflare |
| **Network policy** | Kubernetes NetworkPolicy | Cilium, with native routing |
| **Platform** | Argo CD, Traefik, cert-manager, CloudNativePG, Akri | Argo CD, Cilium, cloudflared, Traefik, Hetzner CCM and CSI |
| **Apps** | Home Assistant, Open WebUI, SearXNG, Trilium, changedetection.io and more | File upload, whoami |

High availability is not a goal at home; simplicity is.

## How it fits together

Each cluster follows Argo CD's app-of-apps pattern:

```text
<cluster>/
├── argocd-apps/     # what Argo CD deploys; start here
├── namespaces/      # one namespace per component
├── admin/ or infra/ # platform components
└── apps/            # workloads, one directory each
```

A private repository, deployed the same way, holds what shouldn't be public. Secrets are not stored here.
