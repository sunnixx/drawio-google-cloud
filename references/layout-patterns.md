# Google Cloud Landing Zone Layout Patterns

## Hub-and-spoke landing zone — canonical layout

This is the layout used in `assets/example-landing-zone.drawio`. Match it for any hub-and-spoke Google Cloud landing zone unless the user asks for a different topology.

```
+------------------------------------------------------------------------+
| TITLE + one-line summary                                               |
+------------------------------------------------------------------------+
| [Internet] [Public users]                        (external, top-left)  |
|                                                                        |
| +=============== ORGANIZATION / FOLDER ==========================+     |
| |                                                                |     |
| | +--- Global edge band (Google-managed, global) -------------+  |     |
| | | [DNS]→[Armor]→[CDN]→[Global ALB]  [IAP]   [Logging][Mon]  |  |     |
| | |                                          [SCC][KMS][IAM] |  |     |
| | +----------------------------------------------------------+  |     |
| |                                                                | [On-prem]
| | +===== PROJECT prj-net-hub (Shared VPC host) ==============+   | [ DC   ]
| | | +--- vpc-hub ------------------------------------------+ |   | [router]
| | | | region us-central1                                   | |   | [users ]
| | | |  zone-a: [mgmt][proxy][ngfw][egress][transit]        | |   |  (right,
| | | |  zone-b: [mgmt][proxy][ngfw][egress][transit]        | |   |  outside)
| | | +------------------------------------------------------+ |   |
| | +==========================================================+   |
| |                                                                |     |
| | ==== Network Connectivity Center hub — full-width bar ====     |     |
| |                                                                |     |
| | [shared-svcs] [prod] [nonprod] [data] [web]   (service projects)|    |
| +================================================================+     |
|                                                                        |
| LEGEND (flow classes + numbered traffic path)                          |
+------------------------------------------------------------------------+
```

### Critical rules

1. **Every Google-managed service belongs inside the organization container** — Cloud Armor, CDN, the global ALB, Logging, SCC, KMS. Letting them float outside is the #1 mistake.

2. **Respect the real resource hierarchy: org → folder → project → VPC → region → subnet.** The **folder layer is mandatory** in a landing zone diagram — folders are where org policy, IAM inheritance, and hierarchical firewall policies attach, and they are the most commonly omitted element. Show a **bootstrap folder** directly under the org node (IaC/deployment resources) and a **shared-infrastructure folder** for org-wide networking / security / logging / monitoring; see the three hierarchy patterns in `google-guidance.md`. Projects sit inside a folder; VPCs inside a project; subnets inside a region. Never draw a VPC that spans two projects — with Shared VPC the network lives in the *host* project and service projects attach to it (say so in the label rather than redrawing the box).

3. **VPCs are global, subnets are regional.** Put the region container *inside* the VPC, not the other way round. A subnet drawn inside a zone is wrong in principle — subnets span all zones of their region — so if you draw zone swimlanes, make it clear the zoning applies to the *instances*, or drop zone lanes and use per-resource "(2 zones)" labels.

4. **External entities go outside the org container**: Internet + public users top-left; on-prem DC, edge routers, and corporate users in a vertical column on the right.

5. **The transit subnet goes on the right edge of the hub VPC** so Interconnect/VPN links exit straight right to on-prem with no diagonals. Inside it, put the Cloud Router on the *left* and the Interconnect/VPN gateway on the *right* — otherwise the hybrid link crosses the router icon.

6. **Align the global ALB icon directly above the proxy-only subnet** so the inbound drop is one clean vertical arrow.

7. **zone-a and zone-b are stacked swimlanes with mirrored subnet order.** Zone-b holds the standby/HA peer of everything in zone-a.

8. **The NCC hub bar is a full-width blue bar** between the hub project and the spoke row, with grey structural attachment lines to each spoke.

9. **Spoke service projects sit in a single row of equal height** below the bar. Typical set: shared-services / prod / non-prod / data / public-web.

10. **The legend is a full-width footer** with every flow class plus a numbered traffic-path narrative.

## Recommended hub VPC subnet order

Left to right in zone-a, mirrored in zone-b:

| # | Subnet | Purpose | CIDR pattern |
|---|--------|---------|--------------|
| 1 | snet-mgmt | Bastion, ops tooling, IaC runners | /24 |
| 2 | snet-proxy | **Proxy-only subnet** for regional internal ALBs (Envoy) | /24 |
| 3 | snet-ngfw | Cloud NGFW Enterprise endpoint or 3rd-party NVAs behind an ILB | /24 |
| 4 | snet-egress | Cloud NAT + Cloud Router, Secure Web Proxy | /26 |
| 5 | snet-transit | Cloud Router + Interconnect VLAN attachment (zone-a) / HA VPN gateway (zone-b) | /26 |

A proxy-only subnet is mandatory per region for regional internal/external Application Load Balancers, and it can host nothing else — always show it as its own box.

## Flow routing — orthogonal, through the gap bands

There is always a ~20–40 px gap between the edge band, the hub project, the NCC bar, and the spoke row. Route flows through those gaps rather than across component boxes.

| Flow | Routing |
|------|---------|
| Internet → Cloud Armor | Down from Internet, right along the gap above the org, down into the band |
| Armor → CDN → ALB | Horizontal chain inside the edge band |
| ALB → proxy-only subnet | Straight vertical drop (align the icons!) |
| proxy → ngfw | Short horizontal between adjacent subnets — use a numbered badge, not a text label |
| ngfw → NCC | Down into the inter-zone gap, right into the inter-subnet gutter, then straight down |
| NCC → egress subnet | Straight up from the bar into the zone-b egress subnet |
| Cloud NAT → Internet | Up through the band gap, left along it, up the outside-left margin to the Internet |
| Interconnect → on-prem | Right through the gap between the org edge and the on-prem column |
| HA VPN → on-prem | Same gap, offset ~20 px so the two hybrid links stay parallel |
| Spoke ↔ spoke (E-W) | Inside the spoke row, just below the project labels — never through the NCC bar |

Every flow needs `exitX/exitY`, `entryX/entryY`, and an `<Array as="points">` for each bend. Auto-routed edges cut through components.

## Topology variants — Google's four network design options

These map to the options in `google-guidance.md`. Name the option in the diagram subtitle.

### Option 1 — Shared VPC per environment (Google's default recommendation)

- One Shared VPC **host project per environment** (dev / test / prod), each with its own `vpc-<env>`. Repeat the host-project block per environment, stacked vertically.
- Service projects have **no VPC of their own** — draw each as a box containing workloads only, with a note "attached to vpc-<env> subnet snet-xxx".
- Drop the NCC bar; replace it with a wide "Shared VPC attachment" band per environment, or draw attachment lines straight to the host VPC.
- **Environments are isolated — draw no link between them.** Cross-environment data movement goes through Cloud Storage or Pub/Sub; show it as an explicit object hand-off, never as a network edge.
- No east-west flow class inside an environment — it is one network; use firewall-policy notes instead.

### Option 2 — Hub-and-spoke with centralized appliances

- The canonical layout above. Spokes attach by **VPC Network Peering** (or NCC if the user has chosen it — label which).
- The inspection subnet holds NGFW appliance VMs in a **MIG behind an internal passthrough Network Load Balancer**; draw the ILB explicitly in front of the VMs — it is the custom-route next hop, and omitting it misstates the design.
- Prod and dev mirror the same topology; duplicate the block rather than sharing one hub across environments.

### Option 3 — Hub-and-spoke without appliances

- Keep per-spoke VPCs; replace the NCC bar with a peering bar labelled "VPC Network Peering". The hub exists only to terminate hybrid connectivity.
- Add a note that peering is **non-transitive**: spokes reach on-prem and the hub, never each other. If the design needs spoke-to-spoke, it must go through NVAs in the hub — that is Option 2, so show the path explicitly or switch options.
- Also note the limitation that on-prem cannot reach managed services attached to the spokes.

### Option 4 — Consumer-producer with Private Service Connect

- Independent VPCs per team, each with its **own IP space** — no hub bar and no peering bar, and overlapping CIDRs are legal here.
- Producer side: a **service attachment** marker on the published service. Consumer side: a **PSC endpoint** with its own IP inside the consumer subnet.
- Join them with the blue PSC edge class only — no other network edges between teams.
- On-prem integration goes through Cloud Load Balancing with **hybrid NEGs**; draw that rather than a peering link.

### 3rd-party NVA inspection instead of Cloud NGFW

- `snet-ngfw` holds Compute Engine NVA pairs behind an internal passthrough LB, with the LB as the next hop of a custom route.
- Colour the NVA VMs by vendor (Palo Alto `#F4B71F`, Fortinet `#EE3124`, Check Point `#E4022D`) with a tinted backing box, and add the swatches to the legend.
- Cloud Armor stays in the edge band — it is applied at the load balancer, not in the VPC.

### Multi-region

- Duplicate the region container inside the same VPC (VPCs are global) with its own subnets; keep zone lanes inside each region.
- Global external ALB stays single in the edge band, fanning out to both regions.
- Add a global-routing note on the VPC and a cross-region arrow class if inter-region traffic matters.

## Two-zone HA convention

- zone-a holds active resources; zone-b holds the standby/HA peer.
- Regional resources (Cloud NAT, Cloud Router, GKE regional clusters, Cloud SQL HA) are drawn once with a "regional resource" note rather than duplicated per zone.
- Never draw a zonal box around something that is regional or global — mislabelled scope is the most common technical error reviewers catch.

## Sizing reference (page coordinates)

Matches `assets/example-landing-zone.drawio`:

- **Page**: 2700 × 1720 (landscape; 5 spokes plus a right-hand on-prem column)
- **Org container**: x=40, y=250, w=2350, h=1320
- **Edge band**: x=70, y=300, w=2290, h=170
- **Hub project**: x=70, y=500, w=2290, h=620 · **VPC**: x=95, y=560, w=2240, h=540
- **Region**: x=115, y=605, w=2200, h=480 · **zone lanes**: y=640 and y=860, h=200
- **Subnets**: w=400, h=160, pitch 440 (x=135, 575, 1015, 1455, 1895)
- **NCC bar**: x=70, y=1140, w=2290, h=48
- **Spoke row**: y=1210, h=340, w=442, pitch 462 (x=70, 532, 994, 1456, 1918)
- **On-prem column**: x=2430, y=600, w=230, h=380
- **Legend**: x=40, y=1590, w=2620, h=105

## Anti-patterns — never do these

1. ❌ Draw a VPC outside a project, or a subnet outside a region
2. ❌ Show a Shared VPC as separate VPCs per service project
3. ❌ Imply transitive routing over VPC Peering
4. ❌ Omit the folder layer, or attach an org policy / hierarchical firewall policy to a project when it is inherited from a folder
5. ❌ Draw a network link between environments under Option 1 — they are isolated; cross-environment data moves via Cloud Storage or Pub/Sub
6. ❌ Mirror the corporate org chart in the resource hierarchy (Google warns against this explicitly)
7. ❌ Put Security Command Center inside a workload project — it is enabled at the organization level
8. ❌ Draw the NVA VMs without the internal passthrough Network Load Balancer in front of them — the ILB is the route next hop
9. ❌ Put workloads in the proxy-only subnet
10. ❌ Route arrows diagonally or across component boxes
11. ❌ Let a hybrid link cross the Cloud Router icon on its way out
12. ❌ Omit `aspect=fixed` on an icon cell — it will distort
13. ❌ Use auto-routed edges with no `exitX`/`entryX` or waypoints
14. ❌ Reuse a flow colour for two different traffic classes
15. ❌ Invent an `mxgraph.gcp2.*` name — verify it, or use the closest real shape with an explicit label
