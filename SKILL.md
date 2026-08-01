---
name: drawio-google-cloud
description: Create professional Google Cloud (GCP) architecture diagrams as native .drawio files using official mxgraph.gcp2 icons and proven layout conventions (org/project/VPC/region/zone nesting, hub-and-spoke via Network Connectivity Center or Shared VPC, Cloud Armor + global ALB edge stack, traffic-flow color coding, orthogonal routing). Use when the user asks to draw, design, or modify any Google Cloud architecture — landing zones, VPC topologies, Shared VPC or NCC hub-and-spoke, hybrid connectivity (Dedicated/Partner Interconnect, HA VPN), perimeter security stacks, inbound publishing flows, GKE or Cloud Run platforms, data pipelines, or any diagram referencing GCE / GKE / VPC / subnet / NCC / Cloud NAT / Cloud Armor / Cloud NGFW / Cloud Router / Interconnect / Cloud SQL / BigQuery / Cloud Storage / Pub/Sub / IAP / VPC-SC.
---

# drawio Google Cloud diagrams

This skill is **self-contained** — it does not require any other drawio skill. It covers the full workflow from generating the `.drawio` XML to opening / exporting the result.

## drawio file basics

A `.drawio` file is native mxGraphModel XML. Every file needs this minimum structure (everything else goes inside `<root>`):

```xml
<mxfile host="Electron" agent="drawio" version="29.6.6">
  <diagram name="Page-1" id="diagram-1">
    <mxGraphModel dx="1843" dy="1380" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="2700" pageHeight="1720" math="0" shadow="0">
      <root>
        <mxCell id="0"/>
        <mxCell id="1" parent="0"/>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

Save as `<descriptive-name>.drawio` in the current working directory (lowercase-hyphens).

## Workflow

1. **Confirm scope** — Full landing zone, or a single sub-system (VPC topology, hybrid connectivity, a data pipeline, a GKE platform)?

   For anything called a **landing zone**, read `references/google-guidance.md` first — it carries Google's own framework from the Architecture Center (four design areas, the four named network design options, the three resource-hierarchy patterns, the security controls). Establish which of Google's four network options applies (Shared VPC per environment · hub-and-spoke with appliances · hub-and-spoke without appliances · consumer-producer with Private Service Connect); it changes the whole middle of the diagram. Default to **Option 1, Shared VPC per environment** — Google's stated recommendation for most use cases — unless the user's requirements point elsewhere. Then see the matching variant in `references/layout-patterns.md`.

2. **Start from the reference example** — Read `assets/example-landing-zone.drawio` as a structural starting point, then adapt. It implements the canonical hub-and-spoke layout with every convention correctly applied; reading it is faster than building from scratch.

3. **Use official icons** — Every GCP service icon uses `shape=mxgraph.gcp2.<name>`, filled by service family (blue compute/network, red security, green data, amber ops, grey external). See `references/icons.md` for verified shape names, the color rule, sizing, and how to check a name you're unsure of.

4. **Use the standard style strings** — The container hierarchy (org → folder → project → VPC → region → zone → subnet), the edge band, the VPC-SC perimeter, the NCC bar, and every flow-edge class are standardized. See `references/styles.md`.

5. **Apply the layout rules** — Respect the GCP resource hierarchy (org → **folders** → projects — the folder layer is where org policy and IAM attach, and it is the most commonly omitted element), keep the transit subnet on the right edge, align the global ALB above the proxy-only subnet, route flows orthogonally through the gap bands. See `references/layout-patterns.md` for the canonical layout, variants, and anti-patterns.

6. **Verify before delivering** — Every diagram must pass the check below. A wrong `mxgraph.gcp2.*` name renders as an empty box and is easy to miss.

## Verify the output

```bash
python3 - <<'EOF'
import xml.etree.ElementTree as ET, re
f='<your-file>.drawio'
t=ET.parse(f)                                   # fails loudly if XML is malformed
ids=[c.get('id') for c in t.iter('mxCell')]
assert len(ids)==len(set(ids)), 'duplicate cell ids'
cells=set(ids)
for c in t.iter('mxCell'):
    for a in ('source','target','parent'):
        v=c.get(a)
        assert not v or v in cells, f'dangling {a}={v}'
print(len(ids),'cells ok')
print(sorted(set(re.findall(r'shape=(mxgraph\.gcp2\.[a-z0-9_]+)', open(f).read()))))
EOF
```

Cross-check the printed shape list against `references/icons.md`. Then export a PNG and **look at it** — misrouted arrows and overlapping labels are only visible in the render.

### Landing zone completeness check

A landing zone diagram must cover all four of Google's design areas. Confirm each is visible on the canvas before delivering:

- [ ] **Identities** — Cloud Identity / external IdP and the federation into the org
- [ ] **Resource hierarchy** — org node, folders (including bootstrap and shared infrastructure), projects
- [ ] **Network design** — one named option from `google-guidance.md`, stated in the subtitle
- [ ] **Security controls** — VPC-SC perimeter, firewall policy attachment point, aggregated log sink, org-level SCC

Anything missing is either a gap in the design or a gap in the drawing — say which.

## Reference files

- **[google-guidance.md](references/google-guidance.md)** — Google's own landing zone framework from the Architecture Center: the four design areas, the four named network design options and when each applies, the three resource-hierarchy patterns (plus the bootstrap and shared-services folders), and the security controls that belong on the canvas. Read this before designing any landing zone.
- **[icons.md](references/icons.md)** — Verified `mxgraph.gcp2.*` shape names for networking, security, compute, data, and operations; the fill-color-by-family rule; external entity shapes; sizing; how to verify an unlisted name
- **[styles.md](references/styles.md)** — Copy-paste XML for the org/project/VPC/region/zone/subnet containers, edge band, NCC bar, on-prem box; flow edge styles by traffic class; numbered step badges; edge labels; routing with exit/entry anchors and waypoints
- **[layout-patterns.md](references/layout-patterns.md)** — Canonical hub-and-spoke layout, critical hierarchy rules, hub subnet order, flow routing table, Shared VPC / Peering / NVA / multi-region variants, two-zone HA convention, page sizing, anti-patterns

## Reference example

- **[example-landing-zone.drawio](assets/example-landing-zone.drawio)** — Anonymized landing zone with an API and data platform on top. It implements a **hub-and-spoke with centralized inspection** (Google's network design Option 2) using NCC instead of VPC Peering for the spoke attachments. If the user's design is Option 1 (Shared VPC per environment — Google's default recommendation) or Option 4 (Private Service Connect), reuse the containers, edge band, and legend from it but replace the NCC bar and spoke row per the variant in `layout-patterns.md`. Contents, top to bottom:

  1. External entities — Internet, public users, partner API consumers, Cloud Identity / external IdP with a federation arrow into the org
  2. Google global edge band — Cloud DNS, Cloud Armor, Cloud CDN, global external ALB, IAP; org-wide ops/security on the right (Logging sink, Monitoring, SCC, KMS, IAM)
  3. **Integration layer** — `prj-apigee`: Apigee X runtime plane (API proxies → runtime instance → PSC service attachment, in the Google-managed tenant project peered to the hub) and the management plane (Apigee Analytics, Advanced API Security, developer portal, registered consumers)
  4. Shared VPC host project — 5-subnet hub (mgmt, proxy-only, NGFW, egress, transit) across two zones, Cloud NAT + Secure Web Proxy egress, Dedicated Interconnect primary with HA VPN backup
  5. NCC hub bar, then the spoke row: `prj-shared-svcs`, the **`/gke-platform` folder holding the GKE farm** (`prj-gke-prod` / `prj-gke-test` / `prj-gke-dev`, one service project and one spoke each), and `prj-data` with the Pub/Sub → Dataflow → Cloud Storage / BigQuery → Looker pipeline
  6. Legend with eight flow classes and a twelve-step traffic-path narrative

  The folder-with-nested-projects pattern used for the GKE farm is the one to copy whenever several environments share an identical shape — it keeps the env boundary visible without repeating the folder label three times.

When adapting it, replace the placeholders (example.com, prj-*, vpc-*, snet-*, 10.x ranges, us-central1, ASN 64512/65010) with the user's actual values and delete components that don't apply.

## Output — open and export

After writing the `.drawio` file:

**Open it** so the user can see the result:

| Environment | Command |
|-------------|---------|
| macOS | `open <file>` |
| Linux (native) | `xdg-open <file>` |
| WSL2 | `cmd.exe /c start "" "$(wslpath -w <file>)"` |
| Windows | `start <file>` |

**Export to PNG / SVG / PDF** (do this for review even if the user only wants the editable file):

```bash
drawio -x -f <png|svg|pdf> -e -b 10 -o <output.png> <input.drawio>
```

CLI locations:

| Environment | Path |
|-------------|------|
| macOS | `/Applications/draw.io.app/Contents/MacOS/draw.io` |
| Linux | `drawio` (on PATH via snap/apt/flatpak) |
| Windows | `"C:\Program Files\draw.io\draw.io.exe"` |
| WSL2 | `` `/mnt/c/Program Files/draw.io/draw.io.exe` `` |

Key flags: `-x` (export) · `-f` (format) · `-e` (embed editable XML) · `-b 10` (border) · `-s 1` (scale) · `-o` (output).

If the user asked only for an image, keep the `-e` export (it stays editable) and name it `name.drawio.png`. If the CLI isn't found, keep the `.drawio` and tell the user to install the desktop app from <https://www.drawio.com/>.

## CRITICAL: XML well-formedness

Never include XML comments (`<!-- -->`) — they waste tokens and can break drawio parsers. Escape `&` `<` `>` `"` in attribute values (`&amp;` `&lt;` `&gt;` `&quot;`) — this matters because labels are HTML (`<font>`, `<b>`, `<br>`) written inside attributes. Every `mxCell` needs a unique `id`. Every edge cell needs a child `<mxGeometry relative="1" as="geometry"/>`, or one wrapping an `<Array as="points">` for explicit routing.
