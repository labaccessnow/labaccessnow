# Hi, I'm James 👋

I'm a **Senior Network & Security Engineer**. I design, automate, and operate
enterprise network and security infrastructure — and I run a lab where I build the
real thing end to end before I put it in front of anyone.

Most of what's here is the public, sanitized half of that lab: working tooling and
deeply documented builds across **Cisco**, **Palo Alto**, **Kubernetes**, and
multi-cloud infrastructure. Each project has live docs at
**[github.labaccessnow.com](https://github.labaccessnow.com)**.

### What I work in
**Security / NAC** — Cisco ISE · 802.1X / MAB · RADIUS · PacketFence · Palo Alto · zero-trust segmentation
**Routing / switching** — BGP · OSPF · multi-homing · IPsec site-to-site VPN · OPNsense · MikroTik · Cisco · EdgeOS
**Automation / IaC** — Python · Ansible · Terraform / OpenTofu · Pulumi · Proxmox · REST/RESTCONF/OpenAPI APIs
**Kubernetes / platform** — k3s · ArgoCD · Helm · GitOps · Linux · Docker · WAF-fronted services edge · backup / DR
**Cloud** — AWS · Azure · GCP · Oracle Cloud — hybrid connectivity and cost-controlled operations

### Featured work
| Project | What it is |
|---------|-----------|
| **[kubernetes-gitops-platform](https://github.com/labaccessnow/kubernetes-gitops-platform)** | A multi-tenant Kubernetes platform run entirely by GitOps — ArgoCD app-of-apps, two failure domains plus a third-domain tiebreaker so quorum survives losing either one, a reusable per-tenant Helm chart, SealedSecrets, KEDA, and encrypted cross-zone backups. |
| **[multicloud-network-as-code](https://github.com/labaccessnow/multicloud-network-as-code-public)** | Terraform / OpenTofu modules that build site-to-site IPsec from one on-prem router into **OCI, Azure, AWS and GCP**. Every module was applied against a live cloud control plane, not just planned — and the provider quirks that cost me a day each are written down. |
| **[ise-lab-demo](https://github.com/labaccessnow/ise-lab-demo)** | A self-service portal that rebuilds and resets a full multi-vendor security lab — Cisco ISE, a 9800 WLC, and Palo Alto — then lets a visitor safely drive the live APIs, behind a hard visitor/admin isolation boundary. [Docs](https://github.labaccessnow.com/ise-lab-demo/) |
| **[Network-Automation](https://github.com/labaccessnow/Network-Automation)** | A config-driven, read-only multi-vendor config-backup tool (EdgeOS · IOS · RouterOS · OPNsense · console-attached gear) — inventory + env-var creds, no secrets in the repo. |
| **[whatismynetip-site](https://github.com/labaccessnow/whatismynetip-site)** | [whatismynetip.com](https://whatismynetip.com) — free network tools: IP/geo/ASN lookup, subnet math, DNS, port and TLS checks. Cloudflare Worker edge with a stdlib-only Python probe. |

➡️ **Browse everything:** [github.labaccessnow.com](https://github.labaccessnow.com) &nbsp;·&nbsp; **Consulting:** [labaccessnow.com](https://labaccessnow.com)

<sub>The labs are real and run continuously; the public repos are the sanitized, documented versions of that work.</sub>
