# Google's official landing zone guidance

Source: [Google Cloud Architecture Center](https://docs.cloud.google.com/architecture) → [Landing zone design](https://docs.cloud.google.com/architecture/landing-zones).

Draw what Google actually prescribes. When a user says "landing zone" without more detail, these are the shapes the diagram should take — not an invented topology.

## The four design areas

Google defines a landing zone as "a modular and scalable configuration that enables organizations to adopt Google Cloud". It has exactly four design areas, decided in this order:

| # | Design area | Doc | What it puts in the diagram |
|---|-------------|-----|------------------------------|
| 1 | Onboard identities | `/architecture/landing-zones/decide-how-to-onboard-identities` | Cloud Identity / external IdP, federation arrow into the org |
| 2 | Resource hierarchy | `/architecture/landing-zones/decide-resource-hierarchy` | Org → **folders** → projects nesting |
| 3 | Network design | `/architecture/landing-zones/decide-network-design` | The middle of the diagram — one of the four options below |
| 4 | Security controls | `/architecture/landing-zones/decide-security` | VPC-SC perimeters, firewall policies, log sink, SCC, KMS |

A diagram that shows a VPC topology but no folder layer and no security controls is a network diagram, not a landing zone.

## Network design — the four official options

Ask which one applies before drawing. The names below are Google's; use them verbatim in the diagram subtitle so the design is traceable to the doc.

### Option 1 — Shared VPC network for each environment  ← **Google's recommendation for most use cases**

- One **Shared VPC host project per environment** (dev / test / prod). Service projects attach to it; they have **no VPC of their own**.
- Firewall rules and IP address management are centralized in the host project.
- Environments are **isolated by design** — no peering between them. Cross-environment data moves through Cloud Storage or Pub/Sub, and that should be drawn as an explicit object hand-off, not a network link.
- Use when: central control of firewall/routing, simple and scalable, central IPAM.
- Avoid when: teams need autonomy over their own firewall rules and peering, or L7 inspection is mandatory.

Diagram shape: repeat the host-project block per environment (stacked or side by side). No hub bar. Spokes are workload service projects drawn *inside* the host project's environment block, each labelled "attached to snet-xxx".

### Option 2 — Hub-and-spoke topology with centralized appliances

- Hub VPC holds **NGFW appliance VMs in a MIG behind an internal passthrough Network Load Balancer**; spokes attach via **VPC Network Peering**; a custom route sends spoke-to-spoke traffic through the appliances.
- Prod and dev mirror the same topology.
- Use when: L7 inspection between workloads is required, or a corporate mandate names an appliance vendor.
- Avoid when: no L7 inspection needed, or workloads should stay fully isolated.

Diagram shape: the hub-and-spoke layout in `layout-patterns.md`, with the ILB drawn explicitly in front of the NVA pair — the load balancer is the route next hop and omitting it misstates the design.

### Option 3 — Hub-and-spoke topology without appliances

- Hub VPC terminates hybrid connectivity (Cloud Interconnect); spokes peer to the hub for on-prem reach only.
- **VPC Network Peering is non-transitive** — spokes cannot reach each other. Say so on the diagram.
- Use when: workloads share on-prem connectivity but stay internally isolated, and teams manage their own firewall/routing.
- Avoid when: L7 inspection required, centralized control required, or on-prem must reach managed services attached to spokes.

### Option 4 — Consumer-producer model with Private Service Connect

- Each team runs an **independent VPC with its own IP space**; services are published via **service attachments** and consumed through **PSC endpoints**. No general network connectivity between teams.
- On-prem integration via Cloud Load Balancing with hybrid NEGs.
- Use when: workloads communicate only through defined endpoints and teams need full network independence.
- Avoid when: many dynamic ports, non-TCP/UDP protocols, or L7 inspection required.

Diagram shape: no hub bar and no peering bar. Draw producer VPCs with a service-attachment marker and consumer VPCs with a PSC endpoint IP, joined by the blue PSC edge class only.

**Network Connectivity Center** is not one of the four documented options — it is a valid modern alternative to peering for Options 2/3 (it gives transitive spoke-to-spoke routing). If you draw NCC, label it as such rather than implying it is the documented default.

## Resource hierarchy — three patterns

Pick one and show the **folder** layer explicitly; folders are where org policy and IAM inheritance actually attach.

| Pattern | When |
|---------|------|
| **Option 1 — application environments** | Distinct dev/test/prod stages needing different policies. Most common. |
| **Option 2 — regions or subsidiaries** | Geographically distributed or multi-subsidiary orgs operating independently |
| **Option 3 — accountability framework** | Product-driven orgs where teams own a full product lifecycle |

Google's structural rules:

- A **bootstrap folder** sits directly below the org node, holding the IaC/deployment resources that build everything else. Draw it — it is usually missing from hand-made diagrams.
- **Shared-services folders** go at the top level when shared org-wide (networking, security, logging, monitoring), or one level down under each environment folder when the instances are environment-specific (e.g. secrets).
- Explicit warning from the doc: **do not mirror the corporate org chart** in the resource hierarchy. Structure by policy boundaries and operational needs.

Reference shape:

```
Organization
├── Bootstrap                 (IaC / deployment)
├── Shared infrastructure     (networking · security · logging · monitoring)
├── Development
│   ├── App 1 · App 2
│   └── Shared                (env-specific secrets/services)
└── Production
    ├── App 1 · App 2
    └── Shared
```

## Security controls to show

From `decide-security` — these belong in a landing zone diagram, not just in prose:

| Control | How to draw it |
|---------|----------------|
| **VPC Service Controls** | A perimeter outline around the projects it covers, labelled with the restricted APIs; show ingress/egress rules or access levels as the only crossings |
| **Hierarchical firewall policies / Cloud NGFW** | Annotate the folder or org container they attach to — not the VPC, if they are inherited |
| **Centralized log sink** | An aggregated sink arrow from the org/folder node into the central logging project |
| **Security Command Center** | Enabled at the **organization** level — draw it in the org-wide band, never inside a workload project |
| **Cloud KMS / CMEK** | Only when compliance requires it; default encryption at rest is sufficient otherwise, and drawing KMS everywhere overstates the design |
| **Org policy constraints** | Callout on the folder, e.g. `constraints/iam.disableServiceAccountKeyCreation` (restrict persistent SA keys) |
| **Access Transparency** | Note on the org container when in scope |
| **Cloud Armor / IAP** | Edge band — applied at the load balancer and to app access respectively, never inside the VPC |

## Related Architecture Center references

- [Well-Architected Framework](https://docs.cloud.google.com/architecture/framework) — the six pillars a design should be justified against
- [Deployment archetypes](https://docs.cloud.google.com/architecture/deployment-archetypes) — zonal · regional · multi-regional · global · hybrid · multicloud. State which archetype a diagram targets; it determines whether you draw one region, several, or a global tier.
- [Enterprise foundations blueprint](https://docs.cloud.google.com/architecture/blueprints/security-foundations) — deploys Shared VPC per environment with centralized projects for logging, secrets, and encryption keys; concrete naming lives in the `terraform-example-foundation` repo
- [Infrastructure reliability guide](https://docs.cloud.google.com/architecture/infra-reliability-guide)
